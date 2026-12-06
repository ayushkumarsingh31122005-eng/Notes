## Some Important Patterns for better understanding of Nested Loops 
```

import  java.lang.*;
import  java.util.*;

public  class patterns{


  public  static void Charcter_Patterns(int totRows){
    char ch = 'A'; 
    for(int i =1 ; i<= totRows; i++){
      for(int j = 1; j<=i; j++){
      System.out.print(ch);
      ch++;
     }
     System.out.println();
    }
  }
  public  static  void Inverted_Star_Patterns(int totRows){
    for(int i = 1; i<=totRows; i++){
      for(int j = totRows; j>=i; j--){
        System.out.print("*");
      }
      System.out.println();
    }
  }

  public static  void Star_Patterns(int totRows){
    for(int i = 1; i<=totRows; i++){
      for(int j= 1; j<=i; j++){
        System.out.print("*");
      }
      System.out.println();
    }
  }
  public  static void  hollo_Rectangle(int totRows ,int totCols){
    // outer loops 
    for(int i = 1; i<=totRows; i++){
      //inner loops 
      for(int j = 1; j<= totCols; j++){
        //condition for boundary cells - (i,j)
        if(i==1 || i==totRows || j==1||j==totCols){
          System.out.print(" *");
        }else{
          System.out.print("  ");
        }
      }
      System.out.println();
    }
  }
  
  public  static  void Inverted_Rotated_half_Pyramid(int totRows){
    for(int i = 1; i<=totRows; i++){
      //Inner loops for Empty Spaces 
      for(int j =1;j<=totRows-i;j++){
        System.out.print(" ");
      }
      // Inner loops for Stars 
      for(int k = 1; k<=i;k++){
        System.out.print("*");
      }
      System.out.println();
    }
  }
  
  public  static void Inverted_Rotated_half_Pyramid_WithNumbers(int totCols){
    for(int i = 1; i<=totCols; i++){
      for(int j = 1 ; j<=totCols-i+1; j++){
        System.out.print(j+" ");
      }
      System.out.println();
    }
  }
  
  public static void Number_Pyramid(int totRows){
    for(int i = 1; i<= totRows; i++){
      // Loops for Printing spcaces 
      for(int k = 1; k<totRows-i;k++){
        System.out.print(" ");
      }
      // Loops for printing Number 

      for(int j = 1; j<= i; j++){
        System.out.print(i+" ");
      }
      System.out.println();
    }
  }
  public static void PlainDromic_Pattern(int totRows){
    for(int i = 1; i<= totRows; i++){
      // inner loop for printing spaces 
      for(int j= 1; j<=totRows-i;j++){
         System.out.print(" ");
      }
      // Inner loops for Printing Numbers 
      // inner loop for printing descending  numbers 
      for(int k=i; k>=1;k--){
        System.out.print(k);
      }
      //Inner loop for Printing asscending Numbers 

      for(int x = 2; x<=i;x++){
        System.out.print(x);
      }
      System.out.println();
    }
  }
  
  public  static  void Dimond_Patter(int totRows){
    for(int i = 1; i<=totRows; i++){
      // inner loop1 for empty spaces 
      for(int j = 1; j<=(totRows-i); j++){
        System.out.print(" ");
      }
      // Inner loop 2 for stars 
      for(int j = 1; j<=((2*i)-1); j++){
        System.out.print("*");
      }
      System.out.println(); 
    }
    // second half 
    for(int i = totRows ; i>=1; i--){
      // inner loop1 for empty spaces 
      for(int j = 1; j<=(totRows-i); j++){
        System.out.print(" ");
      }
      // Inner loop 2 for stars 
      for(int j = 1; j<=((2*i)-1); j++){
        System.out.print("*");
      }
      System.out.println();
    }
  }
  
  public  static  void  Solid_Rhombus(int totRows){
    for(int i = 1;i<= totRows ; i++){
      // Inner loop for empty spaces 
      for(int j = 1; j<=totRows-i; j++){
        System.out.print(" ");
      }
      // Inner loop for stars 
      for(int j = 1; j<=totRows; j++){
        System.out.print("*");
      }
      System.out.println();
    }
  }
 public  static  void Hollow_Rhombus(int totRows){
  for(int i =1; i<=totRows; i++){
    // Space
    for(int j=1; j<=totRows-i; j++){
      System.out.print(" ");
    }
    // boundary stars 
    for(int j = 1; j<=totRows;j++){
      if(i == 1 || i==totRows || j==1 || j == totRows){
        System.out.print("*");
      }
      else{
        System.out.print(" ");
      }
    }
    System.out.println();
  }
 }
 
 public  static  void Butterfly_Pattern(int totRows){
  // 1st half
  for(int i = 1; i<=totRows; i++){
    // stars 
    for(int j = 1; j<=i; j++){
      System.out.print("*");
    }
    //spaces
    for(int j = 1; j<=(2*totRows)-(2*i);j++){
      System.out.print(" ");
    }
    //stars 
    for(int j = 1; j<=i; j++){
      System.out.print("*");
    }
    System.out.println();
  }
  //2nd half
  for(int i = totRows; i>=1; i--){
    // stars 
    for(int j = 1; j<=i; j++){
      System.out.print("*");
    }
    //spaces
    for(int j = 1; j<=(2*totRows)-(2*i);j++){
      System.out.print(" ");
    }
    //stars 
    for(int j = 1; j<=i; j++){
      System.out.print("*");
    }
    System.out.println();
  }
 }
 
 public  static  void  Zero_One_Triangle(int totRows){
  for(int i = 1; i<=totRows; i++){
    for(int j = 1; j<=i; j++){
     if((i+j)%2 == 0){
      System.out.print(1);
     }else if((i+j)%2 !=0){
      System.out.print(0);
     }
    }
    System.out.println();
  }
 }
 
 public  static  void Floyd_Triangle(int totRows){
  int n =1;
  for(int i = 1; i<=totRows; i++){
    for(int j = 1; j<=i; j++){
      System.out.print(n+" ");
      n++;
    }
    System.out.println();
  }
 }
 
 
 public static void main(String[] args) {
    // hollo_Rectangle(5, 4);
    // Inverted_Rotated_half_Pyramid(5);
    // Inverted_Rotated_half_Pyramid_WithNumbers(5);
    // Star_Patterns(5);
    // Inverted_Star_Patterns(5);
    // Charcter_Patterns(5);
    // Number_Pyramid(4);
    // PlainDromic_Pattern(8);
    // Dimond_Patter(10);
    // Solid_Rhombus(5);
    // Hollow_Rhombus(4);
    // Butterfly_Pattern(6);
    // Zero_One_Triangle(6);
    // Floyd_Triangle(5);
  }
}
```