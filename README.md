
# CodeAlpha URL Shortener

## Project Overview
The URL Shortener is a Python-based web application developed as part of the CodeAlpha Backend Development Internship.

It converts long website URLs into short, easy-to-share links. When users visit a generated short link, they are automatically redirected to the original website.

## Technologies Used
- Python
- Flask
- SQLite
- HTML
- CSS

## Features
- Convert long URLs into short URLs.
- Generate unique short codes.
- Store URLs in an SQLite database.
- Automatically redirect users to original websites.
- Simple and user-friendly interface.
- Validate URL input.

## Project Structure

CodeAlpha_URLShortener/
- main.py
- requirements.txt
- README.md
- urls.db
- templates/
  - index.html
- static/
  - style.css

## Installation

1. Clone the repository:

   git clone YOUR_GITHUB_REPOSITORY_LINK

2. Open the project folder.

3. Create a virtual environment:

   python -m venv venv

4. Activate the environment on Windows:

   venv\Scripts\activate

5. Install dependencies:

   pip install -r requirements.txt

## Run the Application

Execute:

python main.py

Open your browser and visit:

http://127.0.0.1:5000/

## Database
SQLite is used to store the original URLs and their corresponding short codes.

## Internship
Domain: Backend Development

Organization: CodeAlpha

Project: Task 1 - Simple URL Shortener

## Author
Humaira

## License
This project is developed for educational and internship purposes.
