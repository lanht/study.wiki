### Signal的实现概述
让我们点开Signal.swift, 你应该会看到Signal只有一个孤零零的core属性一个设置core属性的初始化函数以及一个调用core.observe的observe函数. 正如源码注释中所说: Signal只是Core的一个壳. 所以接下来我们主要介绍的其实是Core. 我们来看看Core的主要定义:  
```swift
private final class Core {
        private let disposable: CompositeDisposable
        private let stateLock: Lock //状态锁
        private let sendLock: Lock //事件锁
 
        private var state: State //信号状态 最重要就是它了
        ...略
}
 
private enum State {
        case alive(Bag<Observer>, hasDeinitialized: Bool)
        case terminating(Bag<Observer>, TerminationKind)
        case terminated
}
 
public struct Bag<Element> {//Bag可以认为是数组的一层封装
        fileprivate var elements: ContiguousArray<Element> = []
    ...略
}
```

Core里面最重要的属性就是这个State. State的作用有两个: 一个是指示信号的状态, 另一个就是上文我提到过的保存信号订阅者添加进来的Observer对象.  
我们来看看添加Observer对象部分的代码: 
```swift
fileprivate func observe(_ observer: Observer) -> Disposable? {
    var token: Bag<Observer>.Token?
    
    stateLock.lock()
    
    //1. 信号处于state.alive状态 将新的observer对象添加到state.alive的数组中
    if case let .alive(observers, hasDeinitialized) = state {
        var newObservers = observers
        token = newObservers.insert(observer)
        self.state = .alive(newObservers, hasDeinitialized: hasDeinitialized)
    }
    
    stateLock.unlock()
    
    //2. 如果1顺利执行 token会被赋值(即信号处于alive状态) 返回一个Disposable对象 否则直接向observer对象发送interrupted事件
    if let token = token {
        return AnyDisposable { [weak self] in
            self?.removeObserver(with: token)
        }
    } else {
        observer.sendInterrupted()
        return nil
    }
}
```
上面我说过Observer是Event的处理逻辑封装, 这里我们添加并保存了Observer(也就是保存了Event的处理逻辑), 接下来需要的就是在合适的时机执行这些Observer内部的处理逻辑. 这部分代码对应Core.send(_ event: Event):  
```swift
private func send(_ event: Event) {
    ...lock部分代码 略
    if event.isTerminating {
 
        //1. 收到非Value的Event, 将信号状态从.alive切换到.terminating 并将.alive中的Observer数组移到.terminating中(如果此时信号处于.alive的话)
        if case let .alive(observers, _) = state {
            self.state = .terminating(observers, .init(event))
        }
        //2. 依次执行.terminating的数组中Observer.send函数(如果有的话)
        tryToCommitTermination()
    } else {
        
        //1. 收到Value的Event, 依次执行.alive的数组中Observer.send函数(如果此时信号处于.alive的话)
        if case let .alive(observers, _) = self.state {
            for observer in observers {
                observer.send(event)
            }
        }
        
        //2. 收到Value的Event 依次执行.terminating的数组中Observer.send函数(如果此时信号处于.terminating的话)
        if case .terminating = state {
            tryToCommitTermination()
        }
    }
}
 
private func tryToCommitTermination() {
    ...lock部分代码 略
    if case let .terminating(observers, terminationKind) = state {
 
        //1.切换状态到.terminated 
        //2.依次执行.terminating的数组中Observer.send函数(如果有的话)
        state = .terminated
        if let event = terminationKind.materialize() {
            for observer in observers {
                observer.send(event)
            }
        }
    }
}
```

我去掉了Core.send函数和lock相关的代码, 这样看起来会简单些, 大家对照注释应该比较好理解, 这里我主要说说State的切换. 先把State定义贴过来:
```swift
private enum State {
        case alive(Bag<Observer>, hasDeinitialized: Bool)
        case terminating(Bag<Observer>, TerminationKind)
        case terminated
        ...一些函数 略
}
```

可以看到第三个状态terminated是不带关联数组的, 这意味着当信号切换到terminated状态时, 那么那些被保存的Observer对象也就跟着释放了, 所以, **当不再需要使用信号时, 总是应该向信号发送一个非Value事件确保资源释放.  **

