# Ex.No:4(B) INTRODUCTION TO JAVA INHERITANCE

## AIM:
To create  a Java program to perform the inheritance concept for employee details.

## ALGORITHM :
1.	Start the Program
2.	Define class `Person`:
-	a) Declare `emp_id`, `name`, and `dept` as instance variables
3.	Define class `Employee` that extends `Person`:
-	a) Define method `getDetails()`:
-	i) Create a `Scanner` object `sc`
-	ii) Read `name`, `emp_id`, and `dept` from user input
-	b) Define method `display()`:
-	i) Print the `name`, `emp_id`, and `dept`
4.	Define `Main` class with `main` method:
-	a) Create an `Employee` object `emp`
-	b) Call `getDetails()` to input employee details
-	c) Call `display()` to output employee details
5.	End








## PROGRAM:
 ```
/*
Program to implement a Inheritance using Java
Developed by: Janani S
RegisterNumber:  212224230103
*/
```

## Sourcecode.java:
```
class Parent {
  void display(){
    System.out.println("I am a Bird");
  }
}

class Child extends Parent{

  public void  display(){
    System.out.println("I am a Parrot");
  }

  public void print(){

    
    this.display();

    super.display();
  }
}

public class Main {
  public static void main(String[] args) {
    Child obj = new Child();
    obj.print();
  }
}
```
## OUTPUT:
```
Expected             Got
I am a Parrot        I am a Parrot
I am a Bird          I am a Bird
```



## RESULT:
Thus the Java program to implement the inheritance concept for employee details was  executed successfully.

