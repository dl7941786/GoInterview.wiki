# java-基础知识

### 一.基础数据类型
Java语言提供了八种基本类型。六种数字类型（四个整数型，两个浮点型），一种字符类型，还有一种布尔型<br>
  byte short int long float double char boolean
#### 1. byte: 8
    byte 数据类型是8位、有符号的，以二进制补码表示的整数；
    最小值是 -128（-2^7）；
    最大值是 127（2^7-1）；
    默认值是 0；
    
#### 2. short 16
    ｛-2^15, 2^15-1｝ 
#### 3. int 32
    ｛-2^31, 2^31-1｝
#### 4. long    64
    ｛-2^63, 2^63-1｝
#### 5. float   32
#### 6. double  64
#### 7. char    16
#### 8. boolean 8

四、基本类型的存储

- 基本类型存储于内存的常量池中，而在1.8以后常量池也由堆中转化到了直接内存的方法区中。

五、基本类型的默认与创建

- 整数都默认为int类型，浮点数都默认为double类型

- 由于基本类型的创建：先去常量池中找是否存在该值，如果存在直接调取引用，如果不存在则先在常量池中创建该值，在调引用。所以，不可以创建一个空值给基本数据类型


### 二.引用数据类型
数组、类、接口

### 三.创建一个对象都在内存中做了什么事情？

1：先将硬盘上指定位置的Person.class文件加载进内存。

2：执行main方法时，在栈内存中开辟了main方法的空间(压栈-进栈)，然后在main方法的栈区分配了一个变量p。

3：在堆内存中开辟一个实体空间，分配了一个内存首地址值。new

4：在该实体空间中进行属性的空间分配，并进行了默认初始化。

5：对空间中的属性进行显示初始化。

6：进行实体的构造代码块初始化。

7：调用该实体对应的构造函数，进行构造函数初始化。（）

8：将首地址赋值给p ，p变量就引用了该实体。(指向了该对象)

### 四.关键字

#### 4.1 Static 关键字
static：★★★ 关键字，是一个修饰符，用于修饰成员(成员变量和成员函数)。
- static作用于代码块:称作静态代码块（可以初始化static field，不能初始化非static field);
- static作用于methods:
- static方法只能访问static 方法，不能访问非static 方法
- static 方法只能访问static field, 不能访问非static field
- 非static 方法可以访问static fields 和 static methods
- static method的两种访问方式oject.method和class.method, 非static method只有object.method一种访问方式
- static method中不支持this和super
- static不可以作为局部变量（局部变量包括：函数级局部变量和块级局部变量）
### 5.final 关键字
- final类不能被继承（不能有abstract final class）（final类内的method自动为final，但不包括属性）
- final方法可以被继承但不能被override 不能有abstract final method
- final属性不能被重新赋值（可以被继承，但不可以修改）定义时可以初始化，也可以不初始化，而在语句块中初始化或者构造函数中初始化（最晚要在构造函数中初始化，只能初始化一次）
- final属性只能人为赋值一次继承与父类的final属性不能被修改
- final可以修饰局部变量表示局部常量（方法级局部变量（形参及局部变量，方法体级局部变量）或块级局部变量）

#### 4.2、abstract修饰符：
- abstract类不能实例化对象
- abstract类可以不包含abstract方法，但是只要有一个abstract方法那么该类必须为abstract类
- abstract方法没有方法体，需要被override
- abstract类的子类要么实现其父类全部的abstract method，要么也是一个abstract类
- abstract不能修饰属性
- abstract不能修饰局部变量（方法级局部变量（形参级局部变量，方法体级局部变量）或块级局部变量）


### 4.3. final、static、abstract之间的关系：
- final、abstract不能共存（无论在类、方法、属性、局部变量上都不能共存）
- static、abstract不能共存（无论在类、方法、属性、局部变量上都不能共存）
- 可以出现final static field（该类成员属性不能被修改）
- 可以出现final static method（该类成员方法不能被override）