事实上, 在ReactiveSwift5.0中Signal和State会保持一个引用环确保常驻内存, 如果你不发送非Value事件的话, 资源是不会被释放的. 但在最新的ReactiveSwift中, 这个引用环被去掉了, 你不用担心资源释放的问题. 但不再需要信号的时候调用一下sendCompleted()总是一个好习惯.  

现在我们知道了信号状态的切换, Observer的添加, Observer.send的执行, 那么最后就只剩下将这一切连接起来了, 显然, 这个连接函数就是Signal.pipe():   

```swift
//Signal.pipe()
public static func pipe(disposable: Disposable? = nil) -> (output: Signal, input: Observer) {
    var observer: Observer!
    
    let signal = self.init { innerObserver, lifetime in
        observer = innerObserver
        lifetime += disposable
    }
    return (signal, observer)
}
//Signal.init()
public init(_ generator: (Observer, Lifetime) -> Void) {
     core = Core(generator)
}
 
//Core.init()
fileprivate init(_ generator: (Observer, Lifetime) -> Void) {
    
    //1. 设置信号初始状态为alive 同时初始化alive中的数组
    state = .alive(Bag(), hasDeinitialized: false)
 
    ...初始化lock 略
   
    //2. 创建一个Observer对象并将该对象的_send闭包设置为Core.send函数
    generator(Observer(action: self.send, interruptsOnDeinit: true), Lifetime(disposable))
}
```
这里我们看到, pipe()函数会通过一个generator: (Observer, Lifetime)闭包去创建Core对象, 然后通过这个Core对象去创建Signal, pipe()函数通过generator闭包捕获了Core.init()中的innerObserver对象, 而这个InnerObserver对象的_send指向的其实是Core.send函数. 最后pipe()将创建完成Signal和InnerObserver打包返回.  
这也是为什么上文我说: pipe().output(即Signal)的作用是管理信号状态并保存由订阅者提供的Observer对象, 而pipe().input(即InnerObserver)的作用则是在接收到Event后依次执行这些被保存的Observer._send.  

