# 别用 `@JsonIgnore` 去掉 null 字段

*2026年12月2日* *环境：Spring Boot 4.0.10 / Jackson 2.21.8 / JDK 25 / MyBatis*

------

## 需求：接口里不想出现 null 字段

写完「根据 id 查询班级」，接口返回长这样：

```json
{
  "id": 1,
  "name": "JavaEE就业163期",
  "room": "212",
  "beginDate": "2023-04-30",
  "endDate": "2023-06-29",
  "masterId": 10,
  "subject": 1,
  "createTime": "2023-06-01T17:08:23",
  "updateTime": "2023-06-01T17:39:58",
  "masterName": null,
  "status": null
}
```

`masterName` 和 `status` 是 null。这两个字段只有列表查询才有值：列表的 SQL 里 `left join` 了 `emp` 取班主任姓名，又用 `case when` 算了开班状态；只查一条记录时没做这些，所以是空。

接口文档里它们不是必填，那就不该输出。搜了一下，最常见的两个答案是 `@JsonInclude` 和 `@JsonIgnore`，看起来都能「去掉字段」。

## 先说结论

|                            | `@JsonInclude(NON_NULL)` | `@JsonIgnore`                  |
| -------------------------- | ------------------------ | ------------------------------ |
| 什么时候不输出             | 值是 null 时             | **永远不输出**                 |
| 有值时                     | 照常输出                 | 仍然不输出                     |
| 影响反序列化（读请求体）吗 | 不影响                   | **会，字段被整个忽略**         |
| 适用场景                   | 字段「有时没有」         | 字段「永远不该出现在 JSON 里」 |

`@JsonIgnore` 是删字段，`@JsonInclude` 是省略空值。我要的是后者。

## 为什么 `@JsonIgnore` 会把列表接口写坏

如果图省事在实体上加了它：

```java
@JsonIgnore
private String status;
@JsonIgnore
private String masterName;
```

详情接口确实干净了，但列表接口的数据会一起消失。那里 `status` 是有值的（"已开班""已结课"），可 `@JsonIgnore` 不管有没有值，一律不序列化，前端拿到的每一行都没有状态和班主任，页面直接空两列。

反序列化也躲不过。哪天你拿同一个类接请求体，前端传的 `status` 根本进不来，还不报错，默默变成 null。

## 正确写法

### 方式一：字段级（范围最小）

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
private String masterName;

@JsonInclude(JsonInclude.Include.NON_NULL)
private String status;
```

### 方式二：类级（我用的这个）

```java
import com.fasterxml.jackson.annotation.JsonInclude;

@Data
@NoArgsConstructor
@AllArgsConstructor
@JsonInclude(JsonInclude.Include.NON_NULL)
public class Clazz {
    private Integer id;
    private String name;
    private String room;
    private LocalDate beginDate;
    private LocalDate endDate;
    private Integer masterId;
    private Integer subject;
    private LocalDateTime createTime;
    private LocalDateTime updateTime;
    private String masterName;
    private String status;
}
```

同一个类，详情接口里这两个是 null 就不输出；列表接口里有值就正常输出。不用拆 VO，也不用改 SQL。

`Include` 里还有几个可选值，别背，知道差别就行：

- `NON_NULL`：只跳过 null（最常用）
- `NON_EMPTY`：null、空字符串 `""`、空集合、空数组都跳过
- `NON_ABSENT`：主要给 `Optional` / `AtomicReference` 用

字段上的注解优先于类上的。类上开了 NON_NULL，某个字段想保留 null，单独覆盖就行。

### 方式三：全局配置（慎用）

```yaml
spring:
  jackson:
    default-property-inclusion: non_null
```

一行影响整个项目。它连 `Result` 包装类也一起管：`data` 为 null 时，返回体变成 `{"code":1,"msg":"success"}`，`data` 这个 key 直接没了。有些前端会因为取不到字段报错，所以别一上来就全局开。

## 顺带：只想「不输出」但又想「能接收」

`@JsonIgnore` 双向忽略，在密码字段上最容易出事：加了它，用户提交的密码压根进不来，`login` 永远失败，还不报错。要单向控制就用：

```java
@JsonProperty(access = JsonProperty.Access.WRITE_ONLY)  // 能写进来，不输出
private String password;

@JsonProperty(access = JsonProperty.Access.READ_ONLY)   // 能输出，不接受输入
private String createTime;
```

## 验证 `NON_NULL` 和 `NON_EMPTY` 的区别

空字符串是最容易搞混的地方，跑一下就知道：

```java
Clazz c = new Clazz();
c.setName("");          // 空字符串
// masterName、status 保持 null

ObjectMapper mapper = new ObjectMapper();
```

两种配置下的输出：

```
@JsonInclude(NON_NULL)  → {"name":""}
@JsonInclude(NON_EMPTY) → {}
```

`NON_NULL` 只管 null，空字符串是有值的，照常输出。

## 结论

想「有值就返回、没值就省略」，用 `@JsonInclude(NON_NULL)`；想「这个字段永远别出现在 JSON 里」，才用 `@JsonIgnore`。前者是条件过滤，后者是永久删除。需求只是「有时没有」，你用了永久删除，总有一个有值的接口会被写坏。