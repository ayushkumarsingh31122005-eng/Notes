# 1. Build a Car with an Engine (Member Inner Class)
## Create `Car` with a private `modelName` and a non-static inner class  `Engine`. Add `startEngine()` to print the car model. Add `getEngine()` in `Car` that returns an `Engine`. In `main`, create the engine both directly through a `Car` object and through
`getEngine()`.
```

// import car.Engine;

class car{

  private  String modelName;

  public  car(String modelName){
    this.modelName = modelName;
  }
  class Engine{
    void startEngine(){
      System.out.println("Engine is starting with Inner class for car "+modelName);
    }
   }
    Engine getEngine(){
    return new Engine();
   }
}

public class Array {

  public static  void main(String...args){
    car myCar = new car("Fortuner 2025");
    car.Engine engine =  myCar.new Engine();
    engine.startEngine();
    myCar.getEngine().startEngine();
  }
}
```