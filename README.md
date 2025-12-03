📚 UCalgary Course Availability Watcher

Automatically monitors UCalgary course availability and sends you an SMS the moment a class changes from “Closed” to “Open”.
Built with Python, Playwright, and Twilio.


🚀 Overview

This project is a lightweight, headless Python application that automates checking course availability on the University of Calgary’s Class Search portal.

You provide the term, subject, course number, and section.
The bot does the rest:

Opens the UCalgary Class Search page

Runs your pre-saved search

Scrapes the enrollment status

Stores it in a tiny SQLite database

Sends you a real-time text message (via Twilio) the moment a closed class becomes open

Sleeps for a few minutes and repeats

Created to grab last-minute seats before they disappear.

✨ Features
🔍 Real-time Course Monitoring

Continuously refreshes the course search page using Playwright, which handles UCalgary’s dynamic PeopleSoft pages reliably.

📱 SMS Notifications

Uses Twilio to instantly notify your phone when a course becomes available.

💾 Smart State Tracking

Stores the last-known status in SQLite to avoid spammy repeated notifications.

🔁 Auto Scheduler

Runs in a simple while True loop with randomized delays, or can be deployed with cron/systemd for 24/7 uptime.

🛠 Configurable

Edit all course-tracking settings in watchlist.yaml:

courses:
  - term_label: "2780"     # or exact label from dropdown
    subject: "PHIL"
    catalog: "279"
    component: "LEC"
    section: "02"

🧱 Architecture

Scraper: Python + Playwright
State Storage: SQLite
Notifier: Twilio SMS
Scheduler: Infinite loop (or system service if running permanently)
Config: YAML file for course list

🧰 Tools & Languages
Languages

Python 3.10+

Required Packages

playwright — scraping & browser automation

twilio — SMS sending

python-dotenv — load credentials

sqlite3 — built-in

beautifulsoup4 + lxml (optional if parsing raw HTML)

Accounts

Twilio Account (trial works fine; you must verify your number)


✔ Immediate fixes

Switch Term selection to .select_option(value=…)
Add retry/backoff around slow-loading pages
Add logging to a file for debugging long-running issues
Fix the TimeOut error while waiting for page elements
