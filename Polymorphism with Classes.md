# # 🐍 Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

```python
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")

class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")

def func(obj):
    obj.type()
    obj.color()

obj_beans = Beans()
obj_mango = Mango()

func(obj_beans)
func(obj_mango)
```

Output:

```
Vegetable
Green
Fruit
Yellow
```

Result: The program defines two classes, `Beans` and `Mango`, each with `type()` and `color()` methods. The generic function `func()` calls these methods on any object passed to it, demonstrating polymorphism.
