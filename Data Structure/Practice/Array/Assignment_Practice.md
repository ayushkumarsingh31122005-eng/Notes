# First Part 
 ## Q1.  Given an integer array nums , return true if any value appears at least twice in the array , and return false if every element is distinct.
 * sol.
 * :Brute Force Approach for (TC = O(n^2));
 ```
 public class Main {

   public  static  boolean isElTwice(int arr[]){
      
      for(int i = 0 ;i<arr.length-1;i++){
            for(int j = 0 ; j<arr.length;j++){
               if(arr[i]== arr[j])return  true;
              
            }
      }
      return  false;
   }
    public static  void main (String ... args  ){
      int arr[] = {1,2,3,1};
      System.out.println(isElTwice(arr));
    }
}
 ```
 * Second Approach Using HashSet For(TC =O(n));
 ```
 import  java.util.*;
public class Main {

   public  static  boolean isElTwice(int arr[]){
    
      HashSet<Integer> set = new HashSet<>();
    
      for(int i = 0 ; i<arr.length;i++){
         if(set.contains(arr[i])){
            return true;
         }else{
            set.add(arr[i]);
         }
      }
      return  false;
   }
    public static  void main (String ... args  ){
      int arr[] = {1,2,3,1};
      System.out.println(isElTwice(arr));
    }
}
 ```
 ## Q2. 
 ## Q3. you are given an array prices where prices[i] is the price of a given stock on the i^th day 
 * Return the maximum profit you can achieve from this transaction . If you cannot achieve any profit return 0;
 * sol.
 ```
 /**
 * Main
 */
public class Main {

   public static double maxProfit(int stockPrices[]){

      int buyPrice = Integer.MAX_VALUE; 
      int sellPrice = Integer.MIN_VALUE ; 
      int profit = 0;
      for(int i = 1 ; i<stockPrices.length;i++){
         if(buyPrice>= stockPrices[i]) buyPrice = stockPrices[i];
         if(sellPrice<stockPrices[i]) sellPrice = stockPrices[i];

      }
      if(sellPrice>buyPrice){
         profit  =sellPrice-buyPrice;
      }else{
         return  0 ;
      }
      return profit;
   }
   public  static  void main(String...args){
      int stockPrices[] = {7,1,5,3,6,4,8};
       System.out.println(maxProfit(stockPrices));
   }
}
 ```
 ## RainWater Trapped Problem 
 ```
 /**
 * Main
 */
public class Main {

  public  static  double volumeOfWaterTrapped(int height[]){
    // Finding the Left Maximum 
    int LeftMax[] = new int[height.length];
    LeftMax[0] = height[0];
    for(int i = 1; i<height.length; i++){
      LeftMax[i] = Math.max(height[i], LeftMax[i-1]);
    }

    // Finding Right Max 
    int RightMax [] = new int[height.length];
    RightMax[height.length-1] = height[height.length-1];
    for(int i = height.length-2; i>=0;i--){
      RightMax[i] = Math.max(height[i],RightMax[i+1]);
    }

    // Finding trapped water 
    int waterLevel = 0; 
    int volumeOfWater=0;
    for(int i = 0 ; i<height.length;i++){
      waterLevel = Math.min(RightMax[i],LeftMax[i]);
      volumeOfWater += (waterLevel-height[i])*1;
    }
    return  volumeOfWater;
  }
   public  static  void main(String...args){
      int height[] = {0,1,0,2,1,0,1,3,2,1,2,1};
      System.out.println(volumeOfWaterTrapped(height));
   }
}
 ```
# Second Part 
```
public class Main {

   public static int noOfEl(int arr[][],int k){
      int count = 0;
      for(int i =0 ;i<=arr.length-1;i++){
         for(int j = 0 ; j<arr[i].length;j++){
            if(arr[i][j] == k){
               count++;
            }
         }
      }
      return  count;
   }
  
   public static  int sumOfSecondRowOfMatrix(int arr[][]){
      int sum = 0 ;
      for(int i = 0 ; i<arr.length;i++){
         for(int j = 0; j<arr[i].length;j++){
            if(i==1){
               sum += arr[i][j];
            }
         }
      }
      return sum;
   }
  public static int [][] transposeOfMatrix(int arr [][]){
   int newMatrix [][] = new int[arr[0].length][arr.length] ;

   for(int i = 0 ; i<arr.length;i++){
      for(int j =0 ; j<arr[i].length;j++){
         newMatrix[j][i]= arr[i][j];
      }
   }
   return newMatrix;
  }
   public static void main(String...args){
      int arr[][] = {
         {4,7,8},
         
         {2,2,3}
      };

   //   System.out.println( noOfEl(arr, 7));
   //   System.out.println(sumOfSecondRowOfMatrix(arr));
     int arrN [][] = transposeOfMatrix(arr);
     for(int i =0 ;i<arrN.length;i++){
      for(int j =  0; j<arrN[0].length;j++){
         System.out.print(arrN[i][j]+" ");
      }
      System.out.println();
     }
   }
}
```
