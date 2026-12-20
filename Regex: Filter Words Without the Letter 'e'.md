# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

<img width="817" height="317" alt="image" src="https://github.com/user-attachments/assets/e070cc23-27fb-4e97-bc4c-812b976c502e" />

## Output

<img width="846" height="266" alt="image" src="https://github.com/user-attachments/assets/1bd3d460-21f1-452d-bc22-3cb91d6641e5" />

## Result

Expected output is achieved
