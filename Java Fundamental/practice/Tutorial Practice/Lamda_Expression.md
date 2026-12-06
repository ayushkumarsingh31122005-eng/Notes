## How to define a Lambda Expression 
```
@FunctionalInterface 
interface MyLambda{
  public void display();
}
/*class My implements MyLambda{
  @Override 
  public void display(){
    System.out.println("Hello World!");
  }
}
*/
public class LambdaDemo{
  public static void main(String ...args){
    MyLambda m = ()->{System.out.println("Hello WOrld");};
    m.display();
  }
}
```

## Passing an argument to Lambda Expression 
```
@FunctionalInterface 
interface  MyLambdaA{
  public  void display(String str);
}
public class LambdaDemo{
  public static void main(String ...args){
    MyLambdaA m = (s)->{System.out.println(s);};
    m.display("Hello Mr. Singh !");
  }
}
```
## Passing Intergers to Lambda Expression 
```
@FunctionalInterface 
interface  MyLambdaA{
  public  int  add(int a, int b);
}
public class LambdaDemo{
  public static void main(String ...args){
    MyLambdaA m = (x,y)-> x+y;
   System.out.println( m.add(5,10));
  }
}
```

## In Lambda Expression we can not update the variable  declared inside the method !
```
@FunctionalInterface  
interface MyLambda{
  public void display();
}

class Demo{
  int temp =0; 
  public  void method1(){
    int count = 0 ; 
    MyLambda ml=()->{
      int x = 0; 
      System.out.println("Hii");
      System.out.println("Bye"+ count++); // here updating 'count' is not "Local Variable" allowed !
    };
  }
}
```
# Variable Declared inside the Lambda is allowed to update
```
@FunctionalInterface  
interface MyLambda{
  public void display();
}

class Demo{
  int temp =0; 
  public  void method1(){
    int count = 0 ; 
    MyLambda ml=()->{
      int x = 0; 
      System.out.println("Hii");
      System.out.println("Bye"+ x++); // Here the Lambda Expression allows you to update 'x' , since it is inside the lambda
    };
  }
}
```

### Instance Variables are also allowed to update inside the Lambda !
```
@FunctionalInterface  
interface MyLambda{
  public void display();
}

class Demo{
  int temp =0; 
  public  void method1(){
    int count = 0 ; 
    MyLambda ml=()->{
      int x = 0; 
      System.out.println("Hii");
      System.out.println("Bye"+ temp++); // Here the instance variable 'temp' is allowed to update !
    };
  }
}
```
## Passing Lambda Expression as a Parameter or Lambda expression as Object !
```
@FunctionalInterface  
interface MyLambda{
  public void display();
}

class UseLambda{
  public  void callLambda(MyLambda ml){
    ml.display();
  }
}
class Demo{
 
  public  void method1(){
   UseLambda ul = new UseLambda();
   ul.callLambda(()->{System.out.println("Hello");});
    }
    
  }

  public class LambdaDemo {
  
    public  static  void main(String  ... args ){
      Demo d = new Demo();
      d.method1();
    }
  }

```

## Using Method as Reference 
```
@FunctionalInterface  
interface MyLambda{
  public void display(String str);
}

  public class LambdaDemo {
 
    public  static  void reverse(String str){
      StringBuffer sb = new StringBuffer(str);
      sb.reverse();
      System.err.println(sb);
    }

    public  static  void main(String  ... args ){
     MyLambda ml = System.out::println;
     ml.display("Hey Ayush!");
    }
  }

```