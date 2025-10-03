# comp163-assigment-5-sdhayes
print("=== Challenge 1: Collatz Conjecture ===")
starting_number = int(input("Enter starting number: "))
step_count = 0
print("Sequence:", end=" ")

while starting_number != 1:
    print(starting_number, end=" ")
    if starting_number % 2 == 0:
        starting_number = starting_number // 2
    else:
        starting_number = 3 * starting_number + 1
    step_count += 1

print(1)
print("Steps:", step_count)
print()
print("=== Challenge 2: Prime Number Checker ===")
n = int(input("Enter a number: "))
print(f"Testing divisors from 2 to {n-1}...")
prime = True
for divisor in range(2,n):
    if n % divisor == 0:
        print(f"{n} is not prime (divisible by 3)")
        prime = False
        break
if prime:
    print(f"{n} is prime!")
print()
print("=== Challenge 3: Multiplication Table ===")
print("Multiplication Table:")
print("", end="")
for column in range(1,11):
    print(f"{column:4}", end="")
print()
for row in range(1,11):
    print(f"{row:2}", end="")
    for column in range(1,11):
        product = column * row
        print(f"{product:4}", end="")
