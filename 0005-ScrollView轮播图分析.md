## 如何无限循环？
我们知道在UIScrollView中如果放置其他控件后，只要设置contentSize之后这些图片就可以滚动。如果要让图片无限循环那么只有两种办法，一种是无限循环叠加图片，另一种就是如果最后一张图片浏览完立即显示第一张图片。很明显第一种方法是不现实的，我们考虑使用第二种方式。其实使用第二种方式实现原理比较简单，只要在图片前后各放一张图片即可（此时共有n+2个图片在UIScrollView中）。例如我们有5张图片，只要使用7个UIImageView依次存放：图片5，图片1，图片2，图片3，图片4，图片5，图片1。当从图片1滚动到图片5时由于最后一张是图片1就给用户一种无限循环的感觉，当这张图完全显示后我们迅速将UIScrollView的contentOffset设置到第二个UIImageView，也就是图片1，接着用户可以继续向后滚动。当然向前滚动原理完全一样，当滚动到第一张图片（图片5）就迅速设置UIScrollView的contentOffset显示第6张图（图片5）。为了方便说明请看下面的示意图(注意示意图由于宽度有限只描述了3张图片显示的情景)：  

### 1，无限叠加模式
不实际，不推荐
  
### 2，前后加两图模式  
在图片前后各放一张图片即可

### 3，三图模式
优化方法2  
我们完全没必要创建n+2个UIImageView，其实3个已经足够（事实上也可以用两个实现，大家不妨自己思考一下），只要一直保持显示中间的UIImageView，滚动时动态更改三个UIImageView的图片即可。例如三个UIImageView默认放图片5、图片1、图片2，当前显示中间的UIImageView，也就是图片1,。如果向后滚动那么就会显示图片2，当图片2显示完整后迅速重新设置三个UIImageView的内容为图片1、图片2、图片3，然后通过contentOffset设置显示中间的UIImageView，也就是图片2。继续向后看到图片3，当图片3滚动完成迅速重新设置3个UIImageView的内容为图片2、图片3、图片4，然后设置contentOffset显示中间的UIImageView，也就是图片3。当然，向前滚动原理完全一样，如此就给用户一种循环错觉，而且不占用过多内存。
```objc
@interface ViewController ()<UIScrollViewDelegate>

@property (nonatomic, assign) NSInteger index;
@property (nonatomic, strong) NSArray *colors;
@property (nonatomic, strong) UIView *left;
@property (nonatomic, strong) UIView *center;
@property (nonatomic, strong) UIView *right;
@property (nonatomic, strong) UIScrollView *scroll;

@end

#define sw  [UIScreen mainScreen].bounds.size.width
static const CGFloat sh = 250;
@implementation ViewController

- (void)injected {

}

- (void)viewDidLoad {
    [super viewDidLoad];
    
    UIScrollView *scroll = [[UIScrollView alloc]initWithFrame:CGRectMake(0, 100, sw, sh)];
    scroll.contentSize = CGSizeMake(3 * sw, 0);
    scroll.pagingEnabled = YES;
    scroll.showsVerticalScrollIndicator = NO;
    scroll.showsHorizontalScrollIndicator = NO;
    scroll.delegate = self;
    [self.view addSubview:scroll];
    _scroll = scroll;
    
    NSArray *cs = @[[UIColor redColor],[UIColor blueColor],[UIColor yellowColor],[UIColor blackColor],[UIColor orangeColor]];
    _colors = cs;

    [self addViews];
    [self setDefaultView];
    
    scroll.contentOffset = CGPointMake(sw, 0);
}

- (void)addViews {
    _left = [[UIView alloc]initWithFrame:CGRectMake(0, 0, sw, sh)];
    _center = [[UIView alloc]initWithFrame:CGRectMake(sw, 0, sw, sh)];
    _right = [[UIView alloc]initWithFrame:CGRectMake(2 * sw, 0, sw, sh)];
    
    [_scroll addSubview:_left];
    [_scroll addSubview:_center];
    [_scroll addSubview:_right];
}

- (void)setDefaultView {
    _left.backgroundColor = _colors[_colors.count - 1];
    _center.backgroundColor = _colors[0];
    _right.backgroundColor = _colors[1];
}

- (NSInteger)pageIndex:(NSInteger)index {
    return (index + _colors.count) % _colors.count;
}

- (void)scrollViewDidScroll:(UIScrollView *)scrollView {

}

- (void)scrollViewDidEndDecelerating:(UIScrollView *)scrollView {
    CGPoint offset = scrollView.contentOffset;
    if (offset.x > sw) {
        _index = (_index + 1) % _colors.count;
        
    } else if (offset.x < sw) {
        _index = (_index + _colors.count - 1) % _colors.count;

    }
    
    _center.backgroundColor = _colors[_index];
    
    NSInteger leftIndex, rightIndex;
    leftIndex = (_index + _colors.count - 1) % _colors.count;
    rightIndex = (_index + 1) % _colors.count;
    
    _left.backgroundColor = _colors[leftIndex];
    _right.backgroundColor = _colors[rightIndex];
    
    scrollView.contentOffset = CGPointMake(sw, 0);
}

@end
```
**注意：其实这里替换图片的逻辑写在`scrollViewDidEndDecelerating`里，存在连续拖拽时，到最后一张，会卡顿一下的问题！**

## SDCycleScrollView
SDCycleScrollView采用大量叠加数据 + UICollectionView的复用技巧，来降低性能消耗，滚动到最后一张，在回滚到数据源的一半位置
```objc
- (void)setImagePathsGroup:(NSArray *)imagePathsGroup
{
    [self invalidateTimer];
    
    _imagePathsGroup = imagePathsGroup;
    
    _totalItemsCount = self.infiniteLoop ? self.imagePathsGroup.count * 100 : self.imagePathsGroup.count;
    
    if (imagePathsGroup.count > 1) { // 由于 !=1 包含count == 0等情况
        self.mainView.scrollEnabled = YES;
        [self setAutoScroll:self.autoScroll];
    } else {
        self.mainView.scrollEnabled = NO;
        [self invalidateTimer];
    }
    
    [self setupPageControl];
    [self.mainView reloadData];
}
```

```objc
- (void)scrollToIndex:(int)targetIndex
{
    if (targetIndex >= _totalItemsCount) {
        if (self.infiniteLoop) {
            targetIndex = _totalItemsCount * 0.5;
            [_mainView scrollToItemAtIndexPath:[NSIndexPath indexPathForItem:targetIndex inSection:0] atScrollPosition:UICollectionViewScrollPositionNone animated:NO];
        }
        return;
    }
    [_mainView scrollToItemAtIndexPath:[NSIndexPath indexPathForItem:targetIndex inSection:0] atScrollPosition:UICollectionViewScrollPositionNone animated:YES];
}
```

## 参考链接  
无限循环的图片浏览器：[https://www.cnblogs.com/kenshincui/p/3913885.html](https://www.cnblogs.com/kenshincui/p/3913885.html)