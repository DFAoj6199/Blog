# 别拿 @JsonIgnore 省事：Jackson 去掉 null 字段的正确写法

*2026 年 12 月 2 日｜Spring Boot 4.0.10 / Jackson 2.21.8 / JDK 25 / MyBatis*

---

刚写完「根据 ID 查班级」，接口返回长这样：

```JSON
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

最后两个字段是 `null`。这两个字段本来就是给列表页用的——列表的 SQL 里 `left join` 了 `emp` 拿班主任名字，又用 `case when` 算了开班状态；查单条详情时没走这些逻辑，所以空着。

接口文档里它们不是必填，那就不该吐出来。搜了一圈，最常见的是 `@JsonInclude` 和 `@JsonIgnore`，看着都能「把字段弄没」。

## 先说结论

|                            | **@JsonInclude(NON_NULL)** | **@JsonIgnore**              |
| -------------------------- | -------------------------- | ---------------------------- |
| 值为 `null` 时             | 不输出                     | 不输出                       |
| 值为非 `null` 时           | 照常输出                   | 依然不输出                   |
| 影响反序列化（收请求体）吗 | 不影响                     | 会，字段整个被忽略           |
| 适合什么情况               | 字段「有时没有」           | 字段「永远别出现在 JSON 里」 |

`@JsonIgnore` 是删字段，`@JsonInclude` 是省略空值。我要的是后者。

## 为什么 @JsonIgnore 会把列表接口写坏

如果图省事直接在实体类上加 `@JsonIgnore`：

```Java
@JsonIgnore
private String status;

@JsonIgnore
private String masterName;
```

详情接口确实干净了，但列表接口的数据也会一起丢。列表里 `status` 明明有值（`"已开班"`、`"已结课"`），可 `@JsonIgnore` 不管有没有值，一律不序列化，前端页面直接空出两列。

反序列化也躲不开。哪天拿同一个类接请求体，前端传的 `status` 根本进不来，还不报错，默默变成 `null`。

## 正确写法

### 1. 字段级（范围最小）

```Java
@JsonInclude(JsonInclude.Include.NON_NULL)
private String masterName;

@JsonInclude(JsonInclude.Include.NON_NULL)
private String status;
```

### 2. 类级（我用的这个）

```Java
package com.example.pojo;

import com.fasterxml.jackson.annotation.JsonInclude;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.time.LocalDate;
import java.time.LocalDateTime;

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

同一个类，单查时这两个为 `null` 就不输出，列表查时有值就正常输出。不用拆 VO，也不用改 SQL。

`Include` 还有几个常用值，不用背，知道分界线就行：

- `NON_NULL`：只跳过 `null`（最常用）
- `NON_EMPTY`：`null`、空字符串 `""`、空集合、空数组都跳过
- `NON_ABSENT`：主要给 `Optional`、`AtomicReference` 用

字段上的注解优先于类上的。类上开了 `NON_NULL`，某个字段想强行保留 `null`，在字段上单独标就行。

### 3. 全局配置（慎用）

```yaml
spring:
  jackson:
    default-property-inclusion: non_null
```

一行管全项目，连统一返回类 `Result` 也会被带进去。比如 `data` 为 `null` 时，返回体可能变成 `{"code":1,"msg":"success"}`，`data` 这个 key 直接没了。有些前端会因为拿不到 `data` 报错，别一上来就全局开。

## 顺带一提：只想「不输出」但要「能接收」

`@JsonIgnore` 是双向的，放密码字段上最容易出事：用户登录传过来的 `password` 直接被丢掉，还不报错，登录永远失败。

只想单向控制，用 `@JsonProperty(access = ...)`：

```Java
// 能写进来，不输出
@JsonProperty(access = JsonProperty.Access.WRITE_ONLY)
private String password;

// 能输出，不接受外部传值
@JsonProperty(access = JsonProperty.Access.READ_ONLY)
private LocalDateTime createTime;
```

## 测一下 NON_NULL 和 NON_EMPTY 的区别

空字符串 `""` 最容易搞混，用 `ObjectMapper` 跑一下就明白了：

```Java
Clazz c = new Clazz();
c.setName(""); // 空字符串
// masterName、status 保持 null

ObjectMapper mapper = new ObjectMapper();
```

- `@JsonInclude(NON_NULL)` → `{"name":""}`
- `@JsonInclude(NON_EMPTY)` → `{}`

`NON_NULL` 只管 `null`，空字符串算有值，会正常吐出来。

## 结论

想「有值就返回、没值就省略」，用 `@JsonInclude(NON_NULL)`；想「这个字段永远别出现在 JSON 里」，才用 `@JsonIgnore`。前者是按条件过滤，后者是永久删除。需求只是「有时没有」，你用了永久删除，总有一个有值的接口会被写坏。