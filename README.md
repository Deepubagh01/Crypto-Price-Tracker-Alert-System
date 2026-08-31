# Crypto-Price-Tracker-Alert-System
Polls CoinGecko's free API for live BTC, ETH, SOL, DOGE &amp; ADA prices at set intervals. Tracks a rolling 1-hour price history in memory, sends Telegram/email alerts when a coin moves past your set threshold, and logs every price check to a local CSV for historical data. Requires: requests + internet connection.
Requirements:
- requests (install via pip or requirements.txt)
- Active internet connection
"""

import csv
import os
import smtplib
import time
from datetime import datetime, timedelta
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
import requests
