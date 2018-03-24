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





  
  ```
  
 