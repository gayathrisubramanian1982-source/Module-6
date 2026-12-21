# 🐍 Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```
from abc import ABC
class Shape(ABC):
      def area(self):
          pass
class Rectangle(Shape):
      def __init__(self,length=15,breadth=10):
           self.length=length
           self.breadth=breadth
      def area(self):
           return self.length*self.breadth
class Circle(Shape):
      def __init__(self,radius=5):
           self.radius=radius
      def area(self):
           return 3.14*self.radius*self.radius
c = Circle()
r = Rectangle()
print("Area of Rectangle:", r.area())
print("Area of circle:", c.area())
```
## Output
```
Area of Rectangle: 150
Area of circle: 78.5
```
## Result
The Python program 
To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle` is done successfully.
