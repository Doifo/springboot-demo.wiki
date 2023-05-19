## 基本的HTTP接口
1. 首先web应用需要添加依赖
    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    ```

2. 创建你的Controller，为它添加@RestController注解，这个注解用于标记类，该类将处理HTTP请求，并使用@ResponseBody注释将响应序列化为JSON，这样就有了一个接口类
3. 在方法上增加@RequestMapping来添加接口
    ```java
    @RestController(method = RequestMethod.GET, value = "/hello")
    public class HelloController {
        @RequestMapping("/hello")
        public String hello() {
            return "Hello World";
        }
    }
    ```
4. 这样我们就有了一个最基本的接口，测试一下

## 接口参数
我们在上面学习了怎样写一个基本的http接口，你可能发现了上面的接口没有包含参数，http传参主要有三种方法

1. 请求体
```java
@RequestMapping(method = RequestMethod.POST, value = "/greet1")
public String greet1(@RequestBody Human human) {
    return "Hello " + human.getName();
}
```

2. 请求参数
```java
@RequestMapping(method = RequestMethod.GET, value = "/greet2")
public String greet2(@RequestParam("name") String name) {
    return "Hello " + name;
}
```

3. 路径参数
```java
@RequestMapping(method = RequestMethod.GET, value = "/greet3/{human_name}")
public String greet3(@PathVariable("human_name") String name) {
    return "Hello " + name;
}
```

## 参数校验
对于参数校验，我们使用的是 javax.validation 校验框架，该框架下包含很多校验注解
```
AssertFalse，AssertTrue，DecimalMax，DecimalMin，Digits，Email，Future，FutureOrPresent，Max，Min，Negative，NegativeOrZero，NotBlank，NotEmpty，NotNull，Null，Past，PastOrPresent，Pattern，Positive，PositiveOrZero，Size
```

### 引入依赖
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

### 使用
使用时在需要校验的字段添加注释，填写对应的条件就可以，更多使用方法参见`http://121.37.242.184/2021/04/13/javax.validation(%E4%B8%80)%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8/`
```java
@NotNull(message = "Name cannot be null")
private String name;

@Min(value = 18, message = "Age should not be less than 18")
private int age;
```


### 自定义返回体
在Spring Boot中，如果参数校验失败，会抛出MethodArgumentNotValidException异常。您可以使用@ExceptionHandler注释来处理此异常，并返回自定义错误消息。
```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseBody
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ResponseBean handleValidationExceptions(MethodArgumentNotValidException ex) {
        List<String> errors = new ArrayList<>();
        ex.getBindingResult().getAllErrors().forEach((error) -> {
            String errorMessage = error.getDefaultMessage();
            errors.add(errorMessage);
        });
        String errorResponse = String.join(",", errors);
        ResponseBean responseBean = new ResponseBean();
        responseBean.setErrorMsg(errorResponse);
        responseBean.setCode(HttpStatus.BAD_REQUEST.value());
        return responseBean;
    }
}
```