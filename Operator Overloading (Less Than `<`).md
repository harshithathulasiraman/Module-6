# 🐍 Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

```python
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"

ob1 = A(2)
ob2 = A(3)

print(ob1 < ob2)
```

Output:

```
ob1 is less than ob2
```

Result: The program overloads the `<` operator using the `__lt__()` method in class `A`. Since `ob1.a` (2) is less than `ob2.a` (3), it prints "ob1 is less than ob2".

## 💻 Program

## Output

## Result
