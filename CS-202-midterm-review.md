# Midterm review

## Basics

What language are we using?

C++

### How to compile a C++ program from the terminal

```
g++ -std=c++17 -o program file.c++
```

* g++ is the compiler
* -std=c++17 sets the version of C++
* -o program sets the name of the output executable being created
* file.c++ file being compiled

### How to compile a C++ program from the terminal with more than one C++ file

```
g++ -std=c++17 -c fileA.c++   # Will create fileA.o, the binary representation of that C++ file
g++ -std=c++17 -c fileB.c++   # Will create fileB.o, the binary representation of that C++ file
g++ -std=c++17 -c fileC.c++   # Will create fileC.o, the binary representation of that C++ file
g++ -o program fileA.o fileB.o fileC.o  # Links the files together along with any needed system object files (for example, the code for <iostream>)
```

## Types

* int 1
* char '1'
* double 1.0 
* bool true
* std::string "1"
* std::vector

For each of these, you should know what it is and be able to describe it, and identify and provide examples of primitives


## Operations

* `+`
* `-`
* `*`
* `/`
* `%`  # Remainder after integer division 

Check if a number is even 
```c++
if (x % 2 == 0) {
  // number is even
} else {
  // number is odd
}
```

Check if number is odd
```c++
if (x % 2 != 0) {
  // number is odd
}
```


## Loops

### `for` loops

```c++
for (int j=0; j < 3000; j += 1) {

}
```

Print 100 through 1, but not 17

```c++
for (int j{100}; j > 0; j -= 1) {

   if (j == 17) {
     continue; // skips rest of loop body and restarts at next value
   }

   // rest of loop body
   cout << j << "\n";
}
```

### `while` loops

Read user input using while loop:

```c++
while (cin >> myInputVariable) {

}
```


A loop that runs forever, unless x = 12

```c++
while (x != 12) {

}
```

An infinite loop

```c++
while (true) {

   if (someCondition) {
     break; // exits the loop
   }

}
```


### `for`-each loops

```c++
for (auto entry : myVector) {

}
```

### Nested loops

```c++
int x{100};

for (int k{0}; k < 10; k += 2) {
   for (int j{17}; j > 10; j -= 1) {
      x += 1;
   }
}

cout << x << "\n";
```

## Functions and return

4 parts of every function

1. name
2. return type
3. parameter list (may be empty)
4. body

Write a function to check if a number is odd
```c++
bool isOdd(int x) {
   return x % 2 != 0;
}
```

Identify the four parts of the above function
1. isOdd
2. bool
3. (int x)
4. everything between the curly braces `{ return x % 2 != 0; }`


### Return

The `return` keyword means "give this value to whoever called this function"

```c++
int main() {
  auto result = isOdd(5);  // The value returned by isOdd is given back to main and stored in result 
}
```
### Return vs printing

What does printing a value do?

```c++
   cout << "Hello world\n"; // sends this string to the standard output stream
```

* Outputs that value to wherever you printed it, presumably the standard output stream of the terminal

Write a function that returns true if a number is greater than 17 and odd, or returns true if the number is 6

```c++
bool myCoolFunction(int x, std::ostream & out) {
   if (x > 17 and x % 2 != 0) {
      out << "This is the droid you were looking for\n";
      return true;
   } else if (x == 6) {
      out << "Six is the loveliest number\n";
      return true;
   } else {
      out << "I guess " << x << " isn't the number you were looking for\n";
      return false;
   }
}

void otherFunction() {
   auto result = myCoolFunction(101, std::cout);
   // result stores the value returned by myCoolFunction
}
```

## std::vector

Write code that reads integers from the user, stores them in a vector, then prints each item in reverse order

```c++
auto items = std::vector<int>{};
int item;

while (cin >> item) {
   
  items.push_back(item);

}

// Print in order
for (auto item : items) {
   cout << item << "\n";
}

// Print in normal order using a for loop
for (int j{0}; j < items.size(); j += 1) {
   cout << items.at(j) << "\n";
}

// Print in reverse order
// Think this through
```

## Include

```c++
#include <vector>
#include "foo.h"
```

## Headers

Explain why is it important to use #pragma once in headers?
```c++
# pragma once

// Some code here
```

## Object-oriented programming using C++ classes

* Write a class to represent a Person
  * Have private member variables representing first name, last name, middle initial, year of birth, and nickname
  * Write public getter methods for each variable
  * Write public setter method for nickname
  * Write a friend method so that Person can be printed to cout

```c++
class Person {
public:
  Person(std::string first, char middle, std::string last, int yearOfBirth, std::string nickname);

  std::string getFirst() const;

  void setNickname(std::string newNickname);

private:
  std::string first_name;
  char middle_initial;
  std::string last_name;
  int year;
  std::string nickname;
};


int main() {
   auto me = Person("Lane", 'O', "Schwartz", 1979, "Sugri");
   
   cout << me.getNickName() << "\n";
}
```


## Inheritance

```c++ 
class Animal {
  public:
  virtual int numLegs() const = 0;  // What does = 0 mean here?
};

int main() {
  auto bulwinkle = Animal(); // This will not compile. Why?
}
```

The `Animal` class is an *abstract base class*. It has no constructor, but even if it did, the numLegs function has no body.

* virtual means that a child class *may* implement this function
* `= 0` means that a child class *must* implement this function

```c++
class Moose : public Animal {
public:
  
  override int numLegs() const {
    return 4;
  }

};

int main() {

  auto bulwinkle = Moose();
}

```

Explain why I'm using the override keyword here.

## Constructors

```c++
class Moose : public Animal {

public:
  
/*
  Moose(std::string name) {
     this->name = name;     
     // Rewrite this to use a better C++ style for constructors
  }
*/
  Moose(std::string name)
  : name{name}
  {
  }

  override int numLegs() const {
    return 4;
  }

private:
  std::string name; // Member variable
};
```

* What is a member variable? 

A variable that is part of a class. Every instance of the class has one

* What is a member function? 

A function that is defined as part of the class


## string concatenation

Make result have 1000 copies of "You are Sooooooo annoying!!!!", separated by newlines, where those were provided as command line arguments.

```c++
std::string beAnnoying(std::string message, int numCopies)
{
  std::string result;

  for (int j{0}; j < numCopies; j += 1) {

     result += message;
     result += "\n";

  }

  return result;
}

int main(int argc, char** argv) {
  
   auto result = beAnnoying(argv[1], 1000);

   cout << result;
}

// $ ./myProgram "You are Sooooooo annoying!!!!"
```

## Member functions vs other functions

```c++
void doSomething(std::vector<int> & list) {

}


int main() {

 auto numbers = std::vector<int>{1, 2, 3, 10};

 numbers.size(); // size() is a member function

 doSomething(numbers); // not a member function

}
```


## Pass-by-value and pass-by-reference

What is the difference between these two functions
```c++
void doSomething(std::vector<int> & list) {

}

void doSomethingElse(std::vector<int> list) {

}

int main() {

  auto myVector = generateSomeTrulyGiganticList();

  doSomething(myVector);     // This uses the existing list
  
  doSomethingElse(myVector); // This makes a copy of the large list

}
```


## if vs else if

```c++
if (x % 2 == 0) {
  // do something
} else if (x > 10) {
  // do something else
}
```

vs

```c++
if (x % 2 == 0) {
  // do something
}

if (x > 10) {
  // do something else
}
```

## argv and argc

Write a program that prints out all user-provided arguments from argv

```c++
int main(int argc, char** argv) {

   // you should be able to do this

}
```