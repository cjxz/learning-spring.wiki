SpEL

### 概念：

最直白的描述：类似于JavaScript中的eval表达式。用来执行字符串。将expression string当做java代码运行

### 最简单的使用：

```java
public static void simpleDemo(){
        //类似eval函数
        ExpressionParser parser = new SpelExpressionParser();
        Expression exp = parser.parseExpression("'Hello'+'world'");
        String msg = (String)exp.getValue();
        System.out.println(msg);

        exp = parser.parseExpression("'hello world'.split(' ')");
        String[] arr = (String[])exp.getValue();
        System.out.println(arr);
    }
```

- `parser.parseExpression("'Hello'+'world'")`作用是将两个字符串连接起来。等价于`String msg = "Hello"+"world"`在Expression表达式中字符串使用''表示
- `parser.parseExpression("'hello world'.split(' ')");`是调用String对象的split方法使用空格来切割字符串

### 操作对象属性

```java
    public static void ExpressionByObject(){
        //创建ExpressionParser用来处理spEL
        ExpressionParser parser = new SpelExpressionParser();

        //执行spEL的上下文环境
        UserInfos userInfos = new UserInfos();
        userInfos.setUid(1);
        userInfos.setUsername("zhuchao");
        EvaluationContext context = new StandardEvaluationContext(userInfos);

        //这里使用InternalSpelExpressionParser(this.configuration).doParseExpression(expressionString, context);
        //返回的是SpelExpression
        Expression exp = parser.parseExpression("username");
        String userName = exp.getValue(context,String.class);
        System.out.println(userName);
    }
```

操作对象属性的方式是需要限定一个Expression上下文环境，这样在执行语句时就是在这个上下文环境中执行的。例如上面的例子。`parser.parseExpression("username");`定义Expression语句，然后在`exp.getValue(context,String.class);`中获得username的属性值，限定了使用context来作为取值环境。并且返回的数据是String对象。创建上下文环境也很简单`new StandardEvaluationContext(RootObject)`传入一个根对象，那么执行表达式的上下文环境就是这个RootObject

### 执行对象方法

```java
    public static void ExpressionByMethod(){
        //创建ExpressionParser用来处理spEL
        ExpressionParser parser = new SpelExpressionParser();

        //执行spEL的上下文环境
        UserInfos userInfos = new UserInfos();
        userInfos.setUid(1);
        userInfos.setUsername("zhuchao");
        EvaluationContext context = new StandardEvaluationContext(userInfos);

        Expression exp = parser.parseExpression("getInfo()");
        String userName = exp.getValue(context,String.class);
        System.out.println(userName);


    }
```

*我们在UserInfos类中创建getInfo()方法*流程和前面基本一样，只是Expression表达式变为方法`parser.parseExpression("getInfo()");`这样SpEL知道我们想要调用getInfo()方法，帮助我们执行

### 执行集合

```java
    public static void ExpressionByCollection(){
        //创建ExpressionParser用来处理spEL
        ExpressionParser parser = new SpelExpressionParser();

        //执行spEL的上下文环境
        UserInfos userInfos = new UserInfos();
        EvaluationContext context = new StandardEvaluationContext(userInfos);

        Expression exp = parser.parseExpression("getList()");
        List<UserInfos> userName = exp.getValue(context, List.class);
        for(UserInfos temp : userName){
            System.out.println(temp.getInfo());
        }
    }
```

处理方式和执行方法保持一致，只是在返回结果和执行的方法有所改变：`parser.parseExpression("getList()")` 和`exp.getValue(context, List.class);`

### 在配置文件中使用SpEL

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/aop
        http://www.springframework.org/schema/aop/spring-aop-4.3.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context-4.3.xsd
        ">
        <context:property-placeholder location="expression/expression_data.properties"/>
        <bean id="user" class="com.cjxz.expressiontest.UserInfos">
            <property name="uid" value="${uid}"/>
            <property name="username" value="${userName}"/>
        </bean>
</beans>
```

新增Properties文件

```properties
userName=zhuchao
uid = 1
```

测试类

```java
    public static void ExpressionByConfig(){
        ApplicationContext context = new ClassPathXmlApplicationContext("expression/services_expression.xml");
        UserInfos userInfos = context.getBean("user",UserInfos.class);
        System.out.println(userInfos.getInfo());
    }
#################输出结果####################
userName:zhuchaouid:1
```

在xml里面使用SpEL需要导入context命名空间，在引用中使用`${pro_name}`来引用

### 使用注解方式

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:aop="http://www.springframework.org/schema/aop"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
        https://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/aop
        http://www.springframework.org/schema/aop/spring-aop-4.3.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context-4.3.xsd
        ">
    <context:property-placeholder location="expression/expression_data.properties"/>
    <context:annotation-config/>
    <context:component-scan base-package="com.cjxz.expressiontest"/>
</beans>
```

全部使用注解实现，上面需要指定扫描路径

Properties文件

```properties
userName=zhuchao
uid=1
userName1=zhuchao1
uid1=2
```

实体类

```java
@Component("user1")
public class CopyUserInfos {
    @Value("${uid1}")
    private Integer uid;
    @Value("${userName1}")
    private String username;
    //省略get/set方法
}
```

测试类

```java
    public static void ExpressionByAnnotation(){
        ApplicationContext context = new ClassPathXmlApplicationContext("expression/services_expression.xml");
        CopyUserInfos userInfos = context.getBean("user1",CopyUserInfos.class);
        System.out.println(userInfos.getInfo());
    }
```


