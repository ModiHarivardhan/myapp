# 📧 AI Email Automation Agent

An AI-powered email automation workflow built using **n8n**, **Google Sheets**, **Google Drive**, **Gmail**, and **Google Gemini**.

The workflow automatically reads employee information from Google Sheets, retrieves the employee's documents from Google Drive, generates a professional email, attaches the required documents, sends the email, and updates the status in the spreadsheet.

---

# 🚀 Features

- Read employee details from Google Sheets
- Search employee document folders in Google Drive
- Automatically retrieve employee documents
- Download and attach PDF files
- Generate professional email content
- Send emails through Gmail
- Update email delivery status in Google Sheets
- Easy to customize for HR document verification workflows

---

# 🏗️ Workflow Architecture

```text
                Manual Trigger
                       │
                       ▼
          Google Sheets (Employee Data)
                       │
                       ▼
         Search Employee Folder (Google Drive)
                       │
                       ▼
        Retrieve Employee Documents
                       │
                       ▼
           Download PDF Attachments
                       │
                       ▼
      Generate Email (Gemini / Template)
                       │
                       ▼
             Gmail Send Email
                       │
                       ▼
      Update Status in Google Sheets
```

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| n8n | Workflow Automation |
| Google Sheets API | Employee Database |
| Google Drive API | Document Storage |
| Gmail API | Email Delivery |
| Google Gemini API | AI Email Generation |
| OAuth2 | Authentication |

---

# 📂 Project Structure

```
AI-Email-Automation-Agent/

│
├── README.md
├── workflow.json
├── screenshots/
├── assets/
└── sample-data/
```

---

# 📋 Google Sheet Format

| ID | Name | Email | FolderName | Status |
|----|------|-------|------------|--------|
|101|Hari|hari@example.com|101|Pending|
|102|John|john@example.com|102|Pending|
|103|Modi|modi@example.com|103|Pending|

---

# 📁 Google Drive Structure

```
Employee Documents/

│
├──101
│   ├── Resume.pdf
│   └── Passport.pdf
│
├──102
│   ├── Resume.pdf
│   └── Passport.pdf
│
└──103
    ├── Resume.pdf
    └── Passport.pdf
```

---

# 📧 Email Template

**Subject**

```
Verification Documents
```

**Body**

```
Dear {{Employee Name}},

I hope you are doing well.

Please find your verification documents attached to this email.

Kindly review the attached documents and let us know if any additional information is required.

Best Regards,

HR Team
```

---

# 🔄 Workflow Process

1. User starts the workflow manually.
2. Employee information is read from Google Sheets.
3. The employee's folder is located in Google Drive.
4. All required PDF documents are retrieved.
5. Documents are downloaded.
6. A professional email is prepared.
7. PDF documents are attached.
8. Email is sent through Gmail.
9. Google Sheet is updated with the delivery status.

---

# 🤖 AI Integration

Google Gemini can be used to generate personalized email content.

Example Prompt:

```
Write a professional HR email informing the employee that the requested verification documents are attached.

Employee Name:
{{Name}}

Keep the email concise and professional.
```

---

# 🔐 Authentication

The workflow requires OAuth2 authentication for:

- Google Sheets
- Google Drive
- Gmail
- Google Gemini API (optional)

---

# 📈 Future Improvements

- AI-generated personalized emails
- Automatic reminder emails
- Scheduled execution
- Email open tracking
- Error notifications
- Slack integration
- Microsoft Outlook support
- Multi-language email generation
- Dynamic attachment handling
- Dashboard with workflow analytics

---

# 💼 Real World Use Cases

- Employee document verification
- HR onboarding
- Internship document submission
- Offer letter distribution
- Training certificate delivery
- University admission document sharing
- Customer document automation

---

# ⚙️ Prerequisites

- n8n Cloud or Self-hosted n8n
- Google Account
- Google Sheets
- Google Drive
- Gmail Account
- Gemini API Key (Optional)

---

# ▶️ How to Run

1. Import the `workflow.json` into n8n.
2. Connect Google credentials.
3. Configure Google Sheets.
4. Configure Google Drive.
5. Configure Gmail.
6. (Optional) Add Gemini API credentials.
7. Execute the workflow.

---

# 📸 Screenshots

Add screenshots of:

- Workflow
- Google Sheet
- Google Drive Folder Structure
- Successful Email
- Execution Log

---

# 👨‍💻 Author

**Hari Vardhan Modi**

B.Tech – Computer Science and Engineering

Vardhaman College of Engineering

GitHub: https://github.com/ModiHarivardhan

---

# 📄 License

This project is intended for educational purposes and internship demonstrations.
