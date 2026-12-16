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