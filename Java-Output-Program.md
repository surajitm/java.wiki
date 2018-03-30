# Basic output puzzle:
  ```
   O/P for the following program?
   Q1)  public void puzzle1(){
		int x=1;
		int y=6;
		while(y--){
			x++;
		}
	}
O/P: Compile Time Error
Cause: While loop accepts only Boolean value ,here it is an integer.

00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
 Q2)  class Test {
       protected int x, y;
       }
    class Main {
       public static void main(String args[]) {
        Test t = new Test();
        System.out.println(t.x + " " + t.y);
    }
} 
000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
Q3)// filename Test.java
class Test {
    public static void main(String[] args) {
        for(int i = 0; 1; i++) {
            System.out.println("Hello");
            break;
        }
    }
}

000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
Q4)// filename Test.java
class Test {
    public static void main(String[] args) {
        for(int i = 0; true; i++) {
            System.out.println("Hello");
            break;
        }
    }
}
// Output: Hello
0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
Q5)// filename Main.java
class Main {
    public static void main(String args[]) {   
        System.out.println(fun());
    } 
    int fun() {
        return 20;
    } 
}
//Compilation error - static method can not call non-static method.
000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
class Base {
    public void Print() {
        System.out.println("Base");
    }         
}
 
class Derived extends Base {    
    public void Print() {
        System.out.println("Derived");
    }
}

class Main{
    public static void DoPrint( Base o ) {
        o.Print();   
    }
    public static void main(String[] args) {
        Base x = new Base();
        Base y = new Derived();
        Derived z = new Derived();
        DoPrint(x);
        DoPrint(y);
        DoPrint(z);
    }
}
O/p: 
Base
Derived
Derived
0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

// filename Main.java 
class Point {
    protected int x, y;
  
    public Point(int _x, int _y) {
        x = _x;
        y = _y;
    }
}
 
public class Main {
    public static void main(String args[]) {
      Point p = new Point();
      System.out.println("x = " + p.x + ", y = " + p.y);
    }    
}
O/P: Compillation Error
There is no problem with access modifier because protected data can be accessed inside the same package.
Problem is there is a parameterize constructor and java will not provide default constructor.

0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
class Test1 {   
    Test1(int x) {
        System.out.println("Constructor called " + x);
    }
}
  
// This class contains an instance of Test1 
class Test2 {    
    Test1 t1 = new Test1(10);   
  
    Test2(int i) { t1 = new Test1(i); } 
  
    public static void main(String[] args) {    
         Test2 t2 = new Test2(5);
    }
}
O/P: 5
0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

class Base {
    protected void foo() {}
} 
class Derived extends Base {
    void foo() {}
} 
public class Main {
    public static void main(String args[]) {
        Derived d = new Derived();
        d.foo();
    }
} 

O/P:Compile time error
In base protected access and in derived class default.So,derived has more restriction.So,it will throw compiler error.
0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

class Complex {
    private double re, im;    
    public String toString() {
        return "(" + re + " + " + im + "i)";
    }
    Complex(Complex c) {
        re = c.re;
        im = c.im;
    }
}
 
public class Main {
    public static void main(String[] args) {
        Complex c1 = new Complex();
        Complex c2 = new Complex(c1); //Compile time error
        System.out.println(c2); 
    }
}

O/P:
In java if we create parameterize constructor then java does not provide default constructor.

0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
public class Main
{
    public static void gfg(String s)
    {    
        System.out.println("String");
    }
    public static void gfg(Object o)
    {
        System.out.println("Object");
    }
 
    public static void main(String args[])
    {
        gfg(null);
    }
} 

O/P: String
In method overload more specific method will be taken.As String is more specific than Object class.So gfg(String s) called.

0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

public class Main
{
    public static void gfg(String s)
    {    
        System.out.println("String");
    }
    public static void gfg(Object o)
    {
        System.out.println("Object");
    }
    public static void gfg(Integer i)
    {
        System.out.println("Integer");
    }
 
    public static void main(String args[])
    {
        gfg(null);
    }
}

O/P: Compile time error.

public class Main
{
    public static void main(String args[])
    {
        String s1 = "abc";
        String s2 = s1;
        s1 += "d";
        System.out.println(s1 + " " + s2 + " " + (s1 == s2));
 
        StringBuffer sb1 = new StringBuffer("abc");
        StringBuffer sb2 = sb1;
        sb1.append("d");
        System.out.println(sb1 + " " + sb2 + " " + (sb1 == sb2));
    }
} 

O/P:
abcd abc false
abcd abcd true

0000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
// Main.java
public class Main
{
    public static void main(String args[])
    {
        short s = 0;
        int x = 07;
        int y = 08;
        int z = 112345;
 
        s += z; //Compile time error [internal type casting can not be happen]
        System.out.println("" + x + y + s);
    }
} //end class

 [set 6] to cover Link: https://www.geeksforgeeks.org/tag/java-output/page/4/

  
  ```
  
 