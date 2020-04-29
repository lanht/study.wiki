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
 -- **NSFetchRequest**：查询请求

+ CoreData的总体框架如下图  
![](images/db/db1.jpg)  
在上层通过MOC操作对应的托管对象，然后MOC会将操作传递给PSC，PSC通过托管对象模型中的映射关系，再将托管对象的操作转化为对底层数据的操作，进行数据存取操作。

### 二、工作流程