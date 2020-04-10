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

## 支持的数据类型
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

## 数据模型
* `Realm` 移动端数据库容器的一个实例
* `RLMRealmConfiguration` 在打开 Realm 数据库之前，可以对其进行配置。通过创建一个 RLMRealmConfiguration 的对象实例，然后配置相应的属性
* `RLMObject `
* `RLMResults`
* `RLMArray `

---
## 数据库操作-增删改查
### (一) 增
#### 创建对象

当定义完数据模型之后，就可以实例化 RLMObject 子类了， 然后还可以向 Realm 数据库中添加新的实例
```
// Dog 数据模型
@interface Dog : RLMObject
@property NSString *name;
@property NSInteger age;
@end

// Implementation
@implementation Dog
@end
```
创建新对象的方法有很多种：
```
// (1) 创建 Dog 对象，然后设置其属性
Dog *myDog = [[Dog alloc] init];
myDog.name = @"Rex";
myDog.age = 10;

// (2) 从字典中创建 Dog 对象
Dog *myOtherDog = [[Dog alloc] initWithValue:@{@"name" : @"Pluto", @"age" : @3}];

// (3) 从数组中创建 Dog 对象
Dog *myThirdDog = [[Dog alloc] initWithValue:@[@"Pluto", @3]];
```
对象创建之后，您就可以将其添加到 Realm 数据库了：
```
// 获取默认的 Realm 数据库
RLMRealm *realm = [RLMRealm defaultRealm];
// （每个线程）只需执行一次

// 在事务中向 Realm 数据库中添加数据
[realm beginWriteTransaction];
[realm addObject:myDog];
[realm commitWriteTransaction];
```

### (二)改
将对象添加到 Realm 数据库之后，您仍然可以继续使用它，并且对其进行的所有更改都会被存储（必须要在写入事务当中进行）。当写入事务提交之后，其他使用同一个 Realm 数据库的线程所做的更改都可以继续进行。

#### 1.直接更新
您可以在写入事务中，通过设置对象的属性从而完成更新。
```
// 在事务中更新对象
[realm beginWriteTransaction];
author.name = @"Thomas Pynchon";
[realm commitWriteTransaction];
```

#### 2.键值编码
RLMObject、RLMResult 和 RLMArray 均允许使用 键值编码(KVC)。 当您需要在运行时决定何种属性需要进行更新的时候， 这个方法就非常有用了。

**批量更新对象时，为集合实现 KVC 是一个很好的做法， 这样就不用承受遍历集合时为每个项目创建访问器 所带来的性能损耗。**
```
RLMResults<Person *> *persons = [Person allObjects];
[[RLMRealm defaultRealm] transactionWithBlock:^{
    [[persons firstObject] setValue:@YES forKeyPath:@"isFirst"];
    // 将每个 person 对象的 planet 属性设置为 "Earth"
    [persons setValue:@"Earth" forKeyPath:@"planet"];
}];
```

#### 3.通过主键更新
如果数据模型类中包含了主键，那么 可以使用 -[RLMRealm addOrUpdateObject:]，从而让 Realm 基于主键来自动更新或者添加对象。
```
// 创建一个 book 对象，其主键与之前存储的 book 对象相同
Book *cheeseBook = [[Book alloc] init];
cheeseBook.title = @"Cheese recipes";
cheeseBook.price = @9000;
cheeseBook.id = @1;

// 更新这个 id = 1 的 book
[realm beginWriteTransaction];
[realm addOrUpdateObject:cheeseBook];
[realm commitWriteTransaction];
```
如果这个主键值为 “1” 的 Book 对象已经存在于数据库当中 ，那么该对象只会进行更新。如果不存在的话， 那么一个全新的 Book 对象就会被创建出来，并被添加到数据库当中。

您可以通过传递一个子集，其中只包含打算更新的值， 从而对带有主键的对象进行部分更新：
```
// 假设主键为 `1` 的 "Book" 对象已经存在
[realm beginWriteTransaction];
[Book createOrUpdateInRealm:realm withValue:@{@"id": @1, @"price": @9000.0f}];
// book 对象的 `title` 属性仍旧保持不变
[realm commitWriteTransaction];
```
**如果没有定义主键，那么最好不要对这类对象调用本节中所示的方法（也就是这些以 OrUpdate 结尾的方法）。**

