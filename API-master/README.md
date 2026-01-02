# 🌐 API Integration in Python & JavaScript SPA

This repository demonstrates **real-time API integration** using **Python** and a **JavaScript Single Page Application (SPA)**.  
It is designed as a **training/demo project** to understand how APIs work, how to consume them, and how to handle responses, errors, and limits.



## 📌 Features

- Define and understand API interfaces
- Consume **public APIs** using Python
- Handle API responses and errors
- Display API data in tabular format
- Accept API input from the command line
- Simulate API rate limits
- Integrate APIs into a **JavaScript SPA**
- Generate a live HTML demo file



## 🧰 Technologies Used

- **Python 3**
- `requests` library
- `tabulate` library
- **JavaScript (Fetch API)**
- HTML5
- Public APIs:
  - Agify API
  - CoinGecko API
  - Disease.sh (COVID-19 API)
  - JSONPlaceholder API



## 📂 Project Structure
API/
│
├── api_demo.py # Main Python script
├── spa_api_demo.html # Generated SPA demo file
└── README.md # Project documentation

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/GuruLohithaNarala/API.git
cd API
pip install requests tabulate

python api_demo.py
##🧪 APIs Demonstrated
🔹 Agify API

Predicts age based on a given name.

🔹 CoinGecko API

Fetches real-time Bitcoin price in USD.

🔹 COVID-19 API

Displays global COVID-19 cases and deaths.

🔹 JSONPlaceholder API

Fetches post details using command-line input.

🖥 JavaScript SPA Demo

The project automatically generates an HTML file:

spa_api_demo.html

How to Use:

Open the file in any web browser

It fetches and displays live Bitcoin price

Demonstrates API usage in a SPA context

⚠ API Rate Limits Example

The project includes a simulated example explaining:

Maximum requests per minute

How applications handle rate limits

🎯 Learning Outcomes

Understand REST APIs

Perform HTTP GET requests

Parse JSON responses

Handle API errors gracefully

Integrate APIs in backend & frontend

Build simple API-driven SPAs

👤 Author

Neelam Likhitha
GitHub: neelamlikitha

📄 License

This project is for educational and training purposes.
You are free to use and modify it.
