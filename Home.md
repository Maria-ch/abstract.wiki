# Maria Ashraf  Roll no 10


## interface code

public interface Animal{
    
   public void eat();
  
   public void travel();

}


public class Mammal implements Animal{
    
    @Override
    
   public void eat(){
       
     System.out.println("Mammal eats");
  
 }

     @Override
   public void travel() {
      
     System.out.println("Mammal travels");
   
} 

   public int noOfLegs(){
      

return 0;
   
}

   public static void main(String args[]){
    
 Mammal  m = new Mammal ();
      
    m.eat();
      
    m.travel();
   }
} 
## abstract
abstract class shape {

 abstract void display();

}

class Circle extends shape{

  @Override

   void display(){

          System.out.println("You are using circle class");

   }

}


class Rectangle extends shape

{

   @Override

   void display()

   {

          System.out.println("You are using rectangle class");

   }

}

class abstractclass{

public static void main(String args[]) {

      Circle obj = new Circle();

           obj.display();

      Rectangle obj1 = new Rectangle();

            obj1.display();

        }
}