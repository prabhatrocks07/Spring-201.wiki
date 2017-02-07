[Spring Docs] (http://docs.spring.io/spring/docs/current/spring-framework-reference/html/aop.html)

http://docs.spring.io/spring/docs/current/spring-framework-reference/html/aop.html

## Spring AOP Overview

* Cross cutting concerns - logging, security, transaction etc. Functionalities which are not business specific but spans across all business modules.
* Shortcoming - The cross cutting concerns pollutes the business logic code.
* The main purpose of Spring AOP is that you don't pollute the business logic code.
* We keep the cross-cutting concerns in separate classes, also known as Aspect classes - Logger Classes, Security Classes.
* Spring framework creates beans/objects of the aspect classes. And, Spring framework also creates beans of business logic classes.

Spring AOP takes out the direct dependency of cross-cutting tasks from classes that we can’t achieve through normal object oriented programming model. For example, we can have a separate class for logging but again the functional classes will have to call these methods to achieve logging across the application.

### How is Spring AOP achieved?

Spring creates a proxy object which envelops around Business Objects and Aspect Objects( Cross cutting concerns - logging) 
  
  `Proxy Object -> Employee Object + Logging Object`

For annotation based AOP, the AppConfig class should be annotated with @Configuration @EnableAutoJProxy for creating business beans & aspect beans.

##  Aspect Oriented Programming Core Concepts

Before we dive into implementation of Spring AOP implementation, we should understand the core concepts of AOP.

### Aspect

An aspect is a class that implements enterprise application concerns that cut across multiple classes, such as transaction management, logging & security. Aspects can be a normal class configured through Spring XML configuration or we can use Spring AspectJ integration to define a class as Aspect using @Aspect annotation.

### Join Point

A join point is the specific point in the application such as method execution, exception handling, changing object variable values etc. In Spring AOP, a join points is always the execution of a method or function call.