### (三)删
在写入事务中，将要删除的对象传递给 -[RLMRealm deleteObject:] 方法。
```
// cheeseBook 存储在 Realm 数据库中

// 在事务中删除对象
[realm beginWriteTransaction];
[realm deleteObject:cheeseBook];
[realm commitWriteTransaction];
```

您同样也可以删除存储在 Realm 数据库当中的所有数据。请注意，Realm 文件会保留在磁盘上所占用的空间，从而为以后的对象预留足够的空间，从而实现快速存储。
```
// 从 Realm 数据库中删除所有对象
[realm beginWriteTransaction];
[realm deleteAllObjects];
[realm commitWriteTransaction];
```

### (四)查
查询将会返回一个 RLMResults 实例，其中包含了一组 RLMObject 对象。RLMResults 的接口与 NSArray 基本相同，并且可以使用索引下标来访问包含在 RLMResults 当中的对象。与 NSArray 所不同的是，RLMResults 中元素的类型是固定的，并且只能持有一个 RLMObject 子类类型。

从 Realm 数据库中检索对象的最基本方法是 +[RLMObject allObjects]，这个方法将会返回 RLMObject 子类类型在默认 Realm 数据库当中的查询到的所有数据，并以 RLMResults 实例的形式返回。
```
RLMResults<Dog *> *dogs = [Dog allObjects]; // 从默认的 Realm 数据库中遍历所有 Dog 对象
```

#### 1.条件查询
如果您对 NSPredicate 有所了解的话，那么您就已经掌握了在 Realm 中进行查询的方法了。RLMObjects、RLMRealm、RLMArray 和 RLMResults 均提供了相关的方法，从而只需传递 NSPredicate 实例、断言字符串、或者断言格式化字符串来查询特定的 RLMObject 实例，这与对 NSArray 进行查询所类似。

例如，下面这个例子通过调用 [RLMObject objectsWhere:] 方法，从默认 Realm 数据库中遍历出所有棕黄色、名字以 “B” 开头的狗狗：
```
// 使用断言字符串来查询
RLMResults<Dog *> *tanDogs = [Dog objectsWhere:@"color = 'tan' AND name BEGINSWITH 'B'"];

// 使用 NSPredicate 来查询
NSPredicate *pred = [NSPredicate predicateWithFormat:@"color = %@ AND name BEGINSWITH %@",
                                                     @"tan", @"B"];
tanDogs = [Dog objectsWithPredicate:pred];
```

Realm 支持大多数常见的断言：

+ 比较操作数可以是属性名，也可以是常量。但至少要有一个操作数是属性名；
+ 比较操作符 ==、<=、<、>=、>、!= 和 BETWEEN 支持 int、long、long long、float、double 以及 NSDate 这几种属性类型，例如 age == 45；
+ 比较是否相同：== 和 !=，例如，[Employee objectsWhere:@"company == %@", company]；
+ 比较操作符 == 和 != 支持布尔属性；
+ 对于 NSString 和 NSData 属性而言，支持使用 ==、!=、BEGINSWITH、CONTAINS 和 ENDSWITH 操作符，例如 name CONTAINS 'Ja'；
+ 对于 NSString 属性而言，LIKE 操作符可以用来比较左端属性和右端表达式：? 和 * 可用作通配符，其中 ? 可以匹配任意一个字符，* 匹配 0 个及其以上的字符。例如：value LIKE '?bc*' 可以匹配到诸如 “abcde” 和 “cbc” 之类的字符串；
+ 字符串的比较忽略大小写，例如 name CONTAINS[c] 'Ja'。请注意，只有 “A-Z” 和 “a-z” 之间的字符大小写会被忽略。[c] 修饰符可以与 [d] 修饰符结合使用；
+ 字符串的比较忽略变音符号，例如 name BEGINSWITH[d] 'e' 能够匹配到 étoile。这个修饰符可以与 [c] 修饰符结合使用。（这个修饰符只能够用于 Realm 所支持的字符串子集：参见当前的限制一节来了解详细信息。）
+ Realm 支持以下组合操作符：“AND”、“OR” 和 “NOT”，例如 name BEGINSWITH 'J' AND age >= 32；
+ 包含操作符：IN，例如 name IN {'Lisa', 'Spike', 'Hachi'}；
+ 空值比较：==、!=，例如 [Company objectsWhere:@"ceo == nil"]。请注意，Realm 将 nil 视为一种特殊值，而不是某种缺失值；这与 SQL 不同，nil 等同于自身；
+ ANY 比较，例如 ANY student.age < 21；
+ RLMArray 和 RLMResults 属性支持聚集表达式：@count、@min、@max、@sum 和 @avg，例如 [Company objectsWhere:@"employees.@count > 5"] 可用以检索所有拥有 5 名以上雇员的公司。
+ 支持子查询，不过存在以下限制：
  - @count 是唯一一个能在 SUBQUERY 表达式当中使用的操作符；
  - SUBQUERY(…).@count 表达式只能与常量相比较；
  - 目前仍不支持关联子查询。

