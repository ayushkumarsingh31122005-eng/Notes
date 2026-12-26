# Q1.Create a Book class with private attributes for title, author, and price. Implement getters and setters, ensuring that the price cannot be set to a negative value.

```
class Book{
 private String title,author;
  private double price;

  // getter 
  public  String getTitle(){
    return title;
  }
  public  String getAuthor(){
    return author;
  }
  // setter 
  public  void setPrice(double x){
    if(x>0)this.price = x;
    else this.price = 0;
  }
  public  Book(String title,String author,double price){
    this.author = author;
    this.title = title;
    this.price = price;
  }
  public String toString(){
    return  "author is :"+this.author+"\n title is : "+this.title+"\n Price is : "+this.price;
  }
}
/**
 * AbstractExample
 */
public class AbstractExample {

  public  static void main(String args[]){
    Book b = new Book("Hidden ", "vishnu Gupta", 120);
    b.setPrice(-40);
    System.out.println(b);
  }
}
```
# Q2.  Design a Rectangle class with length and width attributes. Include methods to calculate and return the area and perimeter.
```
import  java.lang.*;
import  java.util.*;
class Rectangle {
 private double length, breadth;
 // constructors for the attributes..
 public  Rectangle(){
  this.length = 1; 
  this.breadth = 1; 
 }
 // parametrized constructors 
 public  Rectangle(double l , double b){
  this.length = l;
  this.breadth = b;
 }
 // Getter Method for the attributes...
 public  double getLength(){
  return  this.length;
 }
 public double getBreadth(){
  return  this.breadth;
 }
 //Setter Methods...
 public void setLength(double l){
  if(l>1){
    this.length = l;
  }else{
    this.length = 1;
  }
 }
 public  void setBreadth(double b){
  if(b>1){
    this.breadth = b; 
  }else{
    this.breadth  = 1;
  }
 }
 // Method for calculating area ...
 public  double area(){
  return length*breadth;
 }
 // Method for calculating perimeter ...
 public double perimeter(){
  return 2*(length+breadth);
 }
}

public class AbstractExample {

  public  static void main(String args []){

    Scanner sc = new Scanner(System.in);
    System.out.println("Enter the length and breadth of the Rectangle");
    double length, breadth; 
    length = sc.nextDouble();
    breadth = sc.nextDouble();
    Rectangle r = new Rectangle(length,breadth);
    System.out.println("The area is : "+r.area()+"\n The perimeter is : "+r.perimeter());
  }
}
```
# Q3. Create a BankAccount class with a private balance. Implement safe deposit(double amount) and withdraw(double amount) methods that validate inputs and prevent overdrafts.

```
import java.util.Scanner;

class BankAccount{
  private  double balance ; 
  // constructor for the attributes..
  public  BankAccount(double balance){
    this.balance = balance;
  }
  // getter for attributes...
  public  double getBalance(){
    return  this.balance;
  }
  // setter for the attributes...
  public void setBalance(double balance){
    if(balance>0){
      this.balance = balance;
    }else{
      System.out.println("invalid amount is trying to add..");
    }
  }
  // new balcance after deposite...
  public  double depositeBalance(double amount){
    if(amount <=0){
      System.out.print("Invalid deposite amount");
    }else{
      this.balance += amount;
      System.out.println("Successfully deposited..");
    }
    return  this.balance;
  }
  // withdral..
  public  double withdral(double amount){
    if(amount <=0){
      System.out.print("Invalid withdrawal amount !!");
    }
   else if(amount> this.balance){
      System.out.print("Insufficient Balance..");
    }else{
      this.balance = this.balance-amount;
    }
    return  this.balance;
  }
  // to string method for printing whole object..
  public  String toString(){
    return "The avilable balance is : "+this.balance;
  }
}

/**
 * AbstractExample
 */
public class AbstractExample {

  public  static  void main(String args []){
    Scanner sc = new Scanner(System.in);

    System.out.println("Enter your Balance");
    double balance = sc.nextDouble();
    
    BankAccount  details = new BankAccount(balance);

    System.out.println("Enter the amount YOu want to deposite");
    double deposite = sc.nextDouble();
    details.depositeBalance(deposite);

    System.out.println("Enter the Amount you want to Withdrawl..");
    double withdral = sc.nextDouble();
    details.withdral(withdral);

    System.out.println(details);
  }
}
```
# Q4. Create an Employee class with an id, name, and salary. Add a method raiseSalary(double percentage) that modifies the salary attribute.

