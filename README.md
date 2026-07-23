import math

try:
    # Take input from the user
    num = int(input("Enter a positive integer: "))

    if num < 0:
        print("Factorial does not exist for negative numbers.")
    else:
        # Calculate and print the result
        result = math.factorial(num)
        print(f"The factorial of {num} is {result}")

except ValueError:
    print("Invalid input! Please enter a whole number.")
# factorial
