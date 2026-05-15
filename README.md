# python-bmi-calculator
A beginner Python program that calculates Body Mass Index using user input and displays the body type using conditional statements.
# Topics: Input, Print, Variables, Operators, Control Structure


height = float(input("Enter your height (in meters): "))
weight = float(input("Enter your weight (in kg): "))

bmi = weight / (height * height)

print("Here is your BMI:", bmi)

print("\nBody Type\tBMI Index")
print("Underweight\t<= 18.5")
print("Normal Weight\t18.5 - 24.9")
print("Overweight\t25.0 - 29.9")
print("Obese\t\t>= 30.0")

if bmi <= 18.5:
    print("You are Underweight")
elif bmi <= 24.9:
    print("You are Normal Weight")
elif bmi <= 29.9:
    print("You are Overweight")
else:
    print("You are Obese")
