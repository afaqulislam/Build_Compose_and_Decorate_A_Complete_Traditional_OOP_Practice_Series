# 🐍 Python OOP Concepts

A comprehensive collection of Python Object-Oriented Programming (OOP) examples demonstrating both fundamental and advanced concepts.

🚀 **Master Python OOP with 21 hands-on examples** — from basics to advanced magic like decorators, metaclasses, and custom iterators!

Curated by **Afaq Ul Islam** for beginners, pros, and interview preparers! 💡🐍

---

## 📚 Overview

This repository contains **21 practical examples** covering Python OOP topics — from basic class usage to advanced concepts like metaclasses, decorators, and custom iterables.  
Each example includes:

- ✅ Clear assignment description  
- 🔧 Implementation code  
- 💡 Usage examples  
- 📤 Expected output

---

## 🧠 Concepts Covered

1. **Using `self`** – Basic class structure with instance variables and methods  
2. **Using `cls`** – Class methods and class variables  
3. **Public Variables and Methods** – Basic access patterns  
4. **Class Variables and Class Methods** – Shared data across instances  
5. **Static Variables and Static Methods** – Stateless utility functions  
6. **Constructors and Destructors** – Object lifecycle management  
7. **Access Modifiers** – Public, protected, and private attributes  
8. **The `super()` Function** – Proper inheritance implementation  
9. **Abstract Classes and Methods** – Interface definitions with `abc` module  
10. **Instance Methods** – Object-specific behavior  
11. **Class Methods** – Class-level operations  
12. **Static Methods** – Utility methods  
13. **Composition** – "Has-a" relationships  
14. **Aggregation** – Object references and relationships  
15. **MRO and Diamond Inheritance** – Method Resolution Order  
16. **Function Decorators** – Extend function behavior  
17. **Class Decorators** – Modify class definitions dynamically  
18. **Property Decorators** – Getter, setter, and deleter methods  
19. **`callable()` and `__call__()`** – Make objects behave like functions  
20. **Custom Exceptions** – Define specialized error types  
21. **Custom Iterables** – Implement iteration protocols

---

## 🚀 Usage

Each example can be run independently.

```bash
# Run all examples
python oop_assignments.py

# Or copy and run individual code snippets separately
```

---

## 🧭 Learning Path

This project is suitable for:

- 🐍 **Python beginners** who want to understand OOP fundamentals  
- 🔁 **Intermediate developers** revisiting OOP concepts  
- 🧑‍🏫 **Educators** seeking classroom examples  
- 🎯 **Job-seekers** preparing for Python interviews

---

## 💡 Example: Class with Property Decorators

```python
class Product:
    def __init__(self, price):
        self._price = price

    @property
    def price(self):
        return self._price

    @price.setter
    def price(self, value):
        self._price = value

    @price.deleter
    def price(self):
        del self._price

# Usage
p = Product(100)
print(p.price)  # Output: 100
p.price = 150
print(p.price)  # Output: 150
```

---

## 🤝 Contributing

Contributions are welcome!  
To contribute:

1. Fork this repository  
2. Create a new branch  
3. Make your changes  
4. Submit a Pull Request 🚀

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Afaq Ul Islam**

- Email: afaqulislam707@gmail.com  
- GitHub: [Afaq Ul Islam](https://github.com/afaqulislam)  
- LinkedIn: [Afaq Ul Islam](https://linkedin.com/in/afaqulislam)

---

## 🙌 Support

If you found this project helpful, consider:

- Giving it a ⭐ star on GitHub  
- Sharing it with your peers  
- Submitting issues or ideas for improvement

Happy Learning! 🎉