```
import  java.util.*;
class Employee {
  private  String id, name ;
  private  double salary;

  // constructor 
  public  Employee(String id, String name , double salary){
    this.id = id;
    this.name = name;
    this.salary = salary; 
  }
  // Getter Method..
  public  String getId(){
    return  this.id;
  }
  public  String getName(){
    return this.name;
  }
  public double getSalary(){
    return  this.salary;
  }
  // Setter Methods...
  public  void setSalary(double salary){
    if(salary <=0){
      System.out.print("Invalid salary trying to set..");
    }else{
      this.salary = salary;
      System.out.println("Salary set successfully..!");
    }
  }
  // method for salary raised by ....
  public  void  raiseSalary (double percentage){
    this.salary =this.salary+ this.salary*(percentage/100);
    System.out.print("Update salary for "+ this.name +": "+ this.salary);
  }
}

public class AbstractExample {

  public  static void main(String args []){
    Scanner sc = new Scanner(System.in);
    Employee emp  = new Employee("1231Ayush", "Aysuh", 12121200);
    emp.raiseSalary(10);
    System.out.println("\n name : "+emp.getName());
    System.out.println("id : "+emp.getId());
    System.out.println("salary : "+emp.getSalary());
  }
}
```
# Q5. Create a Student class containing an array of numerical marks. Implement a method to calculate the average mark and another to return a pass or fail status string.
```
class Student{
    private int marks[] ;
    // constructor...
    public  Student(int marks[]){
        this.marks = marks;
        
    }
    // getAverage Marks...
    public  double getAverage(){
        int total = 0; 
        for(int i = 0 ; i<marks.length;i++){
            total = total+i;
        }
        return (double)total/marks.length;
    }
    // method for giving grade to students...
    public String grade(){
        int avg = (int)getAverage();
        if(avg>40){
            return "Pass";
        }else{
            return "fail";
        }
    }
}

/**
 * EmployeeDemo
 */
public class EmployeeDemo {

    public  static void main(String args[]){
        Student s = new Student(new int[]{56,76,45,90,87});
        System.out.println("Avg" + s.getAverage());
        System.out.println("Status " + s.grade());
    }
}
```
# Q6. Design a Car class with attributes make, model, and currentSpeed. Implement accelerate() and brake() methods that change the speed safely.

```
class car{
    private  String maker, model;
    private  int currentSpeed ; 

    // constrrctor...
    public car(String maker , String model, int currentSpeed){
        this.maker = maker;
        this.model = model;
        this.currentSpeed = currentSpeed; 

    }
    // getter methods for the attributes...
    public  String getMakerName(){
        return  maker;
    }
    public  String getModel(){
        return  model;
    }
    public  int getCurrentSpeed(){
        return currentSpeed;
    }
    public void acclerate(int x){
        currentSpeed += x;
        System.out.println("Speed increased to "+currentSpeed);
    }
    public void Break(int amount){
        if(currentSpeed - amount <0){
            currentSpeed = 0; 
            System.out.println("Speed cannot go below 0. Speed Set to 0");
        }else{
            currentSpeed -= amount; 
            System.out.println("Speed decreased to "+ currentSpeed);
        }
    }
    public  String toString(){
        return "Maker of car"+maker+"\n Model "+model+"\n"+ "\n current speed "+currentSpeed;
    }
}
public class EmployeeDemo {

    public  static void main(String args[]){
        car c = new car("Toyota", "Fortuner", 150);
        System.out.println(c);
        c.acclerate(20);
        c.Break(50);
       
    }
}


```
# Q7.  Create a Product class with productID, name, and quantityInStock. Implement methods to addStock(int quantity) and sellProduct(int quantity) while verifying stock availability.

