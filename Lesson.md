Welcome to the JAVA_STUDY wiki!

************************************************************/**DAY1*/********************************************
注释： /** */是函数功能注释，会显示在文档中
      /* */是代码逻辑注释，不会显示在文档中

命名规则：驼峰规则：第一个单词小写之后的单词大写

变量分为数字和非数字型
数字型分为整型和浮点型
整型包括byte,short,int,long(所占存储空间分别为1，2，4，8)
浮点型包括float,double
非数字型包括char型（2）

定义long型变量或者float型变量时后面出错可以在数字后加上l/L或者是f/F(建议大写)

# 运算符
a++先引用后自增
++a先自增后引用
example：
          int a=1,b;
          b=a++;
          System.out.println(a);
          System.out.println(b);
结果：2
      1
example：
          int a=1,b;
          b=++a;
          System.out.println(a);
          System.out.println(b);
 结果：2
      2
      
复合赋值运算：内含强转，右部看作一个整体

强制类型转换：向高看齐(在运算时运算结果与高精度的运算数的精度保持一致)
不强转不一定不出问题，强转不一定出问题（损失数据）
相同类型：高存储向低存储有事
         低存储向高存储有事
不同类型：高精度向低精度有事
         低精度向高精度有事
         
 比较运算和逻辑运算的运算结果都是布尔型的 
 
 逻辑运算符-短路问题
 &&与运算符：前面条件不成立后面的就不看了
 int a=2,b=3;
 boolean bl=a>4&&++b<3;
 System.out.println(b);
 此时b=3
 &与运算符：前面条件不成立后面的仍然要看
 int a=2,b=3;
 boolean bl=a>4&++b<3;
 System.out.println(b);
 此时b=4
 ||或运算符：前面条件成立后面的就不看了
 int a=2,b=3;
 boolean bl=a<4||++b<3;
 System.out.println(b);
 此时b=3
 |或运算符：前面条件成立后面的仍然要看
 int a=2,b=3;
 boolean bl=a<4|++b<3;
 System.out.println(b);
 此时b=4
 
 数组被当作对象：他有自己的属性length
 数组被声明 int[] array;（建议）或是int array[];
 int[][] array;
 数组被分配空间：被分配空间后默认存储数值0
 int[] array=new int[5];
 int[][] array=new int[2][3];此时array.length=2(二维数组被看作是几个一维数组合并，此时length代表有几个一维数组合并,想要查第一维的length时用array[0].length)
 
 数组下标其实是指偏移量（与指针指向的偏移量（指针指向array[0]））
 
 不规则二维数组：被认为的两个一维数组长度不同是可以存在的
 int[][] array=new int[2][];
 ...
 
 输入密码直到正确用do while
  //输入密码直到正确
          int password=123456;int number=3;
          int input;
          do{
               Scanner sc=new Scanner(System.in);
               System.out.println("请输入密码：");
               input=sc.nextInt();
               number--;
          }while(input!=password&number!=0);
          if(number!=0)
          System.out.println("登录成功");
          else
          System.out.println("错误次数太多，已经冻结您的账号😀");
 
**********************************************************/**DAY2*/**********************************************
Switch 在case中不能放置一个变量，即使前面已经给这个变量赋值了，除非用final使变量变为常量。
在case中从上至下进行比较直到遇到相等的值。只要遇到相同的值往下就不比较了，直到遇到break跳出，否则往下执行（但不比较）。
this的用法:
1.使用this关键字引用成员变量
2.使用this关键字在自身构造方法内部引用其它构造方法
3.使用this关键字代表自身类的对象
4.使用this关键字引用成员方法

public Person(String name ,int age)
{
this.name =name;-------------------①
this.age=age;
}
public Person(String name ,int age,double height)
{
this(name,age);------->必须在第一行-------------->③
this.height=height;
}

super()：子类构造函数调用父类无参数的构造方法。
在没有父类无参数构造方法时，必须自己写一个构造函数，在此构造函数中可以使用super(...)函数传参来使用父类中的有参数的构造函数。

在子类中调用父类被覆盖的方法：
return super.sum(n);

若父类的方法不想被重写，则在对应方法前声明final。

命名错误时右击refactor，之后rename。

Person p1=new Person();//p1是一个引用，指向新建对象的一个指针
Person p2=p1;//此时两个引用指向同一个对象

父类对不同种子类进行引用的应用：
Shape[] shapes=new Shapes[3];
shapes[0]=new Rectangle(2,3);
shapes[1]=new Rectangle(4,4);
shapes[2]=new Triangle(2,6);

double r=0;
for(int i=0;i<shapes.length;i++){
  r=r+shapes[i].area();
}

**********************************************/**DAY3*/********************************************************************
类加载就是将该类的.class文件(在bin中)加载到内存中

static修饰的最早被加载，所以其中不能有非静态的方法和变量(从技术上讲，它在加载时如果其中的变量还没有分配空间或者不知道是哪个对象的属性)。它像是一个图纸只需被加载一次。

先加载后创建

static 还可以被用来修饰语句块，块就是一对大括号括起来的语句。

静态变量可以用类名访问也可以用对象名访问（建议使用类名访问）
跟具体对象没有关系的方法用static修饰

包跟包之间是不透明的，想要引用其他包的类在前面加上包名
或者在前面加上import 包名.类名；如果需要这个包中的很多类，则不需要一个一个的引入，直接包名.*
包与包可以嵌套，在使用import时如果将其所有包引用过来，是不可以直接使用其中嵌入的包中的类的。
总结：包就像是一个行李包，import一个包就像是拉开一层链。

访问修饰符：public, protected, 默认, private
默认：同包下的类去访问
protected：同包下的类去访问，出了包的子类也可以访问
private:只有自己本类可以访问

子类在继承父类的方法时，不能降低访问度。

一个类中只要出现抽象方法，这个类必须被定义为抽象类。抽象类不能创建对象。子类中继承了父类的抽象方法，所以他也是一个抽象类。但是如果在子类中实现了父类中的抽象方法，就可以摘掉abstract的这个帽子。只有将所有的抽象方法全部实现才能摘掉这个帽子。
把一个方法定义成抽象方法时：1.我这个类能不能实现这个方法（不能）2.我的子孙能不能实现这个方法。（能）
这时将这个方法定义为抽象方法。

接口可以定义属性
定义属性时必须要赋上默认值，它之前自带关键字（public static final）
定义方法时，它之前自带（public abstract）,所以说接口里的方法都是抽象方法。
子类实现接口时必须实现所有的方法。一个类只能继承一个父类但是可以实现多个接口。
当这多个接口中有同名的方法时，只需要在子类中实现一个方法即可。