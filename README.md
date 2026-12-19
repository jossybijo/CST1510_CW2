# CST1510 Data App - Covid19 App

## Overview:

**The Covid19 is basically a useful multipage app that is made with the help of streamlit. It contains the Covid19 data of different countries including the number of cases of each country, the death rates and their population. It allows the users to register, login and make changes to the data. It also allows you to work with interactice dashboards and visualizations.**

## Application Details:
The app is a multi-paged app containing:
* **Main Page** - This page lets you to register and also allows you to login if the user exists using the username and password
* **Data Page** - Contains all the Covid19 records
* **Dashboard** - Displays the visualizations and the counts
* **Manage**    - Lets you add, delete or modify the data
* **Ask AI**    - Is an additional page that will allow you to chat with AI agent regarding your data

## Technologies Used:
* **Python**    - Main programming language
* **Pandas**    - For storing and processing data
* **Streamlit** - For creating an interactive application
* **SQLite**    - For data and user storage
* **Groq**      - For AI chat and responses
* **Pytest**    - To do automated tests

## Folder Structure:
```
CST1510_CW2/
  app_model/ai.py             (new)
  pages/4_Ask_AI.py           (new)
  requirements.txt            (new)
  README.md                   (new)
  tests/test_project.py       (new)
  .streamlit/secrets.toml     (private, never uploaded)
```

---
## Lab

Everything is in `LAB/W12_Lab.ipynb`.

| Part | |
|---|---|
| Steps 1 | get data from an API and save it as a CSV file  |
| Step 2 | register and log in (passwords hashed with bcrypt) |
| Step 3 | a SQLite database, and the code split into a package  |
| Step 4 | a Streamlit dashboard with a login page  |
| Step 5 | an AI assistant, testing, deploying, adding a README, final walk-through, commit |

## Conclusion
This project uses a demonstration of how an interactive web application can be created using python and streamlit. 
It involves data insertion, deletion, modification and loading; data visualization, and AI chatbox all in one application.

## Author
Module: CST1510
Project: Data Management Application
Author: Jossy Bijo
Course: Bsc. AI and Data Science


