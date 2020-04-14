### 前言  
在RAC 5.0这个版本，有了很大的改动，API已经重新命名。在和Swift相关的部分被抽调出来搞成了一个新的框架：ReactiveSwift

### 改动部分
1. `RACSignal` 和 `SignalProducer`, `Signal`
2. `RACCommand` 和 `Action`
3. `RACScheduler` 和 `SchedulerType`
4. `RACDisposable` 和 `Disposable`

### 主要类型
**1. 事件（Events）**
```objc
 public enum Event {
        case value(Value)
        /// 表示Signal(信号)因为发生了错误（Error)而终止
        case failed(Error)
        /// 信号成功完成而终止
        case completed
        /// 由于取消cancel等原因而导致终止，表示该操作既不是成功也不是失败
        case interrupted
    }
```
一个事件，被表示为一个`Event`类型，它表示一些事情发生了。在`ReactiveSwift`中， 事件是通讯的核心。一个事件可能表示一个按钮被按下了、从`API`中接收到了一条信息或是一次长时间操作的完成。在任何情况下，有一定意义的事情产生了事件，并通过`信号`发送它们给了`观察者`。  

**Event**  
是一个枚举值，它可以表示为一个`值事件（value）`或者`三个终止操作`的任意一个：  
a. `值事件（value）`可以从来源处提供一个值。  
b. 失败事件表示在信号正常结束之前发生了错误。该事件被`ErrorType`类型所参数化，这个类型表明事件允许出现失败。但是如果失败是不被允许的，事件将提供`NoError`类型来阻止失败。  
c. 完成事件表明信号成功地结束了，并且`源处（source）`不在发送其他任何值了。  
d. 中止事件意味着操作可能成功也可能没有成功。  

**2.信号(Signal)**








