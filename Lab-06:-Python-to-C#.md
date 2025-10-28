# Python to C# Conversion

## What is a Keyword Substitution Cipher?

A keyword substitution cipher is an encryption method that creates a custom alphabet using a keyword. Unlike the Caesar cipher which simply shifts letters, a keyword cipher rearranges the entire alphabet based on a secret word.

**How it works:**
1. Choose a keyword (e.g., "CIPHER")
2. Remove duplicate letters from the keyword (e.g., "HIDDEN" --> "HIDEN")
3. Create the cipher alphabet by placing the keyword first, followed by the remaining letters of the alphabet in order
4. Map the normal alphabet to this cipher alphabet

**Example with keyword "CIPHER":**
```
Normal:  A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
Cipher:  C I P H E R A B D F G J K L M N O Q S T U V W X Y Z
```

So "HELLO" encrypts to "BEJJM" and "WORLD" encrypts to "VMQJP".

**Key advantages over Caesar cipher:**
- 26! possible cipher alphabets (vs. only 25 for Caesar)
- Much harder to crack with frequency analysis alone
- More secure while still being relatively simple to implement

## Instructions
The following code demonstrates the use of a substitution cipher and is written in `Python`. Your task is to convert this code from a `.py` program to a Dotnet application. 

Some of the methods you'll use are shown in a table below -- the Python version is shown along with C#'s equivalent.
| Python | C#|
| -------- | ------- |
| `upper()`|`ToUpper()`|
| `contains()`|`Contains()`|
| `isalpha()`|`IsLetter()`|
| `isupper()`|`IsUpper()`|

Aside from the function name differences, you will need to recall how to create functions, loops, and other structures in C#. Make sure to review the code examples we've done in class and any of the Microsoft documentation on how these methods work. For example, [this](https://learn.microsoft.com/en-us/dotnet/api/system.string.contains?view=net-9.0) is their documentation on the `Contains()` method of the `String` class.

```python
def create_substitution_key(keyword):
    """
    Create a substitution alphabet using a keyword
    Example: keyword "PYTHON" creates alphabet starting with PYTHON, then remaining letters of the alphabet
    """
    keyword = keyword.upper().replace(" ", "")
    
    # Remove any duplicate letters from the keyword
    unique_keyword = ""
    for char in keyword:
        if char not in unique_keyword and char.isalpha():
            unique_keyword += char
    
    # Create the substitution alphabet
    alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    substitution = unique_keyword
    
    # Add the remaining letters that aren't in the keyword
    for char in alphabet:
        if char not in substitution:
            substitution += char
    
    return substitution

def substitution_encrypt(text, keyword):
    """Encrypt text using substitution cipher with keyword"""
    alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    substitution = create_substitution_key(keyword)
    result = ""
    
    for char in text:
        if char.isalpha():
            if char.isupper():
                index = alphabet.index(char)
                result += substitution[index]
            else:
                index = alphabet.index(char.upper())
                result += substitution[index].lower()
        else:
            result += char
    
    return result

def substitution_decrypt(text, keyword):
    """Decrypt text using substitution cipher with keyword"""
    alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    substitution = create_substitution_key(keyword)
    result = ""
    
    for char in text:
        if char.isalpha():
            if char.isupper():
                index = substitution.index(char)
                result += alphabet[index]
            else:
                index = substitution.index(char.upper())
                result += alphabet[index].lower()
        else:
            result += char
    
    return result

# Test the substitution cipher
print("=== SUBSTITUTION CIPHER ===")
keyword = "python"
message = "Hello World!"

print(f"Keyword: {keyword}")
print(f"Substitution alphabet: {create_substitution_key(keyword)}")

encrypted = substitution_encrypt(message, keyword)
decrypted = substitution_decrypt(encrypted, keyword)

print(f"Original:  {message}")
print(f"Encrypted: {encrypted}")
print(f"Decrypted: {decrypted}")
print()
```

## Submission
Submit a .zip file to D2L that contains the following files. 
> [!CAUTION]
> Failure to ensure these files are present will prevent me from being able to run your code and grade your submission.

- `C#` code file (e.g., `Program.cs`)
- `.sln` file (e.g., `Lab06.sln`)
- `.csproj` file (e.g., `Lab06.csproj`)

>[!TIP]
> You should NOT include the `obj` and `bin` folders in your submission as these are created every time a project is built.

