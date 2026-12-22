# 🐍 Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
class Rectangle:
    def __init__(self, length, breadth):
        self.__length = length
        self.__breadth = breadth

    def display_dimensions(self):
        # Private variables are accessed from within the class
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)


rectangle = Rectangle(10, 5)
rectangle.display_dimensions()
## Output
<img width="151" height="92" alt="image" src="https://github.com/user-attachments/assets/5ceb8bcb-6865-4829-92f4-aa45343112b6" />

## Result
Hence from the above program we can understand the encapsulation method.
