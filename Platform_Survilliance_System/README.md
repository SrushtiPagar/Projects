Automated Platform Surveillance System
A Python-based system monitoring and automation utility that periodically collects system and process information, writes a timestamped log file, and emails the generated report as an attachment.

The project demonstrates practical use of Python system utilities, process monitoring with psutil, scheduled task execution, file handling, command-line arguments, and email automation.
Features
- System monitoring: Collects CPU usage, CPU core count, RAM usage, and total RAM.
- Network statistics: Records cumulative data sent and received by the system at the time the report is generated.
- Process monitoring: Captures details of running processes, including PID, process name, username, status, CPU usage, and memory usage.
- Automated scheduling: Runs the monitoring and reporting task repeatedly at a user-configured interval.
- Timestamped log files: Creates a separate .log report for each scheduled execution.
- Email reporting: Sends the generated log file to a configured recipient as an email attachment using Gmail SMTP over SSL.
- Command-line interface: Accepts the scheduling interval and output folder as command-line arguments, and provides basic help and usage options.
Technologies and Libraries
- Python 3
- psutil — system and process information
- schedule — periodic task scheduling
- os and sys — directory operations and command-line arguments
- time — timestamps and execution delays
- configparser — reads email settings from config.ini
- smtplib and email.message — sends email with the log file attached
Project Structure
Automated-Platform-Surveillance-System/
│
├── PlatformSurveillance_Project.py
├── config.ini                 # Local email configuration; do not commit credentials
└── Logs/                      # Example output folder; created when the script runs
    ├── Marvellous_YYYY-MM-DD_HH-MM-SS.log
    └── ...
The log folder name is supplied when starting the program. Logs/ is shown as an example.
Requirements
- Python 3 installed on your system
- A Gmail account configured to use an App Password for SMTP authentication
- Internet access for email delivery
Install the required third-party packages:
python -m pip install psutil schedule
The other modules used by the script are part of Python's standard library.
Email Configuration
Create a file named config.ini in the same directory as PlatformSurveillance_Project.py.
[EMAIL]
sender = your_email@gmail.com
password = your_gmail_app_password
receiver = recipient_email@example.com
The script reads the sender, password, and receiver values from this file. It connects to smtp.gmail.com using SSL on port 465.

Security: Use a Gmail App Password where required. Do not put a real password in the README, source code, screenshots, or a public repository. Add config.ini to .gitignore before committing the project.

Example .gitignore entry:
config.ini
__pycache__/
*.pyc
How to Run
Open a terminal in the project directory.
1. Start the scheduled monitoring task
python PlatformSurveillance_Project.py <interval> <log_folder>
For example, to generate a report every 60 seconds and save the logs in a folder named Logs:
python PlatformSurveillance_Project.py 60 Logs
The program continues running and checks for scheduled tasks until you stop it with Ctrl + C.
2. View help
python PlatformSurveillance_Project.py --h
3. View usage information
python PlatformSurveillance_Project.py --u
Important note about the interval
In the current source code, the scheduler uses schedule.every(interval).seconds. Therefore, the interval argument is interpreted in seconds, even though the usage/help text describes it as minutes. For example, 60 means 60 seconds. Update the scheduler to .minutes and revise the help text if you intend the argument to represent minutes.
What the Log Contains
Each execution creates a timestamped file with a name similar to:
Marvellous_2026-07-27_10-30-00.log
The report includes:
- Timestamp when the report was created
- Number of CPU cores and current CPU usage
- RAM usage percentage and total RAM
- Cumulative network bytes sent and received, displayed in MB
- Running-process details: PID, name, username, status, CPU percentage, and memory percentage
A new log file is generated for each scheduled execution.
How It Works
1. The program reads the interval and log-folder name from command-line arguments.
2. The scheduler calls the monitoring function at the configured interval.
3. The program collects system statistics with psutil.
4. It scans running processes and gathers selected process attributes.
5. It writes the collected information into a timestamped log file.
6. It reads the email settings from config.ini and sends the generated log as an attachment.
Main Functions
Function	Purpose
ProcessScan()	Iterates over running processes and collects process attributes and CPU/memory percentages.
SendEmail(...)	Builds an email, attaches the generated log file, and sends it using Gmail SMTP over SSL.
PlatformServillience(FolderName)	Creates or validates the output folder, gathers system information, writes the log, and triggers email delivery.
main()	Handles command-line options and starts the repeating scheduled task.


Concepts Demonstrated
- Python functions and modular programming
- Lists and dictionaries
- Iterating over running processes
- System and process monitoring with psutil
- Command-line argument handling
- File and directory operations
- Timestamp formatting
- Periodic task scheduling
- Reading configuration from an INI file
- Sending emails and attaching files
- Basic exception handling for file and email operations
Learning Outcomes
This project provides practical experience in collecting system and process metrics, automating recurring tasks, generating timestamped reports, working with configuration files, and sending reports through email. It shows how Python can be used to build a command-line utility for basic system monitoring and administrative reporting.
Notes
- The network figures recorded by the script are cumulative counters reported by the operating system at the time of collection; they are not per-interval network usage calculations.
- Email delivery requires valid configuration values and working SMTP access.
- The program is designed to keep running until interrupted by the user.
