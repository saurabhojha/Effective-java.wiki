When the number of optional fields in a class increase, their instantiation starts to become cumbersome, unreadable, and confusing to the client code.

When a class has more than four fields, remembering the order of parameters becomes difficult and may lead to confusion and runtime errors.

_**Long sequences of identically typed parameters can cause subtle bugs. If the client accidentally reverses two such parameters, the compiler won’t complain, but the program will misbehave at runtime.**_

## **Example:**

Let us use the example of Chitti robot from "Robot". 

To make our robot class, let us consider the following parameters:
1. clock speed in hertz (int)
2. memory in zettabyte (int)

Let us define three optional fields:
1. water resistance (default true)
2. fire resistance  (default true)
3. inbuilt hand gun  (default false)
4. relation with Sana (an enumeration)

With so many parameters in place, it's time to analyse different techniques we can use for instantiating the object of class "Chitti".

### **Anti-pattern:**
 These are certain patterns in software development that are considered bad practices. These patterns should be strictly avoided.

## The telescoping constructor anti-pattern:

A telescoping constructor anti-pattern 