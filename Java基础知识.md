## Java基础知识
#### int与Integer的区别
1. Integer是int的包装类
2. Integer是个对象，需要实例化才能使用，默认是null. int默认是0
3. 对于两个非new生成的Integer对象，进行比较时，如果两个变量的值在区间-128到127之间，则比较结果为true，如果两个变量的值不在此区间，则比较结果为false。因为Java对于 -128与127之间的数，会进行缓存。

#### utf-8编码中的中文占几个字节；int型几个字节？
int型的utf-8占1个字节，中文编码占3~4个字节

#### int、char、long、short各占多少字节数
int在Java里面占4个字节，short和char占用2个字节，long占8个字节

#### 注解的基本原理
使用Java的元注解为类、方法、变量等标注意义。在定义注解解析器的时候，使用Java的Class getAnnotation方法，获取注解的意义，实现不同的逻辑。

#### 枚举的本质
枚举是Java实现的继承自Enumd的单例类。它的构造函数是枚举的名字与数字。类似
<pre>
 private Animal(String s, int i) {
	super(s,i);
}
</pre>

#### String、StringBuffer与StringBuilder的区别
1. String是只读字符串，字符串的内容是不被改变的
2. StringBuffer与StringBuilder的内容，是可以改变的。String的char数组是final的，只能在构造的时候赋值。
3. StringBuffer与StringBuilder继承于同一个基类AbstractStringBuilder
4. StringBuffer是线性安全的，StringBuilder是非线程安全