```
class Inventory{
    private  String productName , productId ;
    private int  quantityInStock;

    // Constructor...
    Inventory(String productName , String productId , int quantityInStock){
        this.productId = productId;
        this.productName = productName;
        this.quantityInStock = quantityInStock;
    }
    // getter Method for all Attributes..
    public  String getProductName(){
        return  productName;

    }
    public String getProdutId(){
        return productId;
    }
    public int getQunatityInStock(){
        return quantityInStock;
    }
    public  void addStock(int quantityInStock){
      int newAddStock = this.quantityInStock+quantityInStock;
      System.out.println("New Stock : "+newAddStock);

    }

    public  void sellProduct(int selledProduct){
        int remainProduct = this.quantityInStock - selledProduct;
        System.out.println("Procduct Remained : "+ remainProduct);
    }

}
/**
 * EmployeeDemo
 */
public class EmployeeDemo {

    public  static void main(String args []){
        Inventory inv = new Inventory("Face_Wash", "facepack12", 105);
        inv.addStock(50);
        inv.sellProduct(100);
    }
}
```
# 8.  Create a Time class that stores hours, minutes, and seconds. Use setters to validate that inputs fall within correct time constraints, for example minutes and seconds must be between 0 and 59.
```
class Time{
  private  int hours, minutes, seconds;

  // Constructors...
  public  Time(int hr, int min, int sec){
    this.hours = hr;
    this.minutes = min;
    this.seconds = sec; 
  }
  // getter Methods for 
  public  int getHours(){
    return  this.hours;
  }
  public  int getMinutes(){
    return  this.minutes;
  }
  public int getSeconds(){
    return  this.seconds;
  }
  // setter Methods for.. the given Attributes...
  public  void setHours(int hr){
    if(hr>0 && hr<=12){
      this.hours = hr;
    }
    else{
      System.out.println("Invalid input.. for Hours..");
    }
  }
  public  void setMin(int min){
    if(min>0 && min<=59){
      this.hours = min;
    }
    else{
     System.out.println("Invalid input.. for Minutes");
    }
  }
  public  void setSecond(int sec){
    if(sec>0 && sec<=59){
      this.seconds = sec;
    }
    else{
      System.out.println("Invalid input.. for second");
    }
  }
  public  String toString(){
    return "Time is : Hours "+getHours()+"\n  Minutes : "+getMinutes()+ "\n Seconds"+getSeconds();
  }
   
}
public class Interface {

   public  static void main(String args []){
    Time t = new Time(10, 58, 54);
    System.out.println(t.toString());
   }
}
```
# Q9. : Create a Circle class with a radius attribute. Provide a default constructor that sets radius to 1.0, and a parameterized constructor. Use this.radius to resolve naming conflicts.
```
class Circle{
  private  float radius; 

  // default constructor...
   public  Circle (){
   this.radius = 1; 
   }
   // Parametrized constructor...
   public  Circle(float r){
    this.radius = r; 
   }
   // Getter method 
   public  float getRadius(){
     return  radius;
   }
   // Setter method ...
   public void setRadius(float r){
     this.radius = r; 
   }
   // calculating area 
   public  void area(){
    double area = Math.PI*radius*radius;
    System.out.println("The area of the given circle is : "+area);
   }
}

public class Interface {

   public  static void main(String args[]){
    Circle c = new Circle(5.4f);
     c.area();
   }
}
```
# Q10.  Create a Patient class with name, age, and illness. Write three overloaded constructors and use this(...) to chain them so default values are assigned if some data is missing.
```
class Patient{
  private  String name, illness;
  private  int age; 
  // three default constructor...
  public  Patient(String name , String illness, int age){
    this.age = age; 
    this.name = name ; 
    this.illness = illness; 
  }
  public  Patient(String name){
    this(name,"not specified",0);
  }
  public Patient(){
    age = 40 ; 
    name = "Ayush"; 
    illness = "Nothing";
  }
  // getter Method...
  public int getAge(){
    return  age;
  }
  public  String getName(){
    return  name; 
  }
  public  String getIllness(){
    return  illness;
  }
  //to string method...
  public  String toString(){
    return  "Name : "+getName()+"\n Age : "+getAge()+"\n Illness : "+getIllness();
  }
}

public class Interface {

   public  static void main(String args []){
    Patient p1 = new Patient("Ayush","Fever" , 18);
    System.out.println(p1.toString());
   }
}
```
# Q12 Problem Statement: Design a ComplexNumber class with real and imaginary parts. Use a constructor to initialize them, and create a method that accepts another ComplexNumber object to add them together.
```
class complexNumber{
  private  double real;
  private  double imaginery;

  // constructor
   public  complexNumber(double real, double imaginery){
      this.real = real;
      this.imaginery = imaginery;
  }
  // 
  public  complexNumber add(complexNumber ohters){
    double newReal = this.real+ohters.real;
    double newImaginery = this.imaginery+ohters.imaginery;

    return  new complexNumber(newReal, newImaginery);
  }
  public  void disp(){
    System.out.println((int)real+" + "+(int)imaginery+"i");
  }
}

public class rev1 {

  public  static  void main(String args[]){
    complexNumber c = new complexNumber(5,10);
    complexNumber c2 = new complexNumber(2,3);
    complexNumber sum = c.add(c2);
    System.out.print("Sum ");
    sum.disp();

  }
}
```
# Q13. Problem Statement: Create a Smartphone class. Use the this keyword to return the current object instance from your setter methods, allowing you to chain calls like myPhone.setBrand("X").setRAM(8);
```
class SmartPhone{
  private  String brand; 
  private  int ram ; 
  private  int storage; 

  public  SmartPhone setBrand(String brand){
    this.brand = brand; 
    return  this ;
  }

  public  SmartPhone setRam(int ram){
    this.ram = ram;
    return  this;
  }
  
  public  SmartPhone setStorage(int storage){
    this.storage = storage;
    return  this;
  }

  public void disp(){
    System.out.println("Brand Name : "+this.brand+"\n Ram : "+this.ram+"\n Storage : "+this.storage);
  }
}

public class rev1 {

  public static  void main(String ... args){
    SmartPhone newphone = new SmartPhone();
    newphone.setBrand("Samsung ");
    newphone.setRam(16);
    newphone.setStorage(256);
    newphone.disp();
  }
}
```
# Problem Statement: Create a Flight class where the constructor automatically generates a unique, sequential tracking ID string for every flight instance created.
```
class Flight{
   private  static int count = 0 ; 
   private String trackingId;

   public  Flight(){
    count++;
    this.trackingId = "FL-"+count;
   }

   public String getTrackingId(){
    return  trackingId;
   }
}

public class Main{
   public  static  void  main(String ... args){
      Flight f1 = new Flight();
      Flight f2 = new Flight();
      Flight f3 = new Flight();

      System.out.println("Tracking ID : "+f1.getTrackingId());
      System.out.println("Tracking ID : "+f2.getTrackingId());
      System.out.println("Tracking ID : "+f3.getTrackingId());
   }
}
```
# Q15 Create a base class Vehicle with attributes brand and year. Create a subclass Bike that adds a handlebarType attribute. Use super() to initialize the parent attributes.
```
class Vehicle {
     String brand;
   long year;


   // Consturctor 
   public  Vehicle(String brand,long year){
       this.brand = brand;
       this.year = year;
   }
   // 
}

class bike extends  Vehicle{
   public bike(String brand , long year){
      super(brand, year);
   }

   public  void disp(){
      System.out.println("Brand : "+brand+"\n Year : "+year);
   }
}

/**
 * Main
 */
public class Main {

   public  static void main(String...args){
      bike b = new bike("Honda ", 2023);
      b.disp();
   }
}
```
# Q 2. Employee Types and Inheritance
 ## Create a base class Employee containing employee ID, name, and base salary. Derive Developer and Manager from it. Each subclass should add one relevant field and override a method that calculates monthly pay. Use constructors and super to initialize inherited state. Store objects of both subclasses in an Employee[] and print their details and calculated pay.


 
