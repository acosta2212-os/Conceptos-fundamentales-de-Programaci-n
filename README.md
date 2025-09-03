# Conceptos-fundamentales-de-Programaci-n
Problema propuesto Escenario 1- ejercicio #1

   student: Daniela Acosta Castellanos
   
public class EvenorOdd {
 
    public static void main(string[]args){
        scanner scanner = new scanner(System.in);


   //Input: integer number
   int number = scanner.nextInt();


   // Array with results, index 0 = even, index 1 = odd
    String[] Result = {"even", "odd"};

    //Output: use modulo to select the correct word
    System.out.printl(result[Math.abs(number % 2)]);

    scanner.close();
