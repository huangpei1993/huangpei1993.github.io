---
title: Spring 的五条主线
date: 2026-12-01 09:13:41
tags:
---

## 主线一：Bean的一生——所有问题的地基
1. 实例化：反射创建对象，属性全是默认值
2. 属性注入：把依赖的对象塞进去，`@Autowired`干活的地方
3. 初始化：
Aware回调->BeanPostProcessor前置->@PostConstruct->InitializingBean->后置处理  
AOP代理生成的地方
4. 使用与销毁：容器关闭时执行`@PreDestroy`/`DiposableBean`

## 主线二：循环依赖与三级缓存——分水岭中的分水岭
三级缓存各司其职：

- 一级缓存（完整成品Bean）：singletonObjects，放已经走完四步的Bean
- 二级缓存（提前暴露的半成品）：earlySingletonObjects，属性注入完但未初始化
- 三级缓存（ObjectFactory工厂）：singletonFactories，用来生成早期引用，**解决AOP**

### 为什么不能只有二级缓存

1. 情况1：没有 AOP 时，二级缓存就够了——半成品直接放二级，其它对象拿到就能用
2. 情况2：有 AOP 时不行，AOP 需要生成代理对象，代理对象必须在 Bean 初始化之后才能创建
3. Spring的做法：三级缓存放在一个工厂里，有对象来取时，通过工厂跟`getEarlyBeanReference`提前生成代理对象，把代理对象暴露出来。

## 主线三：AOP与代理方式——考察细节

### JDK动态代理和CGLIB有什么区别

JDK动态代理：基于接口，通过Proxy和InvocationHandler生成实现同一个接口的代理类；
CGLIB：基于继承，通过字节码技术生成子类作为代理类，不需要接口，但无法代理final类和final方法；

### AOP什么时候失效？
1. 同类内部方法调用
2. private方法和final方法CGLIB无法重写
3. 对象不是Spring管理的，即自己new出来的对象

**解决**
1. 内部调用实效的解决方法：获取代理对象来调用，可以通过`AopContext.currentProxy`或者注入自身

## 主线四：spring事务失效的六种场景——业务面试必考
1. 同类内部调用：原因是为使用代理对象
2. 方法非public的：spring事务基于代理，非public方法无法被代理
3. 没有正确的抛出异常：吞异常或者抛出的异常不是回滚异常的子类
4. 自己new的对象：不在spring容器里面，所以没有生成对象
5. 数据库引擎不支持事务：如MyISAM

## 主线五：SpringBoot的自动装配原理——Spring Boot 的核心问题
核心三个类：
1. `@SpringBootApplication`：包含`@EnableAutoConfiguration`，
2. `@AutoConfigurationImportSelector`：导入配置类，
3. `META-INF/spring/AutoConfiguration.imports`：声明所有自动配置类，再按`@Conditional`系列注解筛选，符合条件的才导入。