# java-基础知识

### 1.基础数据类型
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
    ｛-2^31, 2^311｝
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


### 2.引用数据类型
数组、类、接口

### 3.创建一个对象都在内存中做了什么事情？

1：先将硬盘上指定位置的Person.class文件加载进内存。

2：执行main方法时，在栈内存中开辟了main方法的空间(压栈-进栈)，然后在main方法的栈区分配了一个变量p。

3：在堆内存中开辟一个实体空间，分配了一个内存首地址值。new

4：在该实体空间中进行属性的空间分配，并进行了默认初始化。

5：对空间中的属性进行显示初始化。

6：进行实体的构造代码块初始化。

7：调用该实体对应的构造函数，进行构造函数初始化。（）

8：将首地址赋值给p ，p变量就引用了该实体。(指向了该对象)

### 4.Static 关键字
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

### 5、abstract修饰符：
- abstract类不能实例化对象
- abstract类可以不包含abstract方法，但是只要有一个abstract方法那么该类必须为abstract类
- abstract方法没有方法体，需要被override
- abstract类的子类要么实现其父类全部的abstract method，要么也是一个abstract类
- abstract不能修饰属性
- abstract不能修饰局部变量（方法级局部变量（形参级局部变量，方法体级局部变量）或块级局部变量）
- 
### 6. final、static、abstract之间的关系：
- final、abstract不能共存（无论在类、方法、属性、局部变量上都不能共存）
- static、abstract不能共存（无论在类、方法、属性、局部变量上都不能共存）
- 可以出现final static field（该类成员属性不能被修改）
- 可以出现final static method（该类成员方法不能被override）
- 
### 7、abstract 和interface的区别 ：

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


### 8、java 面向对象的三个特性：
继承、封装、多态。

一. 继承：<br>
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

二. 封装：<br>
1. 



### 8、Object 类包含的方法：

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


### 9.集合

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






#### 7.HashMap、 HashTable、 ConcurrentHashMap 的null处理
1. HashMap允许key value 为null
2. HashTable、 ConcurrentHashMap 不允许key value为null
3. 


#### HashMap、ArrayList、Vector 的扩容机制分别是什么？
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









