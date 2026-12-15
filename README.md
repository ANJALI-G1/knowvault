# 📚 KnowVault – Personal Knowledge Space

**KnowVault** is a responsive personal knowledge management and productivity web application designed to help students and individuals organize their academic information, manage study plans, track daily activities, and keep important information in one place.

Instead of managing information across multiple notebooks and applications, KnowVault provides a centralized digital workspace where users can organize, search, prioritize, and back up their personal information.

## ✨ Features

### 📊 1. Dashboard
- Personalized greeting based on the time of day.
- Overview of total saved items.
- Priority items and active plans.
- Subject-wise overview.
- Monthly calendar with plan deadlines.
- Daily activity recording panel.

### 📖 2. Subject Management
- Create custom subjects.
- Rename and delete subjects.
- Organize information subject-wise.
- Add multiple notes or knowledge items under each subject.
- Reorder subjects.
- Mark important information as priority.

### 🎯 3. Plans & Goal Management
- Create personal study plans and goals.
- Break plans into smaller actionable tasks.
- Add target completion dates.
- Track task completion.
- Monitor overall plan progress through progress indicators.
- Identify overdue plans.

### ⏱️ 4. Daily Time Records
- Record daily activities.
- Organize activities into predefined time slots.
- Maintain a daily activity history.
- Delete records when no longer required.

### ⭐ 5. Priority Management
- Mark important information as priority.
- Access all prioritized information in one place.
- Remove items from the priority section whenever needed.

### 👤 6. Personal Information Management
Dedicated sections for maintaining:

- Personal details.
- Application-related questions and answers.
- Important links.
- Important notes.

### 🔍 7. Global Search
- Search across subjects and saved information.
- Find plans and notes using keywords.
- Quickly retrieve previously saved information.
- Keyboard shortcut: `Ctrl + K` (or `Cmd + K` on Mac).

### 💾 8. Data Backup & Recovery
- Export personal information as a JSON backup.
- Import previously exported JSON backups.
- Restore saved information when needed.
- Maintain control over personal data.

### 🌙 9. Dark & Light Mode
- Switch between dark and light themes.
- Theme preference is saved in the browser.

### 📱 10. Responsive Design
- Desktop-friendly interface.
- Mobile-responsive navigation.
- Adaptive layouts for different screen sizes.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive design |
| JavaScript | Application functionality and interactions |
| LocalStorage | Client-side data persistence |
| Google Fonts | DM Sans and Space Grotesk typography |

**Architecture:** Frontend-only web application using vanilla HTML, CSS, and JavaScript.

No external JavaScript framework or backend server is currently required.

---

## 📂 Project Structure

```text
KnowVault/
│
├── index.html
│
└── README.md
```

The application currently uses a single HTML file containing the interface, styling, and JavaScript functionality.

---

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, etc.).
- Git (optional, for cloning the repository).

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/KnowVault.git
```

**2. Navigate to the project directory**

```bash
cd KnowVault
```

**3. Run the application**

Simply open `index.html` in your browser.

Alternatively, run a local development server:

```bash
python -m http.server 8000
```

Open the following URL:

```text
http://localhost:8000
```

---

## 💾 Data Storage

KnowVault currently uses browser LocalStorage to store application data.

- Data is saved locally in the user's browser.
- Data persists across browser sessions on the same browser and origin.
- Users can export their information as JSON.
- Exported backups can be imported later to restore information.

**Important:** Clearing browser storage or using a different browser/device may result in inaccessible data unless a backup has been exported.

The current version does not include cloud synchronization, centralized database storage, or user authentication.

---

## 🔐 Privacy

KnowVault is currently a client-side application.

Personal information entered into the application is stored in the browser's LocalStorage rather than being sent to a custom backend server.

Users should regularly export their data to maintain backups.

---

## 🔮 Future Improvements

Some features that could be introduced in future versions:

- [ ] User authentication and individual student accounts.
- [ ] Cloud-based data storage and synchronization.
- [ ] AWS deployment using Amazon S3 and CloudFront.
- [ ] Backend integration using Node.js.
- [ ] Database integration using Amazon RDS.
- [ ] Subject-wise study analytics.
- [ ] Weekly and monthly productivity reports.
- [ ] Study reminders and notifications.
- [ ] PDF and CSV export options.
- [ ] Mobile application support.

---

## ☁️ Future AWS Deployment

The application can be extended and deployed using AWS services.

A potential architecture for a future cloud-enabled version:

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Host frontend static files |
| Amazon CloudFront | Content delivery |
| Amazon EC2 | Host backend application |
| Amazon RDS | Store application data |
| AWS Lambda | Event-driven background operations |
| Amazon CloudWatch | Application monitoring |

This architecture is a planned improvement, not part of the current implementation.

---

## 🎯 Project Objective

The main objective of KnowVault is to provide students and individuals with a simple and organized digital workspace to manage their knowledge, study plans, daily activities, and important information.

It aims to reduce information fragmentation and make personal knowledge easier to organize, access, and maintain.

---

## 👨‍💻 Author

Developed as a personal web development project.

**Project:** KnowVault – Personal Knowledge Space

**Technologies:** HTML | CSS | JavaScript

---

⭐ If you find this project useful, feel free to explore, fork, and improve it!
