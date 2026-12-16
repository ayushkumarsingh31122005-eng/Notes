# Finding Shortes Path 
```
public class Main {

   public static double ShortestPath(String str){
       int x = 0; // if E = +1, W = -1;
      int y =0 ; // if N = +1, S = -1;
      int initialX = x;
      int initialY = y;

      for(int i = 0 ;i<str.length();i++){
         switch (str.charAt(i)) {
            case 'N':
               y +=1;
               break;
            case 'S':
               y -= 1;
               break;
            case 'W':
               x -=1;
               break;
            case 'E':
               x +=1;
         
            default:
               break;
         }
      }
   double ShortestPath = Math.sqrt((Math.pow(x-initialX,2))+Math.pow(y-initialY, 2));
   return ShortestPath;
   }
   public static void main(String ... args){
      String str = "WNEENESENNN";
     
      System.out.println(ShortestPath(str));
   }
}
```