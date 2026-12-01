# PageHelper 只打印 COUNT 语句，不运行分页查询语句

*2026年12月1日*
*环境：Spring Boot 4.0.10 / mybatis-spring-boot-starter 4.0.1 / pagehelper-spring-boot-starter 4.1.1 / MySQL 8 / JDK 25*

---

## 现象

使用 `PageHelper` 快速实现分页查询时，只执行了其中的 `COUNT` 语句： 
```sql
SELECT count(0) FROM emp e LEFT JOIN dept d ON e.dept_id = d.id
WHERE e.name LIKE concat('%', ?, '%')
```

而未执行另一条正常的分页语句：

```sql
select e.*, d.name deptName from emp e left join dept d on e.dept_id = d.id 
WHERE e.name like concat('%',?,'%') 
order by update_time desc LIMIT ?
```

接口返回：

```json
{
    "code": 1,
    "data": {
        "total": 4,
        "rows": []
    },
    "msg": "success"
}
```

日志显示：

```text
==>  Preparing: SELECT count(0) FROM emp e LEFT JOIN dept d ON e.dept_id = d.id WHERE e.name LIKE concat('%', ?, '%')
==> Parameters: 阮(String)
<==    Columns: count(0)
<==        Row: 4
<==      Total: 1
Closing non transactional SqlSession [org.apache.ibatis.session.defaults.DefaultSqlSession@21c0b5f4]
```

## 错误猜测

首先排查了 `EmpServiceImpl` 实现类，发现并没有逻辑问题，随后范围扩大到 `Controller` 、  `Mapper` 层以及 `MyBatis` 配置文件，均未发现代码问题，且单独运行该 `SQL`语句后能够正常得出查询结果。

由此转向发出请求的地址。

## 定位

发现发生错误的请求地址为 `/emps?page=2&pageSize=5` *（无关参数及域名已省略）*，在此条件下，得到的分页查询结果**少于5条**，而第二页起始索引应为**5**，因此不会执行查询。

在 `pagehelper 6.1.1` 的源码中，`AbstractHelperDialect#afterCount` 最后一行是：

```java
return page.getPageNum() > 0 && count > page.getStartRow(); 
```

也就是说，`COUNT`查完发现 `count <= startRow` 时返回 `false`， `PageInterceptor` 随即构造一个空 `ArrayList` 直接返回，此时不会拼接分页 `SQL` 语句。

## 结论

```text
startRow = (pageNum - 1) * pageSize
```

当 `count <= startRow` 时，`PageHelper` 跳过查询，会直接返回空列表。

