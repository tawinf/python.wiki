# หลักการพื้นฐานของ OOP ใน Python
 
OOP (Object-Oriented Programming) คือการเขียนโปรแกรมโดยมองทุกอย่างเป็น "วัตถุ" (object) ที่มีทั้ง **ข้อมูล** และ **พฤติกรรม** อยู่ด้วยกัน ช่วยให้โค้ดเป็นระเบียบ นำกลับมาใช้ซ้ำได้ และดูแลรักษาง่าย
 
## สารบัญ
 
1. [Class และ Object](#1-class-และ-object)
2. [Encapsulation](#2-encapsulation-การห่อหุ้มข้อมูล)
3. [Inheritance](#3-inheritance-การสืบทอด)
4. [Polymorphism](#4-polymorphism-พหุสัณฐาน)
5. [Abstraction](#5-abstraction-นามธรรม)
6. [แนวคิดเสริมที่ควรรู้](#6-แนวคิดเสริมที่ควรรู้)
7. [สรุป](#สรุป)
 
---
 
## 1. Class และ Object
 
**Class** คือแม่แบบ ส่วน **Object** คือตัวจริงที่สร้างจากแม่แบบนั้น
 
```python
class Dog:
    def __init__(self, name, age):
        self.name = name      # attribute (ข้อมูล)
        self.age = age
 
    def bark(self):           # method (พฤติกรรม)
        return f"{self.name} says Woof!"
 
 
dog1 = Dog("Buddy", 3)
dog2 = Dog("Mimi", 5)
print(dog1.bark())  # Buddy says Woof!
```
 
- `__init__` คือ constructor ที่ทำงานตอนสร้าง object
- `self` คือการอ้างอิงถึง object ตัวนั้นเอง
 
---
 
## 2. Encapsulation (การห่อหุ้มข้อมูล)
 
ซ่อนข้อมูลภายในไว้ และให้เข้าถึงผ่าน method เท่านั้น เพื่อป้องกันการแก้ไขโดยไม่ตั้งใจ
 
Python ใช้ธรรมเนียมการตั้งชื่อ:
 
| รูปแบบ | ความหมาย |
|---|---|
| `name` | public เข้าถึงได้ทั่วไป |
| `_name` | protected (ตามข้อตกลง ไม่ได้ห้ามจริง) |
| `__name` | private (ใช้ name mangling) |
 
```python
class BankAccount:
    def __init__(self, balance):
        self.__balance = balance   # private
 
    def deposit(self, amount):
        if amount > 0:
            self.__balance += amount
 
    @property
    def balance(self):             # อ่านค่าได้อย่างเดียว
        return self.__balance
 
 
acc = BankAccount(1000)
acc.deposit(500)
print(acc.balance)   # 1500
# print(acc.__balance)  # AttributeError
```
 
---
 
## 3. Inheritance (การสืบทอด)
 
Class ลูกรับคุณสมบัติจาก class แม่ได้ ช่วยลดโค้ดซ้ำ
 
```python
class Animal:
    def __init__(self, name):
        self.name = name
 
    def speak(self):
        return "..."
 
 
class Cat(Animal):
    def speak(self):               # override method ของแม่
        return f"{self.name} says Meow!"
 
 
class Dog(Animal):
    def __init__(self, name, breed):
        super().__init__(name)     # เรียก constructor ของแม่
        self.breed = breed
 
    def speak(self):
        return f"{self.name} says Woof!"
```
 
> Python รองรับ **multiple inheritance** เช่น `class C(A, B)` และใช้ MRO (Method Resolution Order) กำหนดลำดับการค้นหา method ดูได้จาก `C.__mro__`
 
---
 
## 4. Polymorphism (พหุสัณฐาน)
 
Object ต่างชนิดกันตอบสนองต่อ method ชื่อเดียวกันได้คนละแบบ
 
```python
animals = [Cat("Tom"), Dog("Rex", "Husky")]
 
for a in animals:
    print(a.speak())
# Tom says Meow!
# Rex says Woof!
```
 
Python ใช้แนวคิด **duck typing**: "ถ้ามันเดินเหมือนเป็ดและร้องเหมือนเป็ด ก็ถือว่าเป็นเป็ด" ไม่จำเป็นต้องสืบทอดจาก class เดียวกัน ขอแค่มี method ที่ต้องการ
 
---
 
## 5. Abstraction (นามธรรม)
 
ซ่อนรายละเอียดที่ซับซ้อน เปิดเผยเฉพาะส่วนที่จำเป็น ใน Python ใช้ `abc.ABC` และ `@abstractmethod` เพื่อบังคับให้ class ลูกต้องเขียน method นั้น
 
```python
from abc import ABC, abstractmethod
 
 
class Shape(ABC):
    @abstractmethod
    def area(self):
        pass
 
 
class Circle(Shape):
    def __init__(self, r):
        self.r = r
 
    def area(self):
        return 3.14159 * self.r ** 2
 
 
# shape = Shape()   # TypeError: สร้าง object จาก abstract class ไม่ได้
c = Circle(5)
print(c.area())     # 78.53975
```
 
---
 
## 6. แนวคิดเสริมที่ควรรู้
 
### Class attribute vs Instance attribute
 
```python
class Student:
    school = "ABC School"          # class attribute (ใช้ร่วมกันทุก object)
 
    def __init__(self, name):
        self.name = name           # instance attribute (เป็นของแต่ละ object)
```
 
### `@classmethod` และ `@staticmethod`
 
```python
class Temperature:
    def __init__(self, celsius):
        self.celsius = celsius
 
    @classmethod
    def from_fahrenheit(cls, f):   # สร้าง object ด้วยวิธีทางเลือก
        return cls((f - 32) * 5 / 9)
 
    @staticmethod
    def is_valid(c):               # ไม่ใช้ self หรือ cls
        return c >= -273.15
```
 
### Dunder methods (Magic methods)
 
ใช้กำหนดพฤติกรรมของ object กับ operator และฟังก์ชันในตัว
 
```python
class Vector:
    def __init__(self, x, y):
        self.x, self.y = x, y
 
    def __add__(self, other):
        return Vector(self.x + other.x, self.y + other.y)
 
    def __str__(self):
        return f"Vector({self.x}, {self.y})"
 
    def __repr__(self):
        return f"Vector(x={self.x}, y={self.y})"
 
 
print(Vector(1, 2) + Vector(3, 4))   # Vector(4, 6)
```
 
| Method | ใช้เมื่อ |
|---|---|
| `__init__` | สร้าง object |
| `__str__` | `print(obj)` / `str(obj)` |
| `__repr__` | แสดงผลสำหรับ developer |
| `__len__` | `len(obj)` |
| `__add__` | `obj1 + obj2` |
| `__eq__` | `obj1 == obj2` |
 
---
 
## สรุป
 
| หลักการ | แนวคิดสั้นๆ |
|---|---|
| Class / Object | แม่แบบและตัวจริงที่สร้างจากแม่แบบ |
| Encapsulation | ซ่อนข้อมูล ควบคุมการเข้าถึง |
| Inheritance | สืบทอดเพื่อใช้โค้ดซ้ำ |
| Polymorphism | ชื่อ method เดียวกัน พฤติกรรมต่างกัน |
| Abstraction | ซ่อนความซับซ้อน เปิดเฉพาะที่จำเป็น |
 
## แหล่งเรียนรู้เพิ่มเติม
 
- [Python Docs: Classes](https://docs.python.org/3/tutorial/classes.html)
- [Python Docs: abc module](https://docs.python.org/3/library/abc.html)
- [Python Data Model](https://docs.python.org/3/reference/datamodel.html)
 