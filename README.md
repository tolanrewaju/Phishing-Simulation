# Phishing-Simulation
This simulator replicates basic phishing techniques (credential harvesting, malicious attachments) in a closed, educational environment to demonstrate how easily trust can be exploited and why user vigilance is critical.
⚠️ Disclaimer:
This project is strictly for educational and authorized security testing purposes only. Do NOT use these techniques without explicit written permission.

This project demonstrates how phishing attacks work in a controlled and ethical environment for cybersecurity awareness and training purposes.

The goal is to simulate phishing techniques to:

Understand common social engineering tactics

Analyze user behavior in phishing scenarios

Strengthen organizational security awareness

Demonstrate detection and mitigation strategies

⚠️ Disclaimer:
This project is strictly for educational and authorized security testing purposes only. Do NOT use these techniques without explicit written permission.

🛠 Technologies Used
Python 3.x

Zphisher (for web simulation)

HTML/CSS (for email & landing page templates)

SMTP (email testing in lab)

Logging & CSV for data collection

Optional:

Docker (for containerized deployment)

Virtual Lab Environment (VMware / VirtualBox)

🧠 Project Objectives

Simulate a phishing email campaign in a lab environment

Create a mock phishing landing page

Capture user interaction metrics (clicks, form submissions)

Log results for awareness reporting

Provide mitigation recommendations

📂 Project Structure
phishing-simulation/
│
├── app.sh                 # zphisher application
├── email_template.html    # Phishing email template
├── landing_page.html      # Fake login page
├── requirements.txt       # Dependencies
├── logs/
│   └── results.csv        # Captured simulation data
└── README.md              # Project documentation
🚀 Setup Instructions
1️⃣ Clone the Repository
For exampke: git clone https://github.com/yourusername/phishing-simulation.git
cd phishing-simulation
2️⃣ Install Dependencies
pip install -r requirements.txt
3️⃣ Run the Application
python app.py

The phishing simulation page will run locally at:

http://127.0.0.1:92000000
📊 Data Collection

The application logs the following information:

Timestamp

IP Address (Lab only)

Username entered

Click events

All logs are stored in:

/logs/results.csv
🔐 Security & Ethical Considerations

Only deploy inside a controlled lab environment

Obtain written authorization before testing

Never collect real credentials

Use dummy accounts for simulation

Immediately report vulnerabilities discovered

🛡 Detection & Mitigation Techniques

This project also demonstrates how phishing can be prevented using:

Email filtering & SPF/DKIM/DMARC

Multi-Factor Authentication (MFA)

Security Awareness Training

URL inspection & sandboxing

SIEM monitoring and alerting

📈 Sample Use Case

This project can be used to:

Demonstrate red team simulation in interviews

Build cybersecurity portfolio

Teach phishing awareness workshops

Conduct internal training exercises

📜 Future Improvements

Add phishing email automation module

Integrate dashboard analytics

Add CAPTCHA bypass detection

Include reporting graphs

👨‍💻 Author

Temitayo Olanrewaju
Cybersecurity Analyst | Security+ | Cloud & SOC Enthusiast