#### 2.排序
RLMResults 允许您指定一个排序标准，然后基于**`关键路径`**、**`属性`**或者多个**`排序描述符`**来进行排序。例如，下列代码让上述示例中返回的 Dog 对象按名字进行升序排序：
```
// 对颜色为棕黄色、名字以 "B" 开头的狗狗进行排序
RLMResults<Dog *> *sortedDogs = [[Dog objectsWhere:@"color = 'tan' AND name BEGINSWITH 'B'"]
                                    sortedResultsUsingKeyPath:@"name" ascending:YES];
```
关键路径同样也可以是某个多对一关系属性。
```
RLMResults<Person *> *dogOwners = [Person allObjects];
RLMResults<Person *> *ownersByDogAge = [dogOwners sortedResultsUsingKeyPath:@"dog.age" ascending:YES];
```

请注意，`sortedResultsUsingKeyPath:` 和 `sortedResultsUsingProperty:` 不支持 将多个属性用作排序基准，此外也无法链式排序（只有最后一个 sortedResults... 调用会被使用）。 如果要对多个属性进行排序，请使用 `sortedResultsUsingDescriptors:`，然后向其中输入多个 RLMSortDescriptor` 对象。

#### 3.链式查询
与传统数据库相比，Realm 查询引擎的一个独特特性就是：它能够用很小的事务开销来实现链式查询，而不是每条查询都要接二连三地分别去单独访问数据库服务器。

如果您需要获取一个棕黄色狗狗的结果集，然后在此基础上再获取名字以 ‘B’ 开头的棕黄色狗狗，那么您可以像这样将这两个查询连接起来：
```
RLMResults<Dog *> *tanDogs = [Dog objectsWhere:@"color = 'tan'"];
RLMResults<Dog *> *tanDogsWithBNames = [tanDogs objectsWhere:@"name BEGINSWITH 'B'"];
```

#### 4.结果的自更新
RLMObject 实例是底层数据的动态体现，其会自动进行更新，这意味着您无需去重新检索结果。它们会直接映射出 Realm 数据库在当前线程中的状态，包括当前线程上的写入事务。唯一的例外是，在使用 for...in 枚举时，它会将刚开始遍历时满足匹配条件的所有对象给遍历完，即使在遍历过程中有对象被过滤器修改或者删除。
```
RLMResults<Dog *> *puppies = [Dog objectsInRealm:realm where:@"age < 2"];
puppies.count; // => 0

[realm transactionWithBlock:^{
    [Dog createInRealm:realm withValue:@{@"name": @"Fido", @"age": @1}];
}];

puppies.count; // => 1
```

#### 5.限制查询结果
大多数其他数据库技术都提供了从检索中对结果进行“分页”的能力（例如 SQLite 中的 “LIMIT” 关键字）。这通常是很有必要的，可以避免一次性从硬盘中读取太多的数据，或者将太多查询结果加载到内存当中。

**`由于 Realm 中的检索是惰性的，因此这行这种分页行为是没有必要的`**。因为 Realm 只会在检索到的结果被明确访问时，才会从其中加载对象。

如果由于 UI 相关或者其他代码实现相关的原因导致您需要从检索中获取一个特定的对象子集，这和获取 RLMResults 对象一样简单，只需要读出您所需要的对象即可。
```
// 循环读取出前 5 个 Dog 对象
// 从而限制从磁盘中读取的对象数量
RLMResults<Dog *> *dogs = [Dog allObjects];
for (NSInteger i = 0; i < 5; i++) {
    Dog *dog = dogs[i];
    // ...
}
```