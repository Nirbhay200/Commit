# Password Strength Checker

Simple Python program to evaluate password strength based on length and character variety.

## Features

- Checks for minimum length (8 characters)
- Checks for uppercase letters
- Checks for lowercase letters
- channge
- Checks for digits
- Checks for special characters from `@$!%*?&`
- Returns `Weak ❌`, `Medium ⚠️`, or `Strong ✅`

## Usage

1. Open a terminal in the project folder.
2. Run `python password_checker.py`.
3. Enter a password at the prompt.
4. See the strength assessment.

## Example

```bash
> python password_checker.py
Enter your password: MyP@ssw0rd
Password Strength: Strong ✅
```

## Commit Streak

I am committing daily to grow a habit and track progress.  
Each day:
- update code or docs
- run and verify script
- commit with a meaningful message

## License

This project is open for personal use and practice.


## Features

- Validates password strength using rule-based scoring
- Uses regular expressions for pattern matching
- Evaluates:
  - Minimum length (8+ characters)
  - Uppercase and lowercase letters
  - Numeric digits
  - Special characters
- Provides categorized output:
  - Weak ❌
  - Medium ⚠️
  - Strong ✅