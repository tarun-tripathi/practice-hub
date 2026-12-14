# Practice Hub

30 Python practice programs, organised in three levels from core fundamentals to machine learning. Each file is a single self-contained exercise with the task described in the comment at the top.

```
01_basics/          core Python: functions, classes, files, JSON, CSV
02_intermediate/    libraries: Pandas, NumPy, SQLite, Flask, requests, Matplotlib
03_advanced/        ML and AI: scikit-learn, NLP, computer vision, RAG, LSTM, CNN
```

## Run a program

```bash
pip install -r requirements.txt
cd 01_basics
python q3_calculator.py
```

Run each script from inside its own folder, because they read and write files in the current directory.

## Level 1: Basics

| File | What it does |
|:--|:--|
| `q1_marks_analyser.py` | Pass/fail analysis of a list of marks |
| `q2_student_record.py` | Student record system with a dictionary |
| `q3_calculator.py` | Calculator class with error handling |
| `q4_csv_sorter.py` | Reads `students.csv`, sorts it and writes a new CSV |
| `q5_bank_account.py` | BankAccount class: deposit, withdraw, balance checks |
| `q6_file_logger.py` | Logging system that writes to `app.log` |
| `q7_guessing_game.py` | Interactive number guessing game |
| `q8_contact_book.py` | Contact book saved as JSON |
| `q9_password_generator.py` | Random password generator |
| `q10_todo_app.py` | To-do app with JSON storage |

## Level 2: Intermediate

| File | What it does | Needs |
|:--|:--|:--|
| `q1_pandas_dashboard.py` | Student marks dashboard with Pandas | `students_performance.csv` (Kaggle) |
| `q2_weather_app.py` | Live weather by city | OpenWeather API key |
| `q3_sqlite_system.py` | Student registration system on SQLite (create, search, delete) | |
| `q4_job_scraper.py` | Scrapes job listings into a CSV | Internet; the target site may have changed |
| `q5_data_viz.py` | Heatmap, pie chart and line graph | `titanic.csv` (Kaggle) |
| `q6_flask_api.py` | REST API with Flask | |
| `q7_currency_converter.py` | Currency conversion from a live exchange-rate API | API key |
| `q8a_numpy_circuit.py` | NumPy matrix operations and a circuit solver using Ohm's law | |
| `q8b_pandas_cleaning.py` | Cleaning messy data: nulls, duplicates, types, whitespace | |
| `q10_file_downloader.py` | Multi-threaded vs sequential file downloader | Internet |

## Level 3: Advanced

| File | What it does | Needs |
|:--|:--|:--|
| `q1_student_ml_model.py` | Predicts student performance | `students_performance.csv` |
| `q2_nlp_classifier.py` | Classifies job descriptions into categories | scikit-learn |
| `q3_resume_parser.py` | Extracts details from resumes | spaCy |
| `q4_face_attendance.py` | Face recognition attendance | OpenCV, face_recognition |
| `q5_rag_chatbot.py` | Question answering over a PDF | LangChain |
| `q6_lstm_stock.py` | Stock price prediction with an LSTM | TensorFlow, yfinance |
| `q7_cnn_classifier.py` | CNN image classifier | TensorFlow |
| `q8_data_pipeline.py` | Real-time data pipeline with a dashboard | Dash, Plotly |
| `q9_semantic_search.py` | Semantic search over documents | LangChain |
| `q10_ml_pipeline.py` | Complete ML pipeline with a Flask endpoint | `students_performance.csv` |

## Notes

- Datasets from Kaggle are not included. Download them and place them next to the script that uses them.
- Scripts that call external APIs need your own API keys. Never commit keys to the repository.
- Level 1 and the NumPy, Pandas cleaning, SQLite and NLP exercises run as they are with `pip install -r requirements.txt`.

## Author

Tarun Tripathi
