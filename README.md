# Day-11-C++
C++ Single Inheritance
#include<iostream.h>
#include<conio.h>
 class Animal
 {
 public:
 void eat()
 {
 cout<<"Animal eat"<<endl;
 }
 };
 class Dog:public Animal
 {
 public:
 void bark()
 {
 cout<<"Dog is barking:"<<endl;
 }
 };
 void main()
 {
 Dog d1;
 d1.eat()
 d1.bark()
 getch();
 }
 
 
