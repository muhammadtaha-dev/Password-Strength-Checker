Password Strength Checker — DecodeLabs Project 2

A command-line Password Strength Checker built in Python as part of the **DecodeLabs Junior Python Developer Internship**.

About the Project
This project demonstrates core Python concepts including:
- String handling & character checking
- any() for Pythonic efficiency
- Conditional logic for strength ranking
- Modular function structure
- Entry point pattern with if __name__ == "__main__"
 How to Run

bash
python password_checker.py

Features
- Checks password length
- Detects uppercase letters, digits & symbols
- Returns Weak / Medium / Strong result
- Handles invalid menu input

Strength Criteria

| Strength  | Conditions 

| ❌ Weak   | Less than 8 chars OR missing key elements |
| 🟡 Medium | 8+ chars, has uppercase & digit, no symbol|
| ✅ Strong | 8+ chars, has uppercase, digit & symbol   |

Concepts Used
| Concept       | Usage |

| any()          | Pythonic character checking 
| String methods | .isupper(), .isdigit()
| Functions      | Modular code structure 
| While loop     | Menu system 

Author
Built with 💙 as part of DecodeLabs Internship — Project 2
