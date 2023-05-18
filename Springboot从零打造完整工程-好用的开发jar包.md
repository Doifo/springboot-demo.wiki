# lombok
lombok包含了一些java实用的工具，可以节约开发成本。

### 引入lombok
```xml
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
</dependency>
```

### 常用注解
@Getter @Setter: 可以为类中成员变量添加getter和setter方法

```java
@Getter
@Setter
public class Human {
    private String name;
}
```

其他常用的方法包括:@NonNull, @ToString, @EqualsAndHashCode, @Data, @Cleanup, @Synchronized, @SneakyThrows