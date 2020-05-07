### 一、基本介绍
+ 什么是CoreData  
CoreData是Apple官方为iOS提供的一个数据持久化方案，其本质是一个通过封装底层数据操作，让程序员以面向对象的方式存储和管理数据的ORM框架（Object-Relational Mapping：对象-关系映射，简称ORM）。虽然底层支持SQLite、二进制数据、xml等多种文件存储，但是主要还是用来操作SQLite数据库。    
程序员不需要学习或者使用SQL语句，只需要使用CoreData框架提供的对象和接口以及图形化工具，即可完成SQLite数据库的创建、表关系、增删改查等一系列操作，在一定程度上降低了程序员的学习成本并增加了代码的统一性和可阅读性。

+ CoreData主要包含以下几个类  
 -- **NSManagedObjectModel**：托管对象模型，映射实体类和数据库数据的关系，本质是一个XML文件，后面简称MOM  
 -- **NSManagedObject**：托管对象，对应数据库数据的实体，后面简称MO  
 -- **NSManagedObjectContext**：托管对象上下文，管理托管对象，后面简称MOC  
 -- **NSPersistentStoreCoordinator**：持久化存储调度器，用来处理磁盘持久化数据和实体类对象的相互转化，后面简称PSC  
 -- **NSPersistentStore**：持久化存储器，负责磁盘持久化数据存取，后面简称PS  
 -- **NSEntityDescription**：用来描述实体
 -- **NSFetchRequest**：操作请求

+ CoreData的总体框架如下图  
![](images/db/db1.jpg)  
在上层通过MOC操作对应的托管对象，然后MOC会将操作传递给PSC，PSC通过托管对象模型中的映射关系，再将托管对象的操作转化为对底层数据的操作，进行数据存取操作。

### 二、简单创建流程
1. 模型文件操作     
   1.1 创建模型文件，后缀为`.xcdatamodeld`。创建模型文件之后，可以在内部进行添加实体等操作（用于表示数据库文件的数据结构）。  
   1.2 添加实体（表示数据库文件的表结构），添加实体后需要通过实体来创建托管对象类文件。  
   1.3 天剑属性并设置类型，可以在属性的右侧面板中设置默认值等选项。（每种数据类型设置的选项是不同的）。  
   1.4 创建请求模板，设置配置模板等。 
   1.5 根据指定实体，创建托管对象类文件（基于`NSManagedObject`）.  

2. 实例化上下文对象  
   2.1 创建托管上下文（`NSManagedObjectContext`）。  
   2.2 创建托管对象模型（`NSManagedObjectModel`）。  
   2.3 根据托管对象模型，创建持久化存储协调器（`NSPersistentStoreCoordinator`）。  
   2.4 关联并创建本地数据库文件，并返回持久化存储持对象（`NSPersistentStore`）。
   2.5 将持久化存储协调器赋值给托管对象上下文，完成基本创建。

3. 示例  
下面是根据Company模型文件，创建了一个主队列并发类型的MOC  
```objc
// 创建上下文对象，并发队列设置为主队列
NSManagedObjectContext *context = [[NSManagedObjectContext alloc] initWithConcurrencyType:NSMainQueueConcurrencyType];

// 创建托管对象模型，并使用Company.momd路径当做初始化参数
NSURL *modelPath = [[NSBundle mainBundle] URLForResource:@"Company" withExtension:@"momd"];
NSManagedObjectModel *model = [[NSManagedObjectModel alloc] initWithContentsOfURL:modelPath];

// 创建持久化存储调度器
NSPersistentStoreCoordinator *coordinator = [[NSPersistentStoreCoordinator alloc] initWithManagedObjectModel:model];

// 创建并关联SQLite数据库文件，如果已经存在则不会重复创建
NSString *dataPath = NSSearchPathForDirectoriesInDomains(NSDocumentDirectory, NSUserDomainMask, YES).lastObject;
dataPath = [dataPath stringByAppendingFormat:@"/%@.sqlite", @"Company"];
[coordinator addPersistentStoreWithType:NSSQLiteStoreType configuration:nil URL:[NSURL fileURLWithPath:dataPath] options:nil error:nil];

// 上下文对象设置属性为持久化存储器
context.persistentStoreCoordinator = coordinator;
```