```


abstract class Employee{
  private  String empId;
   private String  name ; 
  
   public Employee(String empId,String name){
    this.empId = empId;
    this.name = name;
   }
   public String getId(){return empId;}
   public  String getName(){return  name;}
  abstract public double calculateMonthlySalary();
}

class fullTimeEmp extends  Employee{

  private  double monthlySalary;
  public fullTimeEmp(String empId,String name,double monthlySalary){
    super(empId, name);
    this.monthlySalary = monthlySalary;
  }
  @Override 
    public double calculateMonthlySalary(){
      return  monthlySalary;
  }
}

class partTimeEmp extends  Employee{
  private  int hours;
  private double hourlySalary;

  public partTimeEmp(String empId,String name , int hours, double hourlySalary){
    super(empId, name);
    this.hourlySalary = hourlySalary;
    this.hours = hours;
  }

  @Override 
  public  double calculateMonthlySalary(){
    return  hourlySalary*hours;
  }
}

public class oops {
  public static void main(String[] args) {
    Employee[] employees = {
      new fullTimeEmp("A01", "Ayush", 10101011110.0),
      new partTimeEmp("A02", "Bob", 05, 200),
      new fullTimeEmp("A03", "Steve", 10000000.0)
    };

    for(Employee employee: employees){
      System.out.println("Emp-Id :"+employee.getId());
      System.out.println("Emp Nmae : "+employee.getName());
      System.out.println("Monthly Salary : "+employee.calculateMonthlySalary());
      System.out.println();
    }
  }
}
```
# 3. Shape Calculator Using Abstraction
##  Design an abstract class Shape with a constructor for a color field, an abstract method area(), and a concrete method that displays the color. Implement Circle and Rectangle as subclasses. Each subclass must provide its  own area calculation. Write a driver that stores different shapes in a Shape[] and displays each shape's color and  area.
 
 ```
 abstract class Shape{
  private String color ; 

   public  Shape(String color){
    this.color = color;
   }
   public String getColor(){return  this.color;}
   abstract public  double area();
}

class Circle extends  Shape{
  float rad;
  public Circle(String color,float rad){
    super(color);
    this.rad = rad;
  }
  @Override 
  public double area(){
    return  Math.PI*Math.pow(rad, 2);
  }
}

class Rectangle extends Shape{
   int l, b;
   public  Rectangle(String color, int l , int b){
    super(color);
    this.l = l ;
    this.b = b; 
   }
   @Override 
   public  double area(){
    return  l*b;
   }
}

public class oops {

  public static  void main(String ... args ){
    Shape shape[] = {
       new Circle("red", 5), 
       new Rectangle("Yellow", 4, 2)
    };

    for(Shape shp: shape){
      System.out.println(shp.getColor());
      System.out.println(shp.area());
      System.out.println();
    }
  }
}
 ```
 
 # 4. Payment System Using Interfaces
