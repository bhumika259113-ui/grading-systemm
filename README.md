# grading-systemm
# 🎓 Grade Classification Program

This is a simple **Python program** that takes a student's marks as input and classifies them into grades (A, B, C, D) while also determining whether the student has **passed or failed**.

---

## 📂 Project Details

- **Language Used:** Python 3
- **Concepts Covered:**  
  - Conditional statements (`if`, `elif`, `else`)  
  - User input (`input()`)  
  - Integer conversion (`int()`)

---

## 📝 Code

```python
# Grade classification program

a = int(input("Enter the marks of user A: "))

if a > 90:
    print("Person is in A grade")
    print("Person has passed")

elif a > 80:
    print("Person is in B grade")
    print("Person has passed")

elif a >= 33:
    print("Person is in C grade")
    print("Person has passed")

else:
    print("Person is in D grade")
    print("Person has failed")
