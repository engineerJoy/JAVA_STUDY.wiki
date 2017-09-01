一个static方法只能在其中调用其他static方法以及static常量。

byte以及short变量运算时默认把它们当作int型

java中带小数点的数都默认是double型的，科学计数法属于浮点型，默认也是double型的。

switch中只能有int型和枚举型enum.而char可以转为int型。

switch中变量的类型所能取到的范围必须能够包括case中的值所取的范围。

被final修饰的变量可以被重写，而方法不能被重写。

String型的是一个类，所以String型的对象就相当于是一个指针。

indexOf()从0开始计数，返回的是该字符在字符串中的位置，如果找不着就返回-1。substring(beginindex,endindex)截取字符串，beginindex包括，endindex不包括。（开始字符在字符串的偏移量，需要截取的子字符串的长度）
for example:
给定一个JAVA程序的代码片断,如下：
String s=" hello, world ";
System.out.println(A);
运行后,要输出字符串world ,A处应该填入（ A,C ）
A. s.substring(s.indexOf("w"), s.length())
B. s.substring(s.charAt("w"), s.length())
C. s.substring(6 , 11)
D. s.substring(7 , 12)

