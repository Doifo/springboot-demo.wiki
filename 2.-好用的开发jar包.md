## lombok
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

## fastjson
fastjson包含了一些json解析及对象转json的方法，很好用

### 引入fastjson
```xml
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>fastjson</artifactId>
    <version>1.2.83</version>
</dependency>
```

### 常用方法及注解
```java
// 转成json
String jsonStr = JSON.toJSONString(object);

// 解析json
Object obj = JSON.parseObject(jsonStr, Object.class);
List<String> strList = JSON.parseArray(jsonStr, String.class);
```

```java
// 成员变量对应json字段
@JSONField(name = "name")
private String name;
```