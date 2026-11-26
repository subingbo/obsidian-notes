## 1. 基本执行顺序

- `try`：执行可能发生异常的代码。
    
- `catch`：捕获并处理匹配类型的异常。
    
- `finally`：无论 try 是否发生异常，正常离开 try/catch 前都会执行（JVM 非正常终止等特殊情况除外）。
    

执行流程：

- try 正常执行：`try → finally`
    
- try 发生异常且被捕获：`try → catch → finally`
    
- try 发生异常但未被捕获：`try → finally → 异常继续向外抛出`
    

## 2. finally 与 return 的关系

**核心：执行 return 时，先确定返回值，再执行 finally。**

### 情况一：finally 修改基本类型局部变量

```
public static int test() {
    int i = 1;
    try {
        i = 2;
        return i;
    } finally {
        i = 4;
    }
}
```

返回值：`2`

原因：执行 `return i` 时，已经暂存返回值 2。finally 修改 i 不会改变已暂存的返回值。

### 情况二：finally 中有 return

```
try {
    return 2;
} finally {
    return 4;
}
```

返回值：`4`

原因：finally 中的 return 会覆盖之前尚未完成的 return。

### 情况三：try 中发生异常，finally 中有 return

```
try {
    int i = 1 / 0;
} finally {
    return 4;
}
```

返回值：`4`

原因：finally 中的 return 会吞掉 try 中原本要向外抛出的异常。

## 3. catch 与 finally 的关系

catch 执行完毕后，同样会执行 finally。

```
try {
    int i = 1 / 0;
    return 1;
} catch (Exception e) {
    return 3;
} finally {
    return 4;
}
```

最终返回：`4`

执行顺序：

1. try 发生 ArithmeticException。
    
2. catch 捕获异常，准备返回 3。
    
3. finally 执行，返回 4。
    
4. finally 的 return 覆盖 catch 的 return。
    

## 4. 异常与 finally 的优先级

|try/catch 中的结果|finally 中的结果|最终结果|
|---|---|---|
|return 2|正常结束|返回 2|
|return 2|return 4|返回 4|
|抛出异常 A|正常结束|抛出异常 A|
|抛出异常 A|return 4|返回 4，异常 A 被吞掉|
|抛出异常 A|抛出异常 B|抛出异常 B，异常 A 被覆盖|

## 5. 面试记忆要点

1. finally 通常一定会执行，即使 try 或 catch 中存在 return。
    
2. return 执行时先确定返回值，再执行 finally。
    
3. finally 仅修改基本类型局部变量，不会改变已经暂存的返回值。
    
4. finally 中的 return 会覆盖之前的 return，也可能吞掉异常。
    
5. finally 中抛出新异常，会覆盖之前待完成的 return 或异常。
    
6. catch 只捕获 try 中匹配类型的异常，catch 自身抛出的异常不会被同级的其他 catch 捕获。
    

**开发注意：** 不要在 finally 中使用 return 或随意抛出新异常，避免覆盖原返回值、吞掉异常。资源管理优先使用 try-with-resources。