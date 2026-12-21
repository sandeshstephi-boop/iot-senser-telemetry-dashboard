IoT Device & Sensor Telemetry Dashboard

A full-stack web dashboard designed to simulate, collect, parse, and visualize real-time hardware sensor metrics (temperature, voltage, and signal strength). Built to bridge Electronics and Communication Engineering (ECE) hardware concepts with modern full-stack software development.

Tech Stack

• Backend: Python (OOPs, Generators, File & Exception Handling), Django (MVT Architecture, REST APIs, ORM, Mail API)
• Frontend: React.js, HTML5, CSS3, Bootstrap
• Database: Relational Database (SQL — Normalized Tables, Joins, Views)
• Analytics & Testing: Power BI, Pytest
• Tools: Git, GitHub, Linux

Key Features

• Live Telemetry Streaming: Uses Python generators and file handling to parse and ingest simulated sensor logs in real time.
• Relational Data Modeling: Stores device logs in normalized SQL tables with custom views to calculate hourly performance averages.
• Automated Threshold Alerts: Integrates Django Mail API to send email notifications when sensor readings exceed safe limits.
• Interactive Analytics: Displays live metrics on a responsive frontend alongside historical trend analysis in Power BI.
• Automated Testing: Includes unit tests written in Pytest to validate data parsers and alert triggers.

How to Run Locally

1. Clone the repository:bash
git clone https://github.com/sandeshstephi-boop/iot-senser-telemetry-dashboard.git
cd iot-senser-telemetry-dashboard
Use code with caution.
2. Create and activate a virtual environment:bash
python3 -m venv venv
source venv/bin/activate
Use code with caution.
3. Install dependencies and run migrations:bash
pip install -r requirements.txt
python manage.py migrate
Use code with caution.
4. Start the development server:bash
python manage.py runserver
