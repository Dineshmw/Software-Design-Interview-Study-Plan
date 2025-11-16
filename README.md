# Software Design Interview Study Plan


# 7 Day study Plan

### Day 01 - OOP Foundation & Core Principles

#### OOP Foundations

##### Advantages of OOP
Provides a clear structure to programs
Makes code easier to maintain, reuse, and debug
Helps keep your code DRY (Don't Repeat Yourself)
Allows you to build reusable applications with less code

#### 1. Inheritance

Inheritance allows us to define a class that inherits all the methods and properties from another class.

Parent class is the class being inherited from, also called base class.

Child class is the class that inherits from another class, also called derived class.

```
class Person:
  def __init__(self, fname, lname):
    self.firstname = fname
    self.lastname = lname

  def printname(self):
    print(self.firstname, self.lastname)


class Student(Person):
  def __init__(self, fname, lname):
    super().__init__(fname, lname)
    self.graduationyear = 2019
```

#### 3. Polymorhpism

The word "polymorphism" means "many forms", and in programming it refers to methods/functions/operators with the same name that can be executed on many objects or classes.

```
class ShippingMethod:
    def calculate_cost(self, weight):
        raise NotImplementedError

class GroundShipping(ShippingMethod):
    def calculate_cost(self, weight):
        return 5 + weight * 0.50

class AirShipping(ShippingMethod):
    def calculate_cost(self, weight):
        return 10 + weight * 1.20

class DroneShipping(ShippingMethod):
    def calculate_cost(self, weight):
        return 20 + weight * 2.00

# Polymorphism in action
def checkout(weight, shipping: ShippingMethod):
    cost = shipping.calculate_cost(weight)
    print(f"Total shipping cost: ${cost}")

checkout(10, GroundShipping())
checkout(10, AirShipping())
checkout(10, DroneShipping())

```
#### 1. Encapsulation

Encapsulation is about protecting data inside a class.

It means keeping data (properties) and methods together in a class, while controlling how the data can be accessed from outside the class.

This prevents accidental changes to your data and hides the internal details of how your class works.

```
class BankAccount:
    def __init__(self, owner, balance):
        self.owner = owner
        self.__balance = balance   # private attribute

    # getter (read-only access)
    def get_balance(self):
        return self.__balance

    # setter (controlled write access)
    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
            print(f"Deposited ${amount}")
        else:
            print("Deposit must be positive")

    # another setter-like method
    def withdraw(self, amount):
        if 0 < amount <= self.__balance:
            self.__balance -= amount
            print(f"Withdrew ${amount}")
        else:
            print("Invalid or insufficient funds")

```

#### 2. Abstraction
