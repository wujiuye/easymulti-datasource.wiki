# [easymulti-datasource-spring-boot-starter](https://github.com/wujiuye/easymulti-datasource-spring-boot-starter)

多数据源动态切换似乎已经成了微服务的标配，做过那么多项目发现每个项目都要配一个动态数据源，都要写一个切面去实现动态切换，因此，我想将这些繁琐的配置封装为starter，拿来即用。

easymulti支持主从库模式，如果多于两个数据源，可切换为普通模式使用，普通模式支持最多十个数据源。使用非常简单，只需要简单的在yml中配置数据源，就可以使用动态多数据源，然后在项目中使用注解切换数据源。并且整合了mybatis-plus，不再需要繁琐的配置。

## 提供两种动态多数据源
* 1、主从数据源
* 2、非主从的多数据源

这两种数据源互弃，使用了主从动态数据源，就不能使用非主从多数据源

## 自动整合mybatis-plus

该框架整合了mybatis-plus，mybatis-plus的配置依然按照mybatis-plus官方介绍的去配置。需要注意的是，全局配置的主键生成策略，我在代码中强制不生效了，主键生成使用数据库的自增主键。

## 连接池

数据库连接池使用的是HikariCP，可针对每个数据源单独配置连接池。

## 在项目中添加依赖

maven中使用：
```xml
<!-- https://mvnrepository.com/artifact/com.github.wujiuye/easymulti-datasource-spring-boot-starter -->
<dependency>
    <groupId>com.github.wujiuye</groupId>
    <artifactId>easymulti-datasource-spring-boot-starter</artifactId>
    <version>1.0.5</version>
</dependency>
```

gradle中使用：
```
// https://mvnrepository.com/artifact/com.github.wujiuye/miniexcel
compile group: 'com.github.wujiuye', name: 'easymulti-datasource-spring-boot-starter', version: '1.0.5'
```

需要排除spring boot的数据源自动配置：`org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration`

```java
// 只扫描被@Mapper注解的接口，避免获取service包下的一些service接口
@MapperScan(basePackages = "com.xxxx", annotationClass = Mapper.class)
// 排除spring boot的数据源自动配置
@SpringBootApplication(exclude = {org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration.class})
public class Main{
}
````

## MyBatis-Plus的配置
```yaml
mybatis-plus:
  global-config:
    # 配置开启驼峰映射
    db-column-underline: true
  mapper-locations: ["classpath:mapper/*.xml"]
```

## 使用主从数据源的配置
### 数据源配置
```yaml
easymuti:
  datasource:
    # 配置默认使用的数据源，不配置则默认使用master
    defalutDataSource: master
    # 主数据源
    master:
      jdbcUrl: 
      username: 
      password: 
      # 连接池的配置
      pool:
        useConnPool: true
        maxPoolSize: 10
        connectionTimeout: 60
        maxLifetime: 60
    # 从数据源
    slave:
      jdbcUrl: 
      username: 
      password: 
      # 连接池的配置
      pool:
        useConnPool: true
        maxPoolSize: 10
        connectionTimeout: 60
        maxLifetime: 60
```

项目中使用
```java
public class XxxController{

    @EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Master)
    public void api(){
    
    }

}
```

或者
```java
public class XxxServiceImpl{
    
    @EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Slave)
    public void api(){
    
    }

}
```

## 非主从的多数据源动态数据源

### 数据源配置
```yaml
easymuti:
  datasource:
    # 配置默认使用的数据源，不配置则默认使用master
    defalutDataSource: first
    first:
      jdbcUrl: jdbc:
      username: 
      password: 
      # 连接池的配置
      pool:
        useConnPool: true
        maxPoolSize: 10
        connectionTimeout: 60
        maxLifetime: 60
    second:
      jdbcUrl: 
      username: 
      password: 
      # 连接池的配置
      pool:
        useConnPool: true
        maxPoolSize: 10
        connectionTimeout: 60
        maxLifetime: 60
    third:
      jdbcUrl: 
      username: 
      password: 
    # ....还可以继续配置，配多少个就能用多少个
```

项目中使用
```java
public class XxxController{

    @EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.First)
    public void api(){
    
    }

}
```

或者
```java
public class XxxServiceImpl{
    
    @EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Second)
    public void api(){
    
    }
    
    @EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.third)
    public void api(){
    
    }

}
```
1～10个库可选，满足你的需求
```java
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.First)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Second)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Third)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Fourth)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Fifth)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Sixth)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Seventh)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Eighth)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Ninth)
@EasyMutiDataSource(EasyMutiDataSource.MultipleDataSource.Tenth)
```