## Create an interface PaymentMethod with methods to pay an amount and print a transaction receipt. Implement it using UPIPayment and CardPayment. Each implementation should maintain its own payment-specific information privately. In the driver, use a PaymentMethod reference to process both payment types without writing separate processing logic for each class.



```
interface PaymentMethod{

  abstract public double payAmount();
  abstract public  String trasitionRecipt();
}

class UPIPayment implements  PaymentMethod{
  double amount; 
  String UpiNum;
  public  UPIPayment(double amount,String UpiNum ){
    this.amount = amount ; 
    this.UpiNum = UpiNum; 
  }
@ Override 
public  double payAmount(){
  return amount;
}
@Override 
public String trasitionRecipt(){
 return  payAmount()+" Has Been Paid Using UPI :"+ UpiNum;
}

}

class CardPayment implements  PaymentMethod{
  double amount ; 
  long cardNum ; 
  public CardPayment(double amount, long cardNum){
    this.amount = amount ; 
    this.cardNum = cardNum;
  }
  @Override
  public  double payAmount(){
    return  amount;
  }
  @Override 
  public String trasitionRecipt(){
    return  payAmount()+" Has benn payed using Card Num : "+cardNum;
  }
}

public class oops {

  public static  void main(String ... args){
    PaymentMethod paymenttype[] = {
      new CardPayment(50000.25, 123456789),
      new  UPIPayment(52588.52, "9155858@ybl")
    };
    for(PaymentMethod met:paymenttype){
      System.out.println(met.trasitionRecipt());
      System.out.println();
    }
  }
}
```
# 5. Smart Device: Multiple Interfaces
 ## Create two interfaces: Camera with a method to take a photo, and MusicPlayer with methods to play and stop music. Create a SmartPhone class that implements both interfaces. Add private fields for the phone model and current volume, with public methods to update volume safely. Demonstrate all interface methods through a SmartPhone object.
 

