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
   public void travel(){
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
