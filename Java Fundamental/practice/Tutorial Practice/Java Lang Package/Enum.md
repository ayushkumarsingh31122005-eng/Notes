## Declaring Enum as Data Type
```

enum Dept{
  CS,IT,CIVIL,ECE
}

public class JavaLangpackage {
  public static void main(String[] args) {
    Dept d = Dept.CIVIL;
    Dept List[] = Dept.values();
    for(Dept x: List){
      System.out.println(x);
    }
  }
}

```
## Playing with Switch cases in this context 
```

enum Dept{
  CS,IT,CIVIL,ECE
}

public class JavaLangpackage {
  public static void main(String[] args) {
    Dept d = Dept.CIVIL;
   // Writing some Switch Cases for the Enum DataType 
   switch (d) {
    case CS: System.out.println("Head : JOne DOe \n Block : A");
    break;
    case CIVIL : System.out.println("Head : John Smith \n Block : B");
    break;
    case IT: System.out.println("HEad : Mr.Frankline \n Block :C");
    break;
    case ECE : System.out.println("Head : Mrs.SIngh \nBlock : D");
   }
   
  }
}

```

## Declaring Constructor in the Enum 
```

enum Dept{
  CS,IT,CIVIL,ECE;
  private  Dept(){
    System.out.println(this.name());
  }
}

public class JavaLangpackage {
  public static void main(String[] args) {
    Dept d = Dept.CIVIL;
   // the constructor of the ENUM is called autometically , when the Enum is loaded .. for every identifier it is called .. and this constructor could be  default or private 
   
  }
}

```
### Using Enum is using as class 
```
// using ENUM as Class

enum Dept{
  CS("John","Block A"),IT("Smit","Block"),CIVIL("Srinivas","Block C"),ECE("Dave","Block D");
  String head; 
  String Location; 
  private Dept(String head , String loc){
    this.head=head;
    this.Location = loc; 
  }
  public String getHeadName(){
    return  head;
  }
  public String GetLocation(){
    return  Location;
  }
}

public class EnumDemo{
  public  static void main(String ... args){
    Dept d = Dept.ECE;
    System.out.println(d.getHeadName());
    System.out.println(d.GetLocation());
  }
}

```
