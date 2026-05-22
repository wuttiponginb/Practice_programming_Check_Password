import string

print("Check_Password")
password = input("Enter your password: ")

Length = 0
Uppercase = 0
Lowercase = 0
Digits = 0
Special_chr = 0

if len(password) >= 8:
    Length = 1

if any(p.isupper() for p in password):
    Uppercase = 1

if any(p.islower() for p in password):
    Lowercase = 1

if any(p.isdigit() for p in password):
    Digits = 1

if any(p in string.punctuation for p in password):
    Special_chr = 1

print("Length: %s" % ("YES" if Length else "NO"))
print("Uppercase: %s" % ("YES" if Uppercase else "NO"))
print("Lowercase: %s" % ("YES" if Lowercase else "NO"))
print("Digits: %s" % ("YES" if Digits else "NO"))
print("Special_chr: %s" % ("YES" if Special_chr else "NO"))

if Length + Uppercase + Lowercase + Digits + Special_chr == 5:
    print("Result: Strong Password")
else:
    print("Result: Weak Password NO")
