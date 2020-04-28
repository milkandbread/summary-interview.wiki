一、多态的概念      

      多态就是多种形态，C++的多态分为静态多态与动态多态。

静态多态就是重载，因为在编译期决议确定，所以称为静态多态。在编译时就可以确定函数地址。

动态多态就是通过继承重写基类的虚函数实现的多态，因为实在运行时决议确定，所以称为动态多态。运行时在虚函数表中寻找调用函数的地址。

     在基类的函数前加上virtual关键字，在派生类中重写该函数，运行时将会根据对象的实际类型来调用相应的函数。

如果对象类型是子类，就调用子类的函数；如果对象类型是父类，就调用父类的函数，（即指向父类调父类，指向子类调子类）此为多态的表现。

```
class Person   
{   
public :       
    virtual void BuyTickets()      
    {           
    cout<<" 买票"<< endl;     
    }  
protected :      
    string _name ;   // 姓名   
};  
  
class Student : public Person   
{   
public :  
     virtual void BuyTickets()  
     {           
     cout<<" 买票-半价 "<<endl ;  
     }  
protected :  
     int _num ;   //学号  
};  
  
//void Fun(Person* p)   
void Fun (Person& p)  
{  
     p.BuyTickets ();  
}  
  
void Test ()  
 {  
     Person p ;  
     Student s ;  
     Fun(p );  
     Fun(s );  
} 
```

二、多态的实现原理

1. 用virtual关键字申明的函数叫做虚函数，虚函数肯定是类的成员函数。

2. 存在虚函数的类都有一个一维的虚函数表叫做虚表。当类中声明虚函数时，编译器会在类中生成一个虚函数表。

3. 类的对象有一个指向虚表开始的虚指针。虚表是和类对应的，虚表指针是和对象对应的。

4. 虚函数表是一个存储类成员函数指针的数据结构。

5. 虚函数表是由编译器自动生成与维护的。

6. virtual成员函数会被编译器放入虚函数表中。

7. 当存在虚函数时，每个对象中都有一个指向虚函数的指针（C++编译器给父类对象，子类对象提前布局vptr指针），当进行test(parent *base)函数的时候，C++编译器不需要区分子类或者父类对象，只需要再base指针中，找到vptr指针即可）。

8. vptr一般作为类对象的第一个成员。







1 C++实现不能被继承的类的两种方法

（1） 基本的思想就是将构造函数和析构函数都声明为私有成员。但是仅仅这样做是不够的,因为声明为私有成员之后,不仅不能被继承,就连实例化自身的对象也不行了。

1>  这里就有两种方法实现真正的不可被继承的类
使用static关键字：
```
 #include<iostream>
  using  namespace std;

  class Base
  {
  public:
    static Base * Construct()
    {
      Base *p = new Base;
      return p;
    }
    static void Destruct(Base * p)
    {
      delete  p;
      p = NULL;
    }

  private:
    Base()
    {
        cout << "构造函数" << endl;
    }
    ~Base()
    {
        cout << "析构函数" << endl;
    }
  };

  int  main()
  {
    Base *p = Base::Construct();
    Base::Destruct(p);
    return 0;
  }
```
运行的结果是：
```
构造函数
析构函数
```
使用static关键字可以让我们不用实例化对象即可调用。这样达到的效果就是,构造函数和析构函数是在类中执行的。但是这个方法有一个缺陷就是只能在堆空间上分配,不能在栈空间上实例化对象。

使用虚继承：
```
#include <iostream>
using namespace std;

template <typename T>
class Base
{
    friend T;//关键之处
private:
    Base() {}
    ~Base() {}
};

class Derived : virtual public Base<Derived>//关键之处
{                
public:
    Derived() {}
    ~Derived() {}
};

class Test : public Derived
{
};

int  main()
{
    Derived* p = new Derived;  // 堆上分配
    Derived fs;               // 栈上分配
    //Test temp;  // 基类构造函数私有，不能被继承

    return 0;
}
```
&emsp;&emsp; 这种方法应该算是比较好的方法了,因为即可以在堆空间中分配也可以在栈空间中使用。  
&emsp;&emsp;这是利用了在虚继承中,虚基类是由最终的派生类初始化的,也就是说,最终派生类的构造函数调用了虚基类的构造函数。这点与普通继承不同,在普通继承中,派生类的构造函数只能调用直接基类的构造函数,而不能调用间接基类的。  
&emsp;&emsp;当本代码中,当我们把虚继承改成普通继承的话,会发现Derived类是可以被Test类继承的,原因就是这个。