# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

```python
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

r = Rectangle(10, 5)
```

Output:

```
Length: 10
Breadth: 5
```

Result: The program defines a class `Rectangle` with private members `__length` and `__breadth`, initializes them in the constructor, and prints them from within the class, demonstrating encapsulation.

