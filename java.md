# JAVA知识点
## JDK8新特性
### 注解@FunctionInterface
* @FunctionInterface标记在接口上声明函数式接口，是指仅仅只包含一个抽象方法的接口。

````$xslt
1、该注解只能标记在"有且仅有一个抽象方法"的接口上。
2、JDK8接口中的静态方法和默认方法，都不算是抽象方法。
3、接口默认继承java.lang.Object，所以如果接口显示声明覆盖了Object中方法，那么也不算抽象方法。
4、该注解不是必须的，如果一个接口符合"函数式接口"定义，那么加不加该注解都没有影响。加上该注解能够更好地让编译器进行检查。如果编写的不是函数式接口，但是加上了@FunctionInterface，那么编译器会报错
````

## Lambda 表达式
### 语法
````
(parameters) -> expression
或
(parameters) ->{ statements; }
````
* 可选类型声明：不需要声明参数类型，编译器可以统一识别参数值。
* 可选的参数圆括号：一个参数无需定义圆括号，但多个参数需要定义圆括号。
* 可选的大括号：如果主体包含了一个语句，就不需要使用大括号。
* 可选的返回关键字：如果主体只有一个表达式返回值则编译器会自动返回值，大括号需要指定明表达式返回了一个数值。
### 变量作用域
     lambda 表达式只能引用标记了 final 的外层局部变量，这就是说不能在 lambda 内部修改定义在域外的局部变量，否则会编译错误。

## java.beans.Introspector 内省
JavaBean 类属性、事件的一种缺省处理方法

### 使用方式 
````
BeanInfo beanInfo=Introspector.getBeanInfo(UserInfo.class);
PropertyDescriptor[] proDescrtptors=beanInfo.getPropertyDescriptors();
````

### commons-beanutils
apache提供的javaBean工具类，其实现方式使用了Introspector, 依赖于commons-logging
````
<!-- https://mvnrepository.com/artifact/commons-beanutils/commons-beanutils -->
<dependency>
    <groupId>commons-beanutils</groupId>
    <artifactId>commons-beanutils</artifactId>
    <version>1.9.4</version>
</dependency>
````
## 注解
### @PostConstruct
  该注解被用来修饰一个非静态的void（）方法。被@PostConstruct修饰的方法会在服务器加载Servlet的时候运行，并且只会被服务器执行一次。PostConstruct在构造函数之后执行，init（）方法之前执行。
  
### Conditions BEAN条件
````
@ConditionalOnBean	在存在某个bean的时候
@ConditionalOnMissingBean	不存在某个bean的时候
@ConditionalOnClass	当前classpath可以找到某个类型的类时
@ConditionalOnMissingClass	当前classpath不可以找到某个类型的类时
@ConditionalOnResource	当前classpath是否存在某个资源文件
@ConditionalOnProperty	当前jvm是否包含某个系统属性为某个值
@ConditionalOnWebApplication	当前spring context是否是web应用程序
@OnExpressionCondition
````

## transient
将不需要序列化的属性前添加关键字transient，序列化对象的时候，这个属性就不会被序列化。


### 对象类型
PO (Persistent Object)
BO (Business Object)
VO (Value Object ? View Object)
DTO (Data Transfer Object)
DAO (Data Access Object)
POJO (Plain Ordinary Java Object) 持久化后即PO
