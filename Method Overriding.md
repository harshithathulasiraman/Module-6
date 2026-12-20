# 🐟 Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

```python
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):
        print("shark")

obj_goldfish = Fish()
obj_hammerhead = Shark()

for obj in (obj_goldfish, obj_hammerhead):
    obj.type()
```

Output:

```
fish
shark
```

Result: The program defines a parent class `Fish` and a child class `Shark` that overrides the `type()` method. The loop calls `type()` on each object, printing "fish" for the Fish object and "shark" for the Shark object, demonstrating method overriding.