### SignalProducer的实现概述
和Signal类似, SignalProducer也是一个壳, 壳的内部装着的是SignalProducerCore, 这个类有三个子类SignalCore, GeneratorCore和TransformerCore. 其中SignalCore和GeneratorCore用于普通操作的SignalProducer, 而TransformerCore则是在map, take, filterMap...之类的操作才会用上. 这里我主要介绍使用率较高的SignalCore, 下面看看它的定义:  
```swift
//SignalProducerCore
internal class SignalProducerCore {
    
    //Instance作用: 
    //1.持有一个热信号Signal 用于保存订阅者添加的Observer对象
    //2.持有一个() -> Void闭包 用于执行回调(对子类SignalCore来说 这个闭包的作用则是向上面的Signal.core.state.Observes数组发送Event)
    struct Instance {
        let signal: Signal<Value, Error>
        let observerDidSetup: () -> Void
        let interruptHandle: Disposable
    }
 
    //抽象方法 留待子类实现
    func makeInstance() -> Instance {
        fatalError()
    }
    //抽象方法 留待子类实现(对子类SignalCore来说 这个函数就是订阅Signal或者是添加Observer对象到Signal中)
    func start(_ generator: (_ upstreamInterruptHandle: Disposable) -> Signal.Observer) -> Disposable {
        fatalError()
    }
    ...和TransformerCore相关的部分 略
}
 
//SignalCore
private final class SignalCore: SignalProducerCore {
    private let _make: () -> Instance
 
    //这个action会由SignalProducer传入
    init(_ action: @escaping () -> Instance) {
        self._make = action
    }
 
    //当外部执行SignalProducer.start函数订阅Producer时, 实际就是在执行这个函数
    override func start(_ generator: (Disposable) -> Signal.Observer) -> Disposable {
        let instance = makeInstance()// 1. 创建一个热信号signal
        instance.signal.observe(generator(instance.interruptHandle)) 2. 通过参数generator创建一个观察者并订阅上面创建的signal
        instance.observerDidSetup()3. 订阅signal完成 执行回调
        return instance.interruptHandle
    }
 
    override func makeInstance() -> Instance {
        return _make()
    }
}
```
现在我们知道了冷信号是如何通过Signal来保存订阅者传入的Observer对象, 下来看看这些Observer是如何被执行的:  
```swift
//SignalProducer.swift
public init(_ startHandler: @escaping (Signal<Value, Error>.Observer, Lifetime) -> Void) {
        self.init(SignalCore { //通过SignalCore.init(_ action:)创建Core Core.action就是makeInstance() 然后通过Core创建Producer
            ****SignalCore.makeInstance begin****
 
            let disposable = CompositeDisposable()
//1. 创建一个Signal 这个Signal用于保存订阅者添加的Observer对象
            let (signal, innerObserver) = Signal<Value, Error>.pipe(disposable: disposable)
//2.1 创建一个observerDidSetup 当订阅Signal完成后就直接执行我们创建SignalProducer时传入的startHandler
//2.2 innerObserver通过startHandler传递给外部使用 外部使用innerObserver发送事件
            let observerDidSetup = { startHandler(innerObserver, Lifetime(disposable)) }
            let interruptHandle = AnyDisposable(observer.sendInterrupted)
 
//3. 通过Instance持有上面创建的Signal和observerDidSetup
            return SignalProducerCore.Instance(signal: signal,
                                               observerDidSetup: observerDidSetup,
                                               interruptHandle: interruptHandle)
            ****SignalCore.makeInstance end****
        })
    }
}
 
//ViewModel.swift
let producer = Producer<Int> {[unowned self] (innerObserver, _) in
    self.fetchData(completionHandler: { (data, error) in
        innerObserver.send(value: data)//外界通过startHandler使用innerObserver发送事件
        innerObserver.sendCompleted()
    })
}
```
简单描述一下整个流程:  

1. 创建Producer时需要传入一个startHandler:(Signal.Observer, Lifetime) -> Void闭包, 我们通过这个startHandler的Observer参数发送事件, startHandler会在Producer.core._make执行时被回调.  
2. 那么Producer.core._make闭包什么时候会执行呢? 答案是一旦有人调用Producer.start(outerObserver)函数时. _make会创建一个Signal并订阅outerObserver到Signal中, 然后将InnerObserver传入startHandler闭包并执行.  
记住, Producer.start调用几次, Producer.core._make就会执行几次(也就是startHandler会执行几次).  

### <~的实现概述
```swift
//数据源
public protocol BindingSource: SignalProducerConvertible {
    associatedtype Value
    associatedtype Error: Swift.Error
 
    var producer: SignalProducer<Value, Error> { get }
}
extension Signal: BindingSource {}
extension SignalProducer: BindingSource {}
 
 
//绑定目标提供者
public protocol BindingTargetProvider {
    associatedtype Value
    var bindingTarget: BindingTarget<Value> { get }
}
//绑定目标
public struct BindingTarget<Value>: BindingTargetProvider {
    public let lifetime: Lifetime //这里定义何时取消订阅数据源
    public let action: (Value) -> Void //这里定义了如何利用数据源发送的Value(一般来说就是简单的用Value设置某个属性)
    ...其他代码 略
}
 
extension BindingTargetProvider {
    @discardableResult
    public static func <~ <Source: BindingSource>
        (provider: Self, source: Source) -> Disposable?
        where Source.Value == Value, Source.Error == NoError {
        //订阅右边的数据源提供的producer, 在订阅回调中执行绑定目标的action闭包
        return source.producer
            .take(during: provider.bindingTarget.lifetime)
            .startWithValues(provider.bindingTarget.action)
    }
}
```
可以看到<~的实现非常简单, 只有三行代码, 订阅右边的数据源提供的producer, 在订阅回调中执行绑定目标的action闭包.

### 参考链接
ReactiveSwift 官方文档翻译: [https://www.jianshu.com/p/d6d0b6e36f5a](https://www.jianshu.com/p/d6d0b6e36f5a)

