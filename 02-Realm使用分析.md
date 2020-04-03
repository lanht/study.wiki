# Realm

数据模型，关系，操作对象

Realm无法实现的事情
多态类之间的强制转换（例如：子类转换为另一个子类，子类转换为父类，父类转换成子类，等等）；
同时对多个类进行检索；
包含多个类的容器（RLMArray 以及 RLMResults）。

RLM_ARRAY_TYPE 宏创建了一个协议，从而允许您使用 RLMArray<Dog> 这种语法。如果这条宏没有放置在模型接口定义的底部，那么这个模型类就必须前置声明。

注意，目前暂时不支持对包含原始类型的 RLMArray 进行查询。

对象的所有更改（添加、修改和删除）都必须在写入事务内完成。

RLMArray 只能够包含 RLMObject 类型，诸如 NSString 之类的基础类型是无法包含在内的。

对象存储
> 1. 创建
> 2. 更新
> 3. 删除

与传统数据库相比，Realm 查询引擎的一个独特特性就是：它能够用很小的事务开销来实现链式查询，而不是每条查询都要接二连三地分别去单独访问数据库服务器。

您可以订阅 Realm 通知，以了解 Realm 数据何时发生了更新，比如说可以决定应用 UI 何时进行刷新，而无需重新检索 RLMResults。

数据迁移
> + 本地迁移
> > 1.值的更新

> > 2.属性重命名
***

***

***


> > 3.线性迁移
> + 迁移同步 

### 支持的数据类型
Realm 支持下述属性类型：**`BOOL`**、**`bool`**、**`int`**、**`NSInteger`**、**`long`**、**`long long`**、**`float`**、**`double`**、**`NSString`**、**`NSDate`**、**`NSData`** 以及 被特殊类型标记的 **`NSNumber`** 。

CGFloat 属性被取消了，因为它不具备平台独立性。

您可以使用 `RLMArray<Object *><Object>` 和 RLMObject 的相关子类来构建关系模型，诸如一对多、一对一等。

RLMArray 支持 Objective-C 泛型。下面是不同类型的属性定义含义，以及相关用途：
* `RLMArray` 属性类型。
* `<Object *>` 泛型特化。这可以在编译时防止错误对象类型数组的使用。
* `<Object>` RLMArray 所遵守的协议。可以让 Realm 知晓如何在运行时确定该模型的架构。

属性备忘单
这个表格提供了声明模型属性的简易参考：

| 类型 |	非可空值形式   |	可空值形式 |
| -- | -- | -- |
| Bool |	@property BOOL value; |	@property NSNumber<RLMBool> *value; |
| Int |	@property int value;|	@property NSNumber<RLMInt> *value;|
|Float|	@property float value;|	@property NSNumber<RLMFloat> *value;|
|Double|	@property double value;|	@property NSNumber<RLMDouble> *value;|
|String|	@property NSString *value; 1|	@property NSString *value;|
|Data|	@property NSData *value; 1|	@property NSData *value;|
|Date|	@property NSDate *value; 1|	@property NSDate *value;|
|Object|	不存在：必须是可空值|	@property Object *value;|
|List|	@property RLMArray<Class *><Class> *value;|	不存在：必须是非可空值|
|LinkingObjects|	@property (readonly) RLMLinkingObjects<Object *> *value; 2|	不存在：必须是非可空值|

### 数据模型
* `Realm` 移动端数据库容器的一个实例
* `RLMRealmConfiguration` 在打开 Realm 数据库之前，可以对其进行配置。通过创建一个 RLMRealmConfiguration 的对象实例，然后配置相应的属性
* `RLMObject `
* `RLMResults`