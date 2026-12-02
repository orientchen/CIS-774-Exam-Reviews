# CIS 774 Programming Paradigms

## Midterm Exam Review and Question List

This document provides a review and question list for the CIS 774 midterm exam.

**Note:** This document is intended as a review guide for the midterm exam. The questions below are examples of the types of questions that may appear on the exam. **The actual exam questions may be different and will not necessarily be identical to the questions in this review list.** Students should review the relevant lecture materials, labs, and quizzes in preparation for the exam.


### Part I - Multiple Choice and True/False Questions

The first part of the midterm exam will consist of multiple-choice and True/False questions selected or adapted from the quizzes completed during the course.

### Part II - Problem-Solving Questions

The second part of the midterm exam will consist of problem-solving questions based on the lectures and labs. These questions may ask students to trace program execution, determine output, complete or write code, identify and correct errors, apply object-oriented programming concepts, derive results from logic-programming facts and rules, and analyze programming-language concepts.

The following questions provide examples of the types of problem-solving questions that may appear in Part II.

------------------------------------------------------------------------

## 1. C++ - Pass by Value and Pass by Reference

Consider the following C++ program:

``` cpp
void change1(int x) {
    x = x + 5;
}

void change2(int& x) {
    x = x + 5;
}

int main() {
    int n = 10;
    change1(n);
    cout << n << endl;

    change2(n);
    cout << n << endl;
}
```

**Questions**

1.  Write the two values printed by this program.
2.  Briefly explain why the two function calls affect `n` differently.


------------------------------------------------------------------------

## 2. C++ - Runtime Polymorphism

Consider the following classes:

``` cpp
class Animal {
public:
    virtual void speak() const {
        cout << "Animal" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() const override {
        cout << "Dog" << endl;
    }
};
```

The following statements are executed:

``` cpp
Animal* p = new Dog();
p->speak();
```

**Questions**

1.  What is printed?
2.  Explain why this version of `speak()` is selected.
3.  What could change if `virtual` were removed from `Animal::speak()`?


------------------------------------------------------------------------

## 3. C++ - Complete a Derived Class

Consider the following base class:

``` cpp
class Employee {
protected:
    string name;

public:
    Employee(string n) : name(n) {}

    virtual void work() const {
        cout << name << " is working." << endl;
    }
};
```

Complete the following class so that:

-   `Professor` publicly inherits from `Employee`.
-   Its constructor initializes `name` through the base-class
    constructor.
-   It overrides `work()`.
-   Calling `work()` for a professor named `Chen` prints
    `Chen is teaching.`

``` cpp
class Professor __________________ {

public:
    Professor(string n) __________________________ {}

    ______________________________________________ {
        cout << name << " is teaching." << endl;
    }
};
```


------------------------------------------------------------------------

## 4. Python - Inheritance and Polymorphism

Complete the missing code so that the program produces the output shown
below.

``` python
class Vehicle:
    def move(self):
        print("Vehicle moves")

class Car(________):
    def ________(self):
        print("Car drives")

class Boat(________):
    def ________(self):
        print("Boat sails")

vehicles = [Car(), Boat()]

for v in vehicles:
    __________
```

Expected output:

``` text
Car drives
Boat sails
```

**Questions**

1.  Complete the missing code.
2.  What object-oriented programming concept is demonstrated by the
    loop?


------------------------------------------------------------------------

## 5. Python - Encapsulation and Name Mangling

Consider the following program:

``` python
class Account:
    def __init__(self, balance):
        self.__balance = balance

account = Account(500)
print(account.__balance)
```

**Questions**

1.  The last statement produces an error. Explain why.
2.  Give one way to access the value based on Python's name-mangling
    rule.


------------------------------------------------------------------------

## 6. Python - Predict Output and Explain Operator Polymorphism

Consider the following Python statements:

``` python
print(4 + 3)
print("CIS" + "774")
print([1, 2] + [3, 4])
```

**Questions**

1.  Write the output of all three statements.
2.  Explain how the same `+` operator behaves differently depending on
    the types of its operands.


------------------------------------------------------------------------

## 7. Logic Programming - Derive a Query Result

Consider the following facts:

``` text
parent("John", "Mary")
parent("John", "Tom")
parent("Mary", "Lucy")
parent("Tom", "David")
parent("Lucy", "Emma")
```

and the rule:

``` text
grandparent(X, Z) <= parent(X, Y) & parent(Y, Z)
```

**Questions**

1.  Determine all values of `Z` returned by:

``` python
grandparent("John", Z)
```

2.  Show which value of `Y` satisfies the rule for each answer.


------------------------------------------------------------------------

## 8. Logic Programming - Write a Rule

Suppose the following predicate is available:

``` text
parent(X, Y)
```

Two people are considered siblings if they have the same parent.

**Question**

Write a pyDatalog rule for:

``` text
sibling(X, Y)
```

For this question, you do not need to handle the special case where `X`
and `Y` refer to the same person.


------------------------------------------------------------------------

## 9. Logic Programming - Recursive Reasoning

Consider the following rules:

``` python
ancestor(X, Y) <= parent(X, Y)
ancestor(X, Y) <= parent(X, Z) & ancestor(Z, Y)
```

and facts:

``` text
parent("A", "B")
parent("B", "C")
parent("C", "D")
```

**Questions**

1.  Determine all answers to:

``` python
ancestor("A", Y)
```

2.  Briefly show how the recursive rule derives that `D` is an ancestor
    result for `A`.


------------------------------------------------------------------------

## 10. Fortran - Trace a Loop

Consider the following Fortran code:

``` fortran
integer :: i, total

total = 0

do i = 1, 7, 2
    total = total + i
end do

print *, total
```

**Questions**

1.  Show the values taken by `i` during the loop.
2.  Determine the final value printed.


------------------------------------------------------------------------

## 11. Fortran - Write a Program Fragment

**Question**

Write Fortran statements that:

1.  Calculate the sum of the integers from 1 through 10 using a `do`
    loop.
2.  Store the result in a variable.
3.  Print the result.

You do not need to write a complete Fortran program; write only the
declarations and statements necessary for this calculation.


------------------------------------------------------------------------

## 12. Language Design Criteria - Applied Analysis

Consider the following situation:

> Language A allows programmers to write very short expressions using
> many special operators. Language B often requires somewhat longer
> code, but it uses descriptive keywords and consistent syntax.

A company is choosing a language for a large software system that is
expected to be maintained and modified for many years.

**Questions**

1.  Which language-design criterion is especially important in this
    situation?
2.  Based on that criterion, which language would you prefer?
3.  Briefly explain your reasoning.


------------------------------------------------------------------------

## Possible Midterm Use

These questions are intended as a pool rather than a requirement to use
all twelve. A balanced midterm could combine objective questions from
the existing Canvas quizzes with selected problems from this document.

Possible problem-solving coverage:

-   Fortran: code tracing and short code writing
-   C++: references, inheritance, overriding, and runtime polymorphism
-   Python: inheritance, polymorphism, name mangling, and operator
    behavior
-   Logic programming: rule construction, query evaluation, and
    recursion
-   Language design: application of evaluation criteria to a
    programming-language scenario