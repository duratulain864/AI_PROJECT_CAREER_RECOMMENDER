
# Tech Stack Recommender

A simple Python program that suggests tech career paths based on the skills you already have.

## How it works

1. You enter at least 3 skills, separated by commas.
2. The program compares your skills with the skills needed for 10 tech roles.
3. It gives rarer skills more weight than common ones (TF-IDF).
4. It measures how closely your skills match each role (cosine similarity).
5. It shows up to 3 best matching roles with a match percentage.

If none of your skills are found, it shows the 3 most popular roles instead.

## Files

| File | Purpose |
|---|---|
| `recommender.py` | The main program |
| `raw_skills.csv` | List of roles, their skills and popularity scores |

## How to run

You need Python 3. No extra libraries are required.

Open a terminal in the project folder and run:

```bash
python recommender.py
```

## Example

Input:

```
python, sql, ml
```

Output:

```
Top recommended career paths:
1. Data Scientist - 69.6% match
2. Machine Learning Engineer - 45.2% match
3. Backend Developer - 36.8% match
```

Short forms such as `ml`, `js` and `cloud` are also understood.

## What I learned

- Reading data from a CSV file
- Using TF-IDF and cosine similarity to build a recommendation system
- Handling the case where no skills match
