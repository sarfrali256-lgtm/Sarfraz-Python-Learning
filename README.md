# Sarfraz-Python-Learning
input("What is your name: ")
input("What is your Father name: ")
input("What is your caste: ")
input("Where do you live: ")
input("How old you are: ")
input("What is your favourite subject: ")

print("\033[31mNow Answer the following simple mathematic questions\033[0m")

print("===================================================================")
print             ("\033[33mLet's Get Started\033[0m")
print("===================================================================")

answer = int(input("25 + 100: "))
if answer == 125:
    print("Congratulations! Correct.")
else:
    print("Try again!.")



answer = int(input("70 / 10: "))
if answer == 7:
        print("Congratulations! Correct.")
else:
        print("Try again!.")

answer = int(input("70*8: "))
if answer == 560:
      print("Congratulations! Correct.")
else:
      print("Try again!.")

answer = int(input("2.5*4: "))
if answer == 10:
     print("Congratulations! Correct")
else:
      print("Try again!.")

marks = int(input("How many marks you have obtained in Python., Total Marks = 100."))
if marks >= 80:
     print("Congratulations! Grade A.")
elif marks >= 60:
      print("Good! Grade B.")
elif marks >= 40:
      print("Fair! Grade C.")
else:
      print("Improvement Needed! You are fail.")

for i in range(5): 
      print("Sarfraz")
