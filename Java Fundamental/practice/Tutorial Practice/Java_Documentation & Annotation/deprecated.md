# Deprecated Annotation
```
class OldClass{
  public void display(){
    System.out.println("Hello");
  }
  @Deprecated 
  public void show(){
    System.out.println("Hii");
  }
}
public class DperecatedDemo{
  public static void main(String ...args){
    OldClass obj = new  OldClass();
    obj.show();
    obj.display();
  }
}
```
# SuppressWarnings Annotation
```
class OldClass{
  public void display(){
    System.out.println("Hello");
  }
  @Deprecated(since = "2.0",forRemoval = flse) 
  public void show(){
    System.out.println("Hii");
  }
}
public class DperecatedDemo{
  @SuppressWarnings("deprecation")
  public static void main(String ...args){
    OldClass obj = new  OldClass();
    obj.show();
    // obj.display();
  }
}
```
* ex2 
```
class OldClass{
  public void display(){
    System.out.println("Hello");
  }
  @Deprecated(since = "2.0",forRemoval = true) 
  public void show(){
    System.out.println("Hii");
  }
}
public class DperecatedDemo{
  @SuppressWarnings("removal")
  public static void main(String ...args){
    OldClass obj = new  OldClass();
    obj.show();
    // obj.display();
  }
}
```
# FunctionalInterface
```
@FunctionalInterface 
interface Calculator{
  int calculate(int a, int b);
}
public class FunctionalInterfaceDemo{
  public  static  void main(String args[]){
    Calculator addition = (a,b) -> a+b;
    int result = addition.calculate(12,32);
    System.out.println(result);
  }
}
```