```
interface Camer{
 default void takePhoto(){
   System.out.println("Capturing Photo");
  }
}

interface MusicPlayer{
  default void playMusic(){
    System.out.println("Music is Played !");
  }
  default void stopMusic(){
    System.out.println("Music is Stoped !");
  }
}

class SmartPhone implements  Camer,MusicPlayer{
private  long phoneModel; 
private  int volume; 

public void setVolume(int vol){
  this.volume = vol;
  System.out.println("Volume set to " +this.volume);
}

}

public class oops {

  public static  void main(String ... args){
    SmartPhone smp = new SmartPhone();
    smp.takePhoto();
    smp.playMusic();
    smp.stopMusic();
    smp.setVolume(50);
  }
}
```
# 6. Library Members and Overloaded Methods
## Create a LibraryMember class with private member details and a constructor. Add overloaded methods named borrowBook: one accepts a book title, while another accepts a book title and number of days. Create a StudentMember subclass that overrides a method for calculating the maximum borrowing period. Demonstrate both overloading and overriding in the driver program.



```
class LibraryMember {
  private String id;
  private  String name; 
  

  public  LibraryMember(String id, String name ){
    this.id = id ; 
    this.name  =  name ; 
  }
 public String getId(){return  id;}
 public String getNmae(){return  name;}

  public void  borrowBook(String BookTitle){
  System.out.println(name + " Borrowed : "+BookTitle);
  }
  public  void borrowBook(String BookTitle, int days){
    System.out.println(name +"Borrowed : "+BookTitle +days+"days");
  }

  public int getMaxBorrowDays(){
    return  14;
  }
}

class StudentMember extends LibraryMember{
 StudentMember(String  id,String name){
  super(name, name);
 }
 @Override 
 public  int getMaxBorrowDays(){
  return  7;
 }
}

public class oops {

  public static void main(String[] args) {
    
    LibraryMember m1 = new LibraryMember("A01", "Rahul");
    StudentMember s1  = new StudentMember("A02", "Ayush");
      m1.borrowBook("Clean Code");
        
 m1.borrowBook("Effective Java", 10);

        s1.borrowBook("Head First Java");
        
 s1.borrowBook("DSA", 14);

        System.out.println("Rahul max days: " + m1.getMaxBorrowDays());
        System.out.println("Asha max days: " + s1.getMaxBorrowDays());
  }
}
```
# . Notification Service (IMPORTANT)

## Create an interface Notifier with a method sendNotification. Implement it in EmailNotifier and SMSNotifier. Create a User class that stores its contact details privately and receives a Notifier through a constructor. The User should send a notification without depending on the concrete notifier class. Test the User with both implementations.


```
interface Notifier {
  void setNotification(String message, String contact);
}

class EmailNotifier implements  Notifier{
  @Override
  public  void setNotification(String message, String contact){
    System.out.println("Sending  Email to "+contact +": "+message);
  }
}

class SMSNotifier implements  Notifier{
 @Override
  public void setNotification(String messege , String contact){
    System.out.println("Sending SMS to "+contact +" : "+messege);
  }
}

class User{
  private  String name;
  private  String contactDetail; 
  private  Notifier notifier;
  
   public  User(String name, String contactDetail, Notifier notifier){
    this.name  = name ; 
    this.contactDetail = contactDetail ; 
    this.notifier = notifier;
   }

   public  void notifyUser(String message){
    System.out.println("Alerting "+this.name+"...");
    this.notifier.setNotification(message, this.contactDetail);
   }
}

public class oops {

  public  static  void main(String ... args){
    Notifier emailservice = new EmailNotifier();
    Notifier smsService = new SMSNotifier();

    User u1 = new User("Ayush", "+1547825", smsService);
    u1.notifyUser("your Order has Shiped");
    System.out.println();
    User u2 = new User("Prince", "ayush@9879gmail.com", emailservice);
    u2.notifyUser("Order delivered !");
  }
}
```
# 8. Vehicle Rental Design
## Create an abstract class Vehicle with common private fields, a constructor, a concrete method to display vehicle information, and an abstract method to calculate rental cost. Derive Car and Bike, each with its own pricing rule. Add an interface Insurable with a method to calculate insurance, and implement it only in the vehicle type(s) that support insurance. Demonstrate the design using superclass and interface references.

