# print-num-in-descending-order
n = int(input("Enter the value of n: "))
num = 2 * n - 1
if n > 0:
    for i in range(n):
        print(num, end=" ")
        num -= 2
else:
    print("Invalid input")
