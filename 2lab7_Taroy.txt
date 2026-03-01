x = 300

def findClosest():
    global x
    
    num1 = int(input("Enter Your First Number: "))
    num2 = int(input("Enter Your Second Number: "))
    num3 = int(input("Enter Your Third Number: "))
    
    userNum1 = abs(num1 - x)
    userNum2 = abs(num2 - x)
    userNum3 = abs(num3 - x)
    
    if userNum1 <= userNum2 and userNum1 <= userNum3:
        print("\n", num1, "is the closest number")
    elif  userNum2 <= userNum1 and userNum2 <= userNum3:
        print("\n", num2, "is the closest number")
    else:
        print("\n", num3, "is the closest number")
        
findClosest()