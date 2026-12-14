def camelcase(s):
    # Write your code here
    count = 1

    for ch in s:
        if ch.isupper():
            count += 1

    return count
s = input()
print(camelcase(s))
