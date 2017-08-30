Block1 继承

java中在生成对象的过程中，会先初始化对象的成员变量，然后再执行构造器。也就是说类中的变量会在任何方法（包括构造函数）调用之前得到初始化。
example：
public class Test {
    public static void main(String[] args)  {
        new Meal();
    }
}
 
 
class Meal {
     
    public Meal() {
        System.out.println("meal");
    }
     
    Bread bread = new Bread();
}
 
class Bread {
     
    public Bread() {
        System.out.println("bread");
    }
}
End example

输出结果是：
bread
meal

关于继承：
在同一个包中的子类可以继承父类的成员变量和方法，但是只可以继承public和protected的，不能继承private。
而在子类中如果定义了与父类同名的成员变量或者方法，就会隐藏父类的成员变量或者覆盖父类的方法。这时想要在子类中访问父类的同名变量或是方法就需要使用super关键字来进行引用。

子类的构造方法像是在盖房子似的，必须要有父类的构造方法作为基础。在父类中有无参数的构造方法时，子类就默认继承，并可以直接构建属于自己的构造方法。但是当父类中没有无参数的构造方法，只有有参数的构造方法时，这时想要写出子类的构造方法必须要用super关键字对父类进行传参才可继续写自己的构造方法。如事例：

class Shape {
     
    protected String name;
     
    public Shape(){
        name = "shape";
    }
     
    public Shape(String name) {
        this.name = name;
    }
}
 
class Circle extends Shape {
     
    private double radius;
     
    public Circle() {
        radius = 0;
    }
     
    public Circle(double radius) {
        this.radius = radius;
    }
     
    public Circle(double radius,String name) {
        this.radius = radius;
        this.name = name;
    }
}
　　这样的代码是没有问题的，如果把父类的无参构造器去掉，则下面的代码必然会出错。

　　改成下面这样就行了：

public Circle() {
        super（“cicle”）;
        radius = 0;
    }
...

4.super

　　super主要有两种用法：

　　1）super.成员变量/super.成员方法;

　　2）super(parameter1,parameter2....)

　　第一种用法主要用来在子类中调用父类的同名成员变量或者方法；第二种主要用在子类的构造器中显示地调用父类的构造器，要注意的是，如果是用在子类构造器中，则必须是子类构造器的第一个语句。

面试题：
question1:下面这段代码的输出结果是什么？
public class Test {
    public static void main(String[] args)  {
        new Circle();
    }
}
 
class Draw {
     
    public Draw(String type) {
        System.out.println(type+" draw constructor");
    }
}
 
class Shape {
    private Draw draw = new Draw("shape");
     
    public Shape(){
        System.out.println("shape constructor");
    }
}
 
class Circle extends Shape {
    private Draw draw = new Draw("circle");
    public Circle() {
        System.out.println("circle constructor");
    }
}
输出答案：
shape draw constructor
shape constructor
circle draw constructor
circle constructor
答案总结：记住一点：父类的构造器调用以及初始化过程一定在子类的前面。
question2:下面这段代码的输出结果是什么？
public class Test {
    public static void main(String[] args)  {
        Shape shape = new Circle();
        System.out.println(shape.name);
        shape.printType();
        shape.printName();
    }
}
 
class Shape {
    public String name = "shape";
     
    public Shape(){
        System.out.println("shape constructor");
    }
     
    public void printType() {
        System.out.println("this is shape");
    }
     
    public static void printName() {
        System.out.println("shape");
    }
}
 
class Circle extends Shape {
    public String name = "circle";
     
    public Circle() {
        System.out.println("circle constructor");
    }
     
    public void printType() {
        System.out.println("this is circle");
    }
     
    public static void printName() {
        System.out.println("circle");
    }
}
输出结果：
shape constructor
circle constructor
shape
this is circle
shape
答案总结：
当用父类的引用指向子类的对象时，如果子类重写了父类的方法，那么在调用这个方法的时候，将会调用子类的这个方法，而如果子类隐藏了父类的变量，那么在调用这个变量时，将会调用父类的这个变量。

多态必须满足的3个条件：1.继承2.重写3.父类的引用指向子类的对象。

Block2 抽象类与接口
抽象类方式中，抽象类可以拥有任意范围的成员数据，同时也可以拥有自己的非抽象方法，但是接口方式中，它仅能够有静态、不能修改的成员数据（但是我们一般是不会在接口中使用成员数据），同时它所有的方法都必须是抽象的。在某种程度上来说，接口是抽象类的特殊化。




