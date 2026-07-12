# python--calculator
content://com.android.externalstorage.documents/tree/primary%3APython::primary:Python/calculator.py


print("Simple Calculator")

num1 = float(input("Enter first number: "))
operator = input("Enter (+, -, *, /): ")
num2 = float(input("Enter second number: "))

if operator == "+":
    print("Result:", num1 + num2)
elif operator == "-":
    print("Result:", num1 - num2)
elif operator == "*":
    print("Result:", num1 * num2)
elif operator == "/":
    if num2 != 0:
        print("Result:", num1 / num2)
    else:
        print("Cannot divide by zero")
else:
    print("Invalid operator")