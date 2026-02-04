# java-method-overloading-demo


import java .io.*;
class Area
{
void ar(double r)
{
   System.out.println("the area of circle is"+3.14*r*r);
}
void ar(int l,int b)
{
   System.out.println("the area of rectangle is "+l*b);
}
void ar(double b,double h)
{
   System.out.println("the area of triangle is"+0.5*b*h);
}
public static void main(String args[])
{
   Area a=new Area();
      a.ar(5.2);
   a.ar(5,6);
   a.ar(2.3,2.5);}}
