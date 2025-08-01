# smart-expense-tracker
A simple daily expense tracker using Python for students and villagers”
import csv

def add_expense():
    item = input("Enter item: ")
    amount = input("Enter amount (₹): ")
    with open("expenses.csv", mode="a", newline="") as file:
        writer = csv.writer(file)
        writer.writerow([item, amount])
    print("✅ Expense added!")

def show_expenses():
    with open("expenses.csv", mode="r") as file:
        reader = csv.reader(file)
        print("\n📋 Your Expenses:")
        for row in reader:
            print(f"{row[0]} - ₹{row[1]}")

while True:
    print("\n1. Add Expense\n2. Show Expenses\n3. Exit")
    choice = input("Choose: ")
    if choice == "1":
        add_expense()
    elif choice == "2":
        show_expenses()
    else:
        break