### 4.4、abstract 和interface的区别 ：

抽象类(abstract)

- 含有abstract修饰符的class即为抽象类，abstract 类不能创建的实例对象。

- 含有abstract方法的类必须定义为abstract class，abstract class类中的方法不必是抽象的。

- abstract class类中定义抽象方法必须在具体(Concrete)子类中实现，所以，不能有抽象构造方法或抽象静态方法。

- 如果的子类没有实现抽象父类中的所有抽象方法，那么子类也必须定义为abstract类型。

接口（interface）
- interface 可以说成是抽象类的一种特例，接口中的所有方法都必须是抽象的。

- 接口中的方法定义默认为public abstract类型，接口中的成员变量类型默认为public static final。

下面比较一下两者的语法区别：

1. 抽象类可以有构造方法，接口中不能有构造方法。
2. 抽象类中可以有普通成员变量，接口中没有普通成员变量
3. 抽象类中可以包含非抽象的普通方法，接口中的所有方法必须都是抽象的，不能有非抽象的普通方法。
4. 抽象类中的抽象方法的访问类型可以是public，protected和（默认类型,虽然eclipse下不报错，但应该也不行），但接口中的抽象方法只能是public类型的，并且默认即为public abstract类型。
5. 抽象类中可以包含静态方法，接口中不能包含静态方法
6. 抽象类和接口中都可以包含静态成员变量，抽象类中的静态成员变量的访问类型可以任意，但接口中定义的变量只能是public static final类型，并且默认即为public static final类型。
7. 一个类可以实现多个接口，但只能继承一个抽象类。


### 五、java 面向对象的三个特性：
继承、封装、多态。

#### 1. 继承：<br>
1. 单继承
2. 成员变量
    - 当子父类中出现一样的属性时，子类类型的对象，调用该属性，值是子类的属性值。
    - 如果想要调用父类中的属性值，需要使用一个关键字：super
3. 成员函数。
   - 当子父类中出现了一模一样的方法时，建立子类对象会运行子类中的方法。好像父类中的方法被覆盖掉一样。所以这种情况，是函数的另一个特性：覆盖(复写，重写)
   - 什么时候使用覆盖呢？当一个类的功能内容需要修改时，可以通过覆盖来实现。
4. 构造函数。
   - 发现子类构造函数运行时，先运行了父类的构造函数。为什么呢?
   - 原因：子类的所有构造函数中的第一行，其实都有一条隐身的语句super();
   - 
5. 关于继承的注意事项：
- 只支持单继承，即一个子类只允许有一个父类，但是可以实现多级继承，及子类拥有唯一的父类，而父类还可以再继承。
- 子类可以拥有父类的属性和方法。
- 子类可以拥有自己的属性和方法。
- 子类可以重写覆盖父类的方法。

#### 2. 封装：<br>
##### 2.1. 什么是封装
封装（Encapsulation）是面向对象方法的重要原则，就是把对象的属性和操作（或服务）结合为一个独立的整体，并尽可能隐藏对象的内部实现细节。
- 将类的某些信息隐藏在类的内部，不允许外部程序进行直接的访问调用。
- 通过该类提供的方法来实现对隐藏信息的操作和访问。
- 隐藏对象的信息。
- 留出访问的对外接口。

##### 2.2. 封装的使用
- 使用private修饰符，表示最小的访问权限。
- 对成员变量的访问，统一提供setXXX，getXXX方法。

#### 3：多态
##### 3.1. 什么是多态
多态是同一个行为具有多个不同表现形式或形态的能力。
##### 3.2. 多态的体现形式
- 继承
- 重写、重载
- 父类指向子类
- 向上转型、向下转型

##### 3.3 向上转型

```
格式：父类名称 对象名 = new 子类名称(); 
      含义：右侧创建一个子类对象，把它当作父类来使用。
      注意：向上转型一定是安全的。
      缺点：一旦向上转型，子类中原本特有的方法就不能再被调用了。	
```



