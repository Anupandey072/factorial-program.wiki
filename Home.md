using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.WriteLine ("Try programiz.pro");
        Console.WriteLine("Enter any number");
        int a=Int32.Parse(Console.ReadLine());
        int f=1;
        for(int i=a;i>=1;i--){
            f=f*i;
        }
        Console.WriteLine("Factorial = " +f);
    }
}
