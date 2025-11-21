# IoT-Enabled Smart Energy Monitor & Billing System

This project is a comprehensive IoT solution designed to track and visualize electrical energy consumption through a custom-built **Django web application**. The system allows users to monitor live power usage, analyze historical trends (daily/monthly), and generate estimated electricity bills.

## How It Works

The hardware architecture consists of an Arduino Uno interfaced with current sensors to calculate real-time power metrics. Data is transmitted wirelessly to the Django server via an ESP8266 Wi-Fi module. The web application continuously polls the database for the latest entries, dynamically updating live charts and providing downloadable statistical reports in Excel format.


![1762506445041](https://github.com/user-attachments/assets/5b2f8e89-1972-49cd-9ae6-c49513141363)