### 六、Object 类包含的方法：

一共有9个，分别是：

1. clone 
2. getClass
3. toString
4. finalize
5. equals
6. hashCode
7. wait
8. notify
9. notifyAll


### 七.集合

#### 1.集合包括哪些：
List、 Map 、Set
#### 2.List、 Map 、Set 区别：

1. List和Set都是继承自Collection接口，map不是
2. List元素可以重复，元素顺序与插入顺序相同，其子类有LinkedList和ArrayList
3. Set元素不能重复，元素顺序与插入顺序不同，子类有HashSet（通过HashMap实现），LinkedHashSet，TreeSet（红黑树实现，排序的）
4. Map是键值对映射容器，key value 形式

#### 3.list常用的包括哪些：
 * ArrayList、
 * LinkedList、
 * Vector、

CopyOnWriteArrayList、LazyList 等


#### 4.Map常用的包括哪些：
 * HashMap
 * TreeMap
 * Hashtable
 * SortedMap

ConcurrentHashMap、 LinkedHashMap、 LinkedTreeMap


#### 5.Set常用的包括哪些：
 * SortedSet
 * HashSet
 * TreeSet

#### 6.ArrayList、 LinkedList、 Vector、 CopyOnWriteArrayList 区别

ArrayList：
1. 线程不安全
2. 数组实现
3. 初始容量为10
4. 扩容增量：原容量的 0.5倍+1** <br>
如 ArrayList的容量为10，一次扩容后是容量为16



LinkedList
1. 线程不安全
2. 双向链表实现

Vector
1. 线程安全的
2. 非常类似ArrayList 
3. synchronized 确保线程安全 
4. 初始容量为 10 
5. 加载因子为1：即当 元素个数 超过 容量长度 时，进行扩容 <br>
扩容增量：原容量的 1倍 <br>
如 Vector的容量为10，一次扩容后是容量为20

CopyOnWriteArrayList
1. 用于读多写少的并发场景，比如白名单、黑名单
2. CopyOnWrite容器即写时复制的容器。通俗的理解是当我们往一个容器添加元素的时候，不直接往当前容器添加，而是先将当前容器进行Copy，复制出一个新的容器，然后新的容器里添加元素，添加完元素之后，再将原容器的引用指向新的容器。这样做的好处是我们可以对CopyOnWrite容器进行并发的读，而不需要加锁，因为当前容器不会添加任何元素。所以CopyOnWrite容器也是一种读写分离的思想，读和写不同的容器。


#### 6.HashMap 实现原理
1. 在1.7中，HashMap采用数组+单链表的结构；1.8中，采用数组+单链表或红黑树的结构（当链表size > 8时，转换成红黑树，当链表size<6时 退化为链表）
2. HaspMap中有两个关键的构造函数，一个是初始容量（16），另一个是负载因子（2的n次幂）。
3. 初始容量即数组的初始大小，当map中元素个数 > 初始容量*负载因子时，HashMap调用resize（）方法扩容
4. 在存入数据时，对key的hashCode再次进行hash（），目的是让hash值分布均匀
5. 对hash() 返回的值与容量进行与运算，确定在数组中的位置
6. key可以为null，null的hash值是0


#### 7.ConcurrentHashMap 详解

##### 7.1 JDK1.7的实现
在JDK1.7版本中，通过分段锁实现，读不枷锁（通过volatile保证可见性）。
ConcurrentHashMap的数据结构是由一个Segment数组和多个HashEntry组成，如下图所示：

