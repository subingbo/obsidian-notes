
`@Transactional` 的参数主要用于控制 **事务传播行为、隔离级别、超时时间、只读属性和异常回滚规则**。面试中最重要的是 `propagation`、`isolation` 和 `rollbackFor`。

## **1. @Transactional 常用参数**

|参数|类型|默认值|作用|
|---|---|---|---|
|`propagation`|Propagation|REQUIRED|事务传播行为|
|`isolation`|Isolation|DEFAULT|事务隔离级别|
|`timeout`|int|-1|事务超时时间，单位秒|
|`readOnly`|boolean|false|是否为只读事务|
|`rollbackFor`|Class[]||指定哪些异常触发回滚|
|`noRollbackFor`|Class[]||指定哪些异常不触发回滚|
|`rollbackForClassName`|String[]||根据异常类名指定回滚规则|
|`noRollbackForClassName`|String[]||根据异常类名指定不回滚规则|
|`transactionManager`|String|""|指定使用哪个事务管理器|

其中 `value` 是 `transactionManager` 的别名，两者作用相同。

## **2. 重点参数详解**

**（1）propagation：事务传播行为**

用于控制一个事务方法调用另一个事务方法时，应该如何处理事务。

Spring 一共有 7 种传播行为：

|传播行为|含义|
|---|---|
|REQUIRED|如果当前存在事务，就加入；不存在就创建新事务|
|REQUIRES_NEW|无论当前是否存在事务，都创建新事务，原事务挂起|
|SUPPORTS|当前存在事务就加入，不存在就以非事务方式执行|
|NOT_SUPPORTED|以非事务方式执行，如果当前存在事务则挂起|
|MANDATORY|必须在已有事务中执行，没有事务就抛出异常|
|NEVER|必须在非事务环境中执行，存在事务就抛出异常|
|NESTED|当前存在事务时，在嵌套事务中执行|

最常见的是 `REQUIRED`，也是默认值。

举个例子：

```
@Service
public class OrderService {

    @Transactional
    public void createOrder() {
        orderMapper.insert(order);
        stockService.reduceStock();
    }
}
```

```
@Service
public class StockService {

    @Transactional(propagation = Propagation.REQUIRED)
    public void reduceStock() {
        stockMapper.reduce();
    }
}
```

执行过程：

1. `createOrder()` 开启事务。
    
2. 调用 `reduceStock()`。
    
3. 发现当前已经存在事务，因此 `reduceStock()` 加入当前事务。
    
4. 如果 `reduceStock()` 抛出符合回滚规则的异常，整个事务回滚，包括订单插入。
    

注意：这里两个方法需要通过 Spring 代理调用才能正常应用对应的事务增强。

**（2）isolation：事务隔离级别**

用于控制多个并发事务之间的数据可见性，主要解决脏读、不可重复读和幻读问题。

Spring 提供 5 种选项：

|隔离级别|含义|
|---|---|
|DEFAULT|使用数据库默认隔离级别|
|READ_UNCOMMITTED|读未提交|
|READ_COMMITTED|读已提交|
|REPEATABLE_READ|可重复读|
|SERIALIZABLE|串行化|

MySQL InnoDB 默认隔离级别是 `REPEATABLE_READ`。

例如：

```
@Transactional(isolation = Isolation.READ_COMMITTED)
public void queryOrder() {
    // 业务代码
}
```

这里将事务隔离级别设置为读已提交。

**（3）timeout：事务超时时间**

单位是秒，超过指定时间，事务管理器会尝试回滚事务。

```
@Transactional(timeout = 5)
public void createOrder() {
    // 事务超时时间为 5 秒
}
```

默认 `-1` 表示不设置超时时间。

注意：超时时间主要针对新启动的事务，加入已有事务时通常沿用已有事务的超时设置。

**（4）readOnly：只读事务**

用于告诉事务管理器，这个事务主要用于读取数据。

```
@Transactional(readOnly = true)
public List<Order> queryOrders() {
    return orderMapper.selectAll();
}
```

它可以让部分数据库或持久化框架进行优化，但它并不是一个绝对禁止写操作的安全限制。

**（5）rollbackFor：指定回滚异常**

这是你刚才那道题最重要的参数。

默认情况下：

- `RuntimeException`：回滚。
    
- `Error`：回滚。
    
- 普通受检异常，例如 `IOException`：不回滚。
    

如果希望所有 Exception 及其子类都触发回滚：

```
@Transactional(rollbackFor = Exception.class)
public void createOrder() throws IOException {
    orderMapper.insert(order);
    throw new IOException();
}
```

如果希望某种异常不触发回滚，可以使用 `noRollbackFor`：

```
@Transactional(noRollbackFor = IOException.class)
public void createOrder() throws IOException {
    orderMapper.insert(order);
    throw new IOException();
}
```

