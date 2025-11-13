# Expense-tracker
import datetime

# File to store data
file_name = "expenses.txt"

def add_expense():
    amount = input("Enter amount: ₹")
    category = input("Enter category (Food/Travel/Shopping/etc): ")
    note = input("Note (optional): ")

    today = datetime.date.today().strftime("%d-%m-%Y")
    entry = f"{today} | ₹{amount} | {category} | {note}\n"

    with open(file_name, "a") as f:
        f.write(entry)

    print("✅ Expense saved successfully!\n")

def view_expenses():
    print("\n📘 All Expenses:")
    try:
        with open(file_name, "r") as f:
            data = f.readlines()
            total = 0
            for line in data:
                print(line.strip())
                parts = line.split("|")
                if len(parts) >= 2:
                    amount = parts[1].replace("₹","").strip()
                    total += float(amount)
            print(f"\n💰 Total Spent: ₹{total}")
    except FileNotFoundError:
        print("No expenses found yet!\n")

while True:
    print("\n📊 Expense Tracker Menu")
    print("1. Add Expense")
    print("2. View Expenses")
    print("3. Exit")

    choice = input("Choose option: ")

    if choice == "1":
        add_expense()
    elif choice == "2":
        view_expenses()
    elif choice == "3":
        print("👋 Bye boss! Stay rich 😎")
        break
    else:
        print("❌ Invalid choice, try again.")
