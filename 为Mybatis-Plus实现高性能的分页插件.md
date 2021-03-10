正常情况下，mybatis-plus提供的分页插件会优化sql，优化后的查询总数的sql并不比自己写的查询总数的sql性能差。

mybatis-plus的分页插件PaginationInterceptor，支持自己写sql优化器，可通过自定义sql优化器提供分页插件的性能。
```java
 PaginationInterceptor interceptor = new PaginationInterceptor();
 interceptor.setSqlParser(自定义的sql优化器);
```

在创建分页插件时，如果不传sql优化器，则会使用mybatis-plus提供的默认优化器JsqlParserCountOptimize。而它提供的默认优化器正是使用JsqlParser这个开源的sql解析工具包实现的。

最近做的一个需求需要写复杂的SQL，且需要分页，因为项目中使用了mybatis-plus，因此分页想着使用mybatis-plus的分页插件自动完成。但是测试时发现分页性能下降，sql中的子查询并没有去掉，只是在原有sql的基础上包装了一层select count(*)。

那么，是什么原因导致的mybatis-plus分页插件性能下降，以及如何通过使用JsqlParser这个开源的sql解析工具包与mybatis-plus提供的自定义sql优化器功能，自己实现高性能的分页插件？

其实也在是在自己实现优化器的过程中，才发现在SQL解析失败的情况下，分页插件不会优化SQL，而是直接在原sql基础上直接包装一层select count(*)，导致性能下降。
```java
public SqlInfo optimizeSql(MetaObject metaObject, String sql) {
        SqlInfo sqlInfo = SqlInfo.newInstance();
        try {
            // 通过优化器优化原sql
            .......
        } catch (Throwable var11) {
            // SqlUtils.getOriginalCountSql(sql) 这句是给sql包装一层查询总数
            sqlInfo.setSql(SqlUtils.getOriginalCountSql(sql));
            return sqlInfo;
        }
    }
```

这是JsqlParserCountOptimize的源码。在解析sql出错时，不会报错，而是直接在原SQL基础上直接包装一层select count(*)。

出现使用JsqlParser解析sql失败的情况，就需要去检查自己写的sql是否有问题，首先是排除sql中字符串是否使用了双引号。如
```sql
select ifnull(NAME,"") as name from user
```

再检查sql是否使用了数据库提供的特殊函数，这种情况下JsqlParser也会解析失败，如下面这句sql，可能是因为使用了IF函数，导致JsqlParser解析sql失败。
```sql
  concat(ifnull(a.NAME,''),IF(a.NAME is null,'','>'),
        ifnull(b.NAME,''),IF(b.NAME is null,'','>'),
        ifnull(c.NAME,'')) as name
```

JsqlParser解析sql失败时，会在异常中提示sql哪个地方解析出错，所以很容易找到原因。在找到原因后，我优化了下sql。
```sql
concat(
        (case when a.`NAME` is null then '' else concat(a.`NAME`,'>') end),
        (case when b.`NAME` is null then '' else concat(b.`NAME`,'>') end),
        (case when c.`NAME` is null then '' else c.`NAME` end)
   ) as name
```

修改之后mybatis-plus的分页插件便能正常自动帮优化sql。

下面是教大家如何自己去实现一个简单的优化器，自己优化查询总数的sql。
```java
    @Bean
    @Order(10)
    public PaginationInterceptor paginationInterceptor() {
        PaginationInterceptor interceptor = new PaginationInterceptor();
        interceptor.setSqlParser((metaObject, s) -> {
            try {
                Statement jSqlParser = CCJSqlParserUtil.parse(s);
                jSqlParser.accept(new StatementVisitorAdapter() {
                    @Override
                    public void visit(Select select) {
                        select.getSelectBody().accept(new SelectVisitorAdapter() {
                            @Override
                            public void visit(PlainSelect plainSelect) {
                                if (!CollectionUtils.isEmpty(plainSelect.getSelectItems())) {
                                    // 遍历select item
                                    // 如：a.ID, a.Name, ....
                                    // 去掉嵌套子查询
                                    for (Iterator<SelectItem> iterator = plainSelect.getSelectItems().iterator();
                                         iterator.hasNext(); ) {
                                        SelectItem item = iterator.next();
                                        boolean[] flag = new boolean[]{false};
                                        // 判断是否存在子查询
                                        item.accept(new SelectItemVisitorAdapter() {
                                            @Override
                                            public void visit(SelectExpressionItem item) {
                                                item.getExpression().accept(new ExpressionVisitorAdapter() {
                                                    @Override
                                                    public void visit(SubSelect subSelect) {
                                                        flag[0] = true;
                                                    }
                                                });
                                            }
                                        });
                                        // 移除嵌套子查询
                                        if (flag[0]) {
                                            iterator.remove();
                                        }
                                    }
                                }
                            }
                        });
                    }
                });
                SqlInfo sqlInfo = SqlInfo.newInstance();
                sqlInfo.setSql(SqlUtils.getOriginalCountSql(jSqlParser.toString()));
                return sqlInfo;
            } catch (JSQLParserException e) {
                SqlInfo sqlInfo = SqlInfo.newInstance();
                sqlInfo.setSql(SqlUtils.getOriginalCountSql(s));
                return sqlInfo;
            }
        });
        return interceptor;
    }
```

在解析sql异常时，不能抛出异常，而是跳过优化，直接使用原sql。毕竟业务功能第一，不能影响系统的正常运行，这也是mybatis-plus的分页插件性能会下降的原因。

jSqlParser这个工具包使用了访问者模式让我们去修改sql，CCJSqlParserUtil.parse(s)解析sql，之后就可以通过accept去访问sql的每个部分，因为我想去掉sql中select部分嵌套的子查询，因此第一步就是访问select部分。
```java
jSqlParser.accept(new StatementVisitorAdapter() {
            @Override
            public void visit(Select select) {
        });
```

拿到select部分之后，可以继续accept去遍历每一个选项，查看是否存在子查询情况，如果存在则将这个选项移除掉。如
```sql
select a.id,
(select b.`NAME` from b where b.`ID`=a.`B_ID`) as name
from a
```

去掉子查询后就是
```sql
select id from a
```

拿优化后的sql再包装一层select count(*)就能自己实现一个简单的高性能分页插件。

比如
```sql
select count(*) from (
        select a.`ID`,a.`NAME`,
        (select b.`NAME` from b where b.`ID`=a.`B_ID`) as bname
        from a
        where .....
) as total;
```

使用自己写的优化器优化后的查询总数的sql
```sql
select count(*) from (
        select a.`ID`,a.`NAME`
        from a
        where .....
) as total;
```

而使用mybatis-plus提供的优化器优化后的查询总数的sql是
```sql
select count(*) from (
        select a.`ID`
        from a
        where .....
) as total;
```