![image](https://upload-images.jianshu.io/upload_images/5220087-8c5b0cc951e61398.png?imageMogr2/auto-orient/strip|imageView2/2/w/767/format/webp)

Segment数组的意义就是将一个大的table分割成多个小的table来进行加锁，也就是上面的提到的锁分离技术，而每一个Segment元素存储的是HashEntry数组+链表，这个和HashMap的数据存储结构一样

##### 7.1.1 put操作
对于ConcurrentHashMap的数据插入，这里要进行两次Hash去定位数据的存储位置

从上Segment的继承体系可以看出，Segment实现了ReentrantLock,也就带有锁的功能，当执行put操作时，会进行第一次key的hash来定位Segment的位置，如果该Segment还没有初始化，即通过CAS操作进行赋值，然后进行第二次hash操作，找到相应的HashEntry的位置，这里会利用继承过来的锁的特性，在将数据插入指定的HashEntry位置时（链表的尾端），会通过继承ReentrantLock的tryLock（）方法尝试去获取锁，如果获取成功就直接插入相应的位置，如果已经有线程获取该Segment的锁，那当前线程会以自旋的方式去继续的调用tryLock（）方法去获取锁，超过指定次数就挂起，等待唤醒

##### 7.1.2 get操作
ConcurrentHashMap的get操作跟HashMap类似，只是ConcurrentHashMap第一次需要经过一次hash定位到Segment的位置，然后再hash定位到指定的HashEntry，遍历该HashEntry下的链表进行对比，成功就返回，不成功就返回null

##### 7.1.3 size操作
计算ConcurrentHashMap的元素大小是一个有趣的问题，因为他是并发操作的，就是在你计算size的时候，他还在并发的插入数据，可能会导致你计算出来的size和你实际的size有相差（在你return size的时候，插入了多个数据），要解决这个问题，JDK1.7版本用两种方案

- 第一种方案他会使用不加锁的模式去尝试多次计算ConcurrentHashMap的size，最多三次，比较前后两次计算的结果，结果一致就认为当前没有元素加入，计算的结果是准确的
- 第二种方案是如果第一种方案不符合，他就会给每个Segment加上锁，然后计算ConcurrentHashMap的size返回
。

##### 7.2 JDK1.8的实现
JDK1.8的实现已经摒弃了Segment的概念，而是直接用Node数组+链表+红黑树的数据结构来实现，并发控制使用Synchronized和CAS来操作，整个看起来就像是优化过且线程安全的HashMap，虽然在JDK1.8中还能看到Segment的数据结构，但是已经简化了属性，只是为了兼容旧版本

说明：ConcurrentHashMap的数据结构（数组+链表+红黑树），桶中的结构可能是链表，也可能是红黑树，红黑树是为了提高查找效率。

##### 7.2.1 put操作

1. 如果没有初始化就先调用initTable（）方法来进行初始化过程
2. 如果没有hash冲突就直接CAS插入
3. 如果还在进行扩容操作就先进行扩容
4. 如果存在hash冲突，就加锁来保证线程安全，这里有两种情况，一种是链表形式就直接遍历到尾端插入，一种是红黑树就按照红黑树结构插入，
5. 最后一个如果Hash冲突时会形成Node链表，在链表长度超过8，Node数组超过64时会将链表结构转换为红黑树的结构，break再一次进入循环
6. 如果添加成功就调用addCount（）方法统计size，并且检查是否需要扩容

##### 7.2.2 get操作

1. 计算hash值，定位到该table索引位置，如果是首节点符合就返回
2. 如果遇到扩容的时候，会调用标志正在扩容节点ForwardingNode的find方法，查找该节点，匹配就返回
3. 以上都不符合的话，就往下遍历节点，匹配就返回，否则最后就返回null

##### 7.2.3 size操作
在JDK1.8版本中，对于size的计算，在扩容和addCount()方法就已经有处理了，JDK1.7是在调用size()方法才去计算，其实在并发集合中去计算size是没有多大的意义的，因为size是实时在变的，只能计算某一刻的大小，但是某一刻太快了，人的感知是一个时间段，所以并不是很精确




#### 8.HashMap、 HashTable、 ConcurrentHashMap 的null处理
1. HashMap允许key value 为null
2. HashTable、 ConcurrentHashMap 不允许key value为null
3. 



#### 9.HashMap、ArrayList、Vector 的扩容机制分别是什么？
HashMap：
- HashMap 扩容：  数组 默认大小16
- hashcode相同存到链表中（链表中数据8个以上变为红黑树，6个时退化成链表，避免频繁转换） 2的n次幂碰撞最少， 3/4的时候扩容

ArrayList、Vector默认初始容量为10

Vector：线程安全，但速度慢
- 底层数据结构是数组结构
- 加载因子为1：即当 元素个数 超过 容量长度 时，进行扩容
- 扩容增量：原容量的 1倍
- 如 Vector的容量为10，一次扩容后是容量为20
    
ArrayList：线程不安全，查询速度快
- 底层数据结构是数组结构
- 扩容增量：原容量的 0.5倍+1**
- 如 ArrayList的容量为10，一次扩容后是容量为16


#### 10 HashMap线程安全的解决方案
1. 使用Collections.synchronizedMap()方法，该方法的实现方式是使用synchronized关键字
2. 使用ConcurrentHashMap，性能比Collections.synchronizedMap()更好

注意： ConcurrentHashMap 性能比Collections.synchronizedMap()方法性能更好，因为 ConcurrentHashMap 只在hash冲突时 synchronized 锁。而Collections.synchronizedMap() 是加在put(),get(),remove()等方法上的synchronized方法锁。


#### 11 HashMap的扩容过程
1. 在初次加载时，会调用resize（）进行初始化
2. 当put（）时，会查看当前元素个数是否大于阈值（阈值=数组长度*负载因子），当大于时，调用resize方法扩容
3. 新建一个数组，扩容后的容量是原来的两倍
4. 将原来的数据重新计算位置，拷贝到新的table上



#### 12 使用Collections.SynchronizedList和Vector的区别
SynchronizedList和Vector的一个比较明显区别就是一个使用了同步代码块，一个使用了同步方法。
所以，SynchronizedList和Vector的区别目前为止有两点： 1.如果使用add方法，那么他们的扩容机制不一样。 2.SynchronizedList可以指定锁定的对象。

但是，凡事都有但是。 SynchronizedList中实现的类并没有都使用synchronized同步代码块。其中有listIterator和listIterator(int index)并没有做同步处理。但是Vector却对该方法加了方法锁。 所以说，在使用SynchronizedList进行遍历的时候要手动加锁。

但是，但是之后还有但是。

之前的比较都是基于我们将ArrayList转成SynchronizedList。那么如果我们想把LinkedList变成线程安全的，或者说我想要方便在中间插入和删除的同步的链表，那么我可以将已有的LinkedList直接转成 SynchronizedList，而不用改变他的底层数据结构。而这一点是Vector无法做到的，因为他的底层结构就是使用数组实现的，这个是无法更改的。

所以，最后，SynchronizedList和Vector最主要的区别： **1.SynchronizedList有很好的扩展和兼容功能。他可以将所有的List的子类转成线程安全的类。 2.使用SynchronizedList的时候，进行遍历时要手动进行同步处理。 3.SynchronizedList可以指定锁定的对象。**

---

### 八 内存

#### 8.1 JVM内存模型
- 堆
- 本地方法栈
- 虚拟机栈
- 方法区
- 程序计数器
- 

线程共享：堆、方法区

非线程共享： 虚拟机栈、本地方法栈、程序计数器

#### 8.1.1 堆

- Java堆（Heap）,是Java虚拟机所管理的内存中最大的一块。Java堆是被所有线程共享的一块内存区域，在虚拟机启动时创建。此内存区域的唯一目的就是存放对象实例，**几乎**所有的对象实例都在这里分配内存。

- 堆内存是所有线程共有的，可以分为两个部分：年轻代和老年代
- 新生代的回收机制采用复制算法
- 老生代采用的回收算法是标记整理算法