### 三、基本操作
1. 插入操作
```objc
// 创建托管对象，并指明创建的托管对象所属实体名
Employee *emp = [NSEntityDescription insertNewObjectForEntityForName:@"Employee" inManagedObjectContext:context];
emp.name = @"lxz";
emp.height = @1.7;
emp.brithday = [NSDate date];

// 通过上下文保存对象，并在保存前判断是否有更改
NSError *error = nil;
if (context.hasChanges) {
    [context save:&error];
}

// 错误处理
if (error) {
    NSLog(@"CoreData Insert Data Error : %@", error);
}   
```

2. 删除操作
```objc
// 建立获取数据的请求对象，指明对Employee实体进行删除操作
NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Employee"];

// 创建谓词对象，过滤出符合要求的对象，也就是要删除的对象
NSPredicate *predicate = [NSPredicate predicateWithFormat:@"name = %@", @"lxz"];
request.predicate = predicate;

// 执行获取操作，找到要删除的对象
NSError *error = nil;
NSArray<Employee *> *employees = [context executeFetchRequest:request error:&error];

// 遍历符合删除要求的对象数组，执行删除操作
[employees enumerateObjectsUsingBlock:^(Employee * _Nonnull obj, NSUInteger idx, BOOL * _Nonnull stop) {
    [context deleteObject:obj];
}];

// 保存上下文
if (context.hasChanges) {
    [context save:nil];
}

// 错误处理
if (error) {
    NSLog(@"CoreData Delete Data Error : %@", error);
}
```

3. 修改操作
```objc
// 建立获取数据的请求对象，并指明操作的实体为Employee
NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Employee"];

// 创建谓词对象，设置过滤条件
NSPredicate *predicate = [NSPredicate predicateWithFormat:@"name = %@", @"lxz"];
request.predicate = predicate;

// 执行获取请求，获取到符合要求的托管对象
NSError *error = nil;
NSArray<Employee *> *employees = [context executeFetchRequest:request error:&error];
[employees enumerateObjectsUsingBlock:^(Employee * _Nonnull obj, NSUInteger idx, BOOL * _Nonnull stop) {
    obj.height = @3.f;
}];

// 将上面的修改进行存储
if (context.hasChanges) {
    [context save:nil];
}

// 错误处理
if (error) {
    NSLog(@"CoreData Update Data Error : %@", error);
}
```

4. 查找操作
```objc
// 建立获取数据的请求对象，指明操作的实体为Employee
NSFetchRequest *request = [NSFetchRequest fetchRequestWithEntityName:@"Employee"];

// 执行获取操作，获取所有Employee托管对象
NSError *error = nil;
NSArray<Employee *> *employees = [context executeFetchRequest:request error:&error];
[employees enumerateObjectsUsingBlock:^(Employee * _Nonnull obj, NSUInteger idx, BOOL * _Nonnull stop) {
    NSLog(@"Employee Name : %@, Height : %@, Brithday : %@", obj.name, obj.height, obj.brithday);
}];

// 错误处理
if (error) {
    NSLog(@"CoreData Ergodic Data Error : %@", error);
}
```
查找操作最简单粗暴，因为是演示代码，所以直接将所有Employee表中的托管对象加载出来。在实际开发中肯定不会这样做，只需要加载需要的数据。后面还会讲到一些更高级的操作，会涉及到获取方面的东西。

### 四、版本迁移
几种版本迁移方案，在迁移之前都需要对原有的模型文件创建新的版本

**选中需要做迁移的模型文件 -> 点击菜单栏Editor -> Add Model Versioon -> 选择基于哪个版本的的模型文件（一般都是选择目前最新的版本），新建模型文件完成。**

对于新版本的模型文件的命名，一般会拿当前工程版本号当后缀，这样在模型文件比较多时，可以很容易将模型文件版本和工程版本对应起来。

1. 轻量级迁移 （修改了model文件，不过不做迁移，在使用数据操作就会闪退，除非删掉沙盒里的sqlite）

2. Mapping Model迁移方案

3. 渐进式迁移

4. 更复杂的迁移需求


### 五、多线程

### 参看链接
Core Data 概述:(相关CoreData系列文章)[https://objccn.io/issue-4-1/](https://objccn.io/issue-4-1/)  
认识CoreData - 初识CoreData(写了CoreData系列文章，都可以看看)：[https://www.jianshu.com/p/c0e12a897971](https://www.jianshu.com/p/c0e12a897971)