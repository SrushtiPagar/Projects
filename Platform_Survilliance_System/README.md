<div align="center">🛰️ Automated Platform Surveillance System
A Python-powered system monitor that watches processes, tracks resource usage, and delivers timestamped reports to your inbox.




Monitor · Record · Automate · Report
</div>👀 Project at a Glance
The Automated Platform Surveillance System is a command-line Python utility that periodically collects information about a computer's system resources and running processes. Each scheduled run creates a timestamped log file and can email that report as an attachment.

Instead of manually checking system activity, the application automates routine monitoring and keeps a time-based record that can be reviewed later.
The idea: Let the script keep watch while you focus on your work.

✨ What Can It Do?
Capability	What the application records or does
🧠 CPU monitoring	CPU core count and CPU utilization
💾 Memory monitoring	RAM utilization percentage and total RAM
🌐 Network tracking	Cumulative data sent and received, displayed in MB
⚙️ Process monitoring	PID, process name, username, status, CPU usage and memory usage
📝 Automatic reports	Creates a separate timestamped .log file for each run
⏱️ Scheduled execution	Repeats monitoring at a configurable interval
📧 Email delivery	Sends the generated log file as an email attachment


🔄 How It Works
```mermaid
flowchart TD
    A([Start the script]) --> B[Read interval and log-folder arguments]
    B --> C[Start the scheduler]
    C --> D[Collect system information with psutil]
    D --> E[Scan running processes]
    E --> F[Create a timestamped log file]
    F --> G[Read email settings from config.ini]
    G --> H[Attach and send the report]
    H --> I[Wait for the next scheduled run]
    I --> D
```
🧰 Built With
- Python – application logic and automation
- psutil – system and process information
- schedule – periodic task scheduling
- os – directory and file-path operations
- time – timestamps and execution delays
- smtplib and EmailMessage – email delivery and attachments
- configparser – reading email configuration
- sys – command-line argument handling
📁 Project Structure
Automated-Platform-Surveillance-System/
│
├── PlatformSurveillance_Project.py   # Main monitoring application
├── config.ini                        # Email configuration (keep private)
├── Logs/                             # Created when the script runs
│   ├── Marvellous_YYYY-MM-DD_HH-MM-SS.log
│   └── ...
└── README.md
The log folder is created automatically when the supplied folder name does not already exist.

🚀 Getting Started
1. Clone the repository
git clone <your-repository-url>
cd Automated-Platform-Surveillance-System
2. Install the dependencies
pip install psutil schedule
3. Configure email delivery
Create a file named config.ini in the project directory:
[EMAIL]
sender = your_email@gmail.com
password = your_google_app_password
receiver = recipient@example.com
The script uses Gmail's SMTP SSL service. Use a Google App Password where required, not your regular account password.

🔐 Keep credentials safe: Add config.ini to .gitignore. Never publish your email password or app password in a public repository.

Example .gitignore entry:
config.ini
__pycache__/
*.pyc
Logs/
4. Run the application
python PlatformSurveillance_Project.py <interval> <log_folder>
Example:
python PlatformSurveillance_Project.py 30 Logs
This example schedules a monitoring run every 30 seconds and stores reports in the Logs folder.
5. View command help
python PlatformSurveillance_Project.py --h
or
python PlatformSurveillance_Project.py --u
To stop the continuously running scheduler, press Ctrl + C in the terminal.
📄 Inside Each Log Report
A generated report contains a timestamp and sections for:
- System summary: CPU core count and CPU utilization
- Memory summary: RAM utilization and total memory
- Network summary: total bytes sent and received, converted to MB
- Process details: process ID, name, username, status, CPU percentage and memory percentage
The report filename follows this pattern:
Marvellous_YYYY-MM-DD_HH-MM-SS.log
🧠 Python Concepts Practised
- Functions and modular programming
- Lists and dictionaries
- Iterating through running processes
- Command-line arguments
- File and directory handling
- Date and time formatting
- Scheduling repetitive tasks
- Configuration-file parsing
- Email composition and file attachments
- Exception handling for file and email operations
⚙️ Implementation Notes
- Interval unit: The current scheduler uses schedule.every(interval).seconds. Therefore, the interval argument is in seconds, even though the script's usage/help text describes it as minutes. Update the scheduler to .minutes if minute-based scheduling is intended.
- Monitoring scope: The current report records CPU, RAM, network counters and process information. Disk statistics are mentioned in the source comments/help text but are not currently written into the report.
- Email setup: Email delivery requires a valid [EMAIL] section in config.ini and working Gmail SMTP credentials.
🌱 Possible Enhancements
Ideas for future versions:
- Add disk usage and disk I/O statistics to each report.
- Add a command-line option to choose seconds or minutes.
- Export reports in CSV or JSON format.
- Add filters for selected processes or high resource usage.
- Improve error handling for processes that deny access or exit during scanning.
- Add unit tests and structured application logging.
🎯 Learning Outcome
This project provided hands-on practice in using Python to inspect system activity, automate recurring tasks, manage files, read configuration settings and send email reports. It demonstrates how standard Python modules and third-party libraries can be combined to build a practical command-line utility.
<div align="center">🛰️ Keep an eye on your system — one scheduled report at a time.
</div>