这里即使抛出 `IOException`，也不会因为这个异常触发事务回滚。

## **3. 面试中常见的组合用法**

实际开发中，可以根据业务需求组合多个参数：

```
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.REPEATABLE_READ,
    timeout = 10,
    readOnly = false,
    rollbackFor = Exception.class
)
public void createOrder() throws Exception {
    // 1. 创建订单
    orderMapper.insert(order);

    // 2. 扣减库存
    stockMapper.reduceStock();

    // 3. 更新账户
    accountMapper.updateBalance();
}
```

这段代码的含义是：

- 如果当前没有事务，就创建一个事务；如果有，就加入已有事务。
    
- 使用可重复读隔离级别。
    
- 超时时间设置为 10 秒。
    
- 不是只读事务。
    
- 遇到 Exception 及其子类异常时触发回滚。
    

## **4. 这道面试题还需要掌握的两个追问**

**问题一：为什么同一个类内部通过 this 调用另一个** `@Transactional` **方法，事务可能不生效？**

因为 Spring 默认通过 AOP 代理实现声明式事务。

外部调用经过 Spring 代理对象时，代理对象会执行事务增强逻辑；但是 `this.method()` 是对象内部直接调用，不会经过代理对象，因此被调用方法上的事务配置通常不会生效。

**问题二：**`@Transactional` **加在 private 方法上为什么通常不生效？**

因为 Spring 默认的代理模式无法通过代理正常拦截 private 方法。通常应该将事务注解放在可以通过代理调用的 public 方法上。

**建议你记住一个核心框架：**

`@Transactional` 的参数可以分为四个方向：`propagation` 决定事务怎么传播，`isolation` 决定事务之间怎么隔离，`timeout` 和 `readOnly` 控制事务执行属性，`rollbackFor` 和 `noRollbackFor` 控制异常回滚规则。

这几个参数中，面试优先掌握 `propagation`、`rollbackFor`，其次是隔离级别。


你觉得它们差不多是有原因的：**当内层事务执行失败时，两者确实表现得比较相似；真正的区别在于内层事务执行成功后，外层事务又失败了怎么办。**

关键是理解：`NESTED` 和 `REQUIRES_NEW` 的内层事务是否能够独立提交。

### **1. 假设内层事务执行成功，外层事务失败**

假设有两个操作：

- 外层事务 T1：创建订单。
    
- 内层事务 T2：记录日志。
    

**情况一：使用 NESTED**

```
@Transactional
public void createOrder() {
    orderMapper.insert(order);  // 操作 A

    logService.saveLog();       // 操作 B，NESTED

    throw new RuntimeException("订单创建失败");
}
```

执行过程：

1. 开启外层事务 T1。
    
2. 插入订单 A。
    
3. 创建保存点 S1。
    
4. 插入日志 B。
    
5. 内层方法正常执行结束，但没有真正提交。
    
6. 外层抛出异常，整个 T1 回滚。
    

最终结果：

订单 A

回滚

日志 B

回滚

因为两次操作属于同一个物理事务。

**情况二：使用 REQUIRES****_****NEW**

把日志方法改成：

```
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void saveLog() {
    logMapper.insert(log);
}
```

执行过程：

1. 开启外层事务 T1。
    
2. 插入订单 A。
    
3. 挂起 T1。
    
4. 创建独立事务 T2。
    
5. 插入日志 B。
    
6. T2 正常提交。
    
7. 恢复 T1。
    
8. 外层抛出异常，T1 回滚。
    

最终结果：

订单 A

回滚

日志 B

保留

因为日志已经在独立事务 T2 中提交。

### **2. 两者真正的区别**

|对比|NESTED|REQUIRES_NEW|
|---|---|---|
|物理事务|同一个|独立的|
|实现方式|Savepoint|独立事务|
|内层成功后|等待外层提交|内层立即提交|
|内层失败|回滚到保存点|回滚整个内层事务|
|外层失败|内层一起回滚|不影响已经提交的内层事务|
|数据库连接|通常共用|通常需要额外连接|

### **3. 用一句话记住**

- `NESTED`：**局部回滚，全局提交。** 内层可以单独回滚，但不能脱离外层独立提交。
    
- `REQUIRES_NEW`：**独立回滚，独立提交。** 内层事务完全独立于外层事务。
    

你可以这样理解：

`NESTED` 就像在一个大事务里面设置了一个存档点，可以回到存档点，但最终还是由大事务决定是否保存。

`REQUIRES_NEW` 则像单独开了一个事务，这个事务自己决定是否提交，不需要等待外层事务。

**面试时最值得记住的判断场景：内层成功、外层失败。NESTED 全部回滚，REQUIRES****_****NEW 内层保留。** 这就是两者最本质的区别。
