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

## Workshop

| Do |
|---|
| **Demo:** ask the Ask AI page a question about the earthquake data; then run `python -m pytest` |
| Topic: `01 - API Keys, Reviewed/` (keeping a key out of code) |
| Topic: `02 - Calling the ChatGPT API/` (messages, roles, history, Groq, a Streamlit chat page) |
| Topic: `03 - Testing Your App/` (optional: pytest, `tmp_path`, fakes instead of the network) |
| Topic: `04 - Deploying/` (optional: putting it online) |

## Lab

Everything is in `LAB/W12_Lab.ipynb`.

| Part | |
|---|---|
| Steps 1 to 3 | key, first call, conversation history |
| Step 4 | `app_model/ai.py` |
| Step 5 | the chat page |
| Step 6 | tests (optional) |
| Step 7 | README, final walk-through, commit |

## Folder

| | |
|---|---|
| `DEMO/project/` | the instructor's finished example (earthquakes) |
| `LAB/` | the step-by-step notebook |
| `0x - topic folders` | walkthrough + examples |
