### UIView生命周期
**控制器中的View生命周期:**
![](images/view/view0.png)
**控制器中的View加载过程:**
![](images/view/view1.png)
view采用懒加载的方式，只有用到view时才会被创建，即才会被调用loadView->viewDidLoad这一系列函数，控制器的View是延迟加载的: 创建控制器并不一定会创建控制器的view,等用到时再加载。

### drawRect调用机制
1、调用时机：loadView ->ViewDidload ->drawRect：  
2、如果在UIView初始化时没有设置rect大小，将直接导致drawRect:不被自动调用。  
3、通过设置contentMode属性值为UIViewContentModeRedraw。那么将在每次设置或更改frame的时候自动调用drawRect:。  
4、直接调用setNeedsDisplay，或者setNeedsDisplayInRect:触发drawRect:，但是有个前提条件是：view当前的rect不能为nil  
5、该方法在调用sizeThatFits后被调用，所以可以先调用sizeToFit计算出size。然后系统自动调用drawRect:方法。  
这里简单说一下sizeToFit和sizeThatFit:
**sizeToFit**:会计算出最优的 size 而且会改变自己的size
**sizeThatFits**:会计算出最优的 size 但是不会改变 自己的 size

### layoutSubviews调用时机
1、init初始化不会触发layoutSubviews。  
2、addSubview会触发layoutSubviews。（当然这里frame为0，是不会调用的，同上面的drawrect:一样）  
3、设置view的Frame会触发layoutSubviews，(当然前提是frame的值设置前后发生了变化。)   
4、滚动一个UIScrollView会触发layoutSubviews。  
5、旋转屏幕会触发父UIView上的layoutSubviews事件。（这个我们开发中会经常遇到，比如屏幕旋转时，为了界面美观我们需要修改子view的frame，那就会在layoutSubview中做相应的操作）  
6、改变一个UIView大小的时候也会触发父UIView上的layoutSubviews事件。  
7、直接调用setLayoutSubviews。（Apple是不建议这么做的）  

### 参考链接
UIView之drawRect: & layoutSubviews的作用和机制：[https://www.jianshu.com/p/17eb5e095dd7](https://www.jianshu.com/p/17eb5e095dd7)  
ios中的view生命周期: [https://www.jianshu.com/p/42eb5a930d66](https://www.jianshu.com/p/42eb5a930d66)