# Gpa-calculator```python
import tkinter as tk
from tkinter import messagebox

def calculate_gpa():
    try:
        grades = entry.get().split(',')
        grades = [float(g.strip()) for g in grades]
        gpa = sum(grades) / len(grades)
        messagebox.showinfo("GPA Result", f"Your GPA is: {round(gpa, 2)}")
    except:
        messagebox.showerror("Error", "Please enter valid grades separated by commas.")

root = tk.Tk()
root.title("GPA Calculator")
root.geometry("300x200")

label = tk.Label(root, text="Enter grades (comma-separated):")
label.pack(pady=10)

entry = tk.Entry(root, width=30)
entry.pack(pady=5)

button = tk.Button(root, text="Calculate GPA", command=calculate_gpa)
button.pack(pady=10)

root.mainloop()
```