```
abstract class Vehicle{
  private  String color ; 
  private  int wheel ; 

  public  Vehicle(String color , int wheel){
    this.color = color; 
    this.wheel = wheel;
  }

  public  String  getCololr(){
    return color;
  }
  public  int getWheel(){
    return  wheel;
  }

  public  abstract double calculateRent();
  public  String toString(){
    return  " Color : "+color+"\n Wheels : "+wheel;
  }
}

class Car extends Vehicle implements  Insurable{
 int hours; 
 int perHourCost;

 public Car(String color ,int wheel , int hours , int perHourCost){
  super(color, wheel);
  this.hours = hours; 
  this.perHourCost  =perHourCost; 
 }

 @Override 
 public  double calculateRent(){
  return  hours*perHourCost;
 }
 @Override 
 public  double calculateInsurance(){
  return 10000;
 }
}

class Bike extends Vehicle implements  Insurable{
 int hours; 
 int perHourCost;

 public Bike(String color ,int wheel , int hours , int perHourCost){
  super(color, wheel);
  this.hours = hours; 
  this.perHourCost  =perHourCost; 
 }

 @Override 
 public  double calculateRent(){
  return  hours*perHourCost;
 }
 @Override 
 public double calculateInsurance(){
  return 5000.2;
 }
}

interface Insurable{
  double calculateInsurance();
}

public class oops{
  public  static  void main(String args[]){
    Vehicle B = new Bike("Fantom Black", 02, 5, 0500);
    Vehicle c = new Car("red", 4, 7, 800);
   Insurable bikeInsurance = (Insurable)B;
   Insurable carInsurable = (Insurable)c;
  }
}
```
# 9. Online Course Platform
## Create a base class Course with private course ID, title, and fee. Derive RecordedCourse and LiveCourse. Override a method to calculate the final fee; for example, a live course may include a session charge. Add an interface CertificateEligible with a method to issue a certificate, and implement it in the appropriate subclass. Use a collection or array of Course references to display course details and fees.

```
class Course{
  private  String courseId,title;
    double fee; 
   
  public  Course(String courseId , String title ){
    this.courseId  = courseId; 
    this.title = title ; 
     
  }

  public  String getCourseId(){
    return  this.courseId;
  }
  public  String getTitle(){
    return  this.title;
  }
  public  double getfee(){
    return  this.fee;
  }

 
  public double calculateFee(){
     return  fee;
  }
}

class RecordedCourse extends  Course implements  CertificateEligible{
  int lecture ; 
  double charge ; 
  public  RecordedCourse(String courseId, String title,  int lecture, double charge ){
    super(courseId, title);
    this.lecture = lecture;
    this.charge = charge ; 
    
  }
  @Override 
  public  double calculateFee(){
    
    return  fee =  lecture *charge;
  }
  @Override 
  public boolean isEligible(){
    return  true;
  }
}

class LiveCourse extends  Course implements  CertificateEligible{
  int session ; 
  double charge ; 
  public  LiveCourse(String courseId, String title,  int session, double charge){
    super(courseId, title);
    this.session = session;
    this.charge = charge;
  }
  @Override 
  public  double calculateFee(){
    return fee =  session *charge;
  }
  @Override 
  public  boolean isEligible(){
    return  true;
  }
}

interface CertificateEligible {
   boolean isEligible();
}


public class oops {

  public  static  void main(String ... args){
    
   

   Course c[] = {
    new  LiveCourse("A01", "Mental Maths", 4, 500),
     new RecordedCourse("A02", "Science", 11, 50)
   };

    for(Course C:c){

      System.out.println("COurse : "+C.getTitle());
      System.out.println("Fee : "+C.calculateFee());
      CertificateEligible certificate = (CertificateEligible)C;
      System.out.println("Eligible for Certification : "+certificate.isEligible());
      System.out.println();
      
    }
  }
}
```


