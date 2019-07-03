### @MethodCounter 计算方法调用次数
使用@MethodCounter注解在我们的方法上即可使用，例如：
![](https://i.imgur.com/FKCepyl.png)

获取调用的次数是：
```java
Long num = MethodCounterAspect.cacheMap.get("方法名");
```
**注意：不支持分布式系统，只能计算当前服务器方法调用的次数。**
