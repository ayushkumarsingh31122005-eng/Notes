# Exploring  Date, time  , calander and time zones in java
```
import  java.util.*;
public class DateDemo{
  public static  void main(String...args){
    GregorianCalendar gc = new GregorianCalendar();
    Date d = new Date();
    System.out.println(d);

    System.out.println(gc.get(Calendar.YEAR));
  }
}
```

# Exploring Date and Time API
```
import  java.util.*;
import  java.time.*;
import  java.time.temporal.*;
public class DateDemo{
  public static  void main(String...args){
    // Old Date class , which has been Deprecated ...
    // Date d = new  Date();
    // System.out.println(d);

    // New Date & Time AP
    // Accessing Local Time
   LocalTime t = LocalTime.now();
   System.out.println(t);

   // Trying to update Immutable Local Time 
   LocalTime t1 = t.minusHours(3);
   System.out.println(t1);

   // Exploring LocalDatetime
   LocalDateTime dt= LocalDateTime.now();
    System.out.println(dt);
  }
}
```