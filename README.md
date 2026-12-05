<div align="center">

<!-- Animated Custom Hero Banner -->
<img src="./.github/assets/hero.svg" alt="Student Management System — C# Windows Forms & SQL Server" width="100%" />

<br/>

<!-- Animated Typing Tagline -->
<a href="https://github.com/ShelumHansana/Student-Management-System">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2600&pause=1000&color=38BDF8&center=true&vCenter=true&repeat=true&width=780&height=38&lines=Role-Based+Desktop+Academic+Suite+(Teacher+%E2%80%A2+Student+%E2%80%A2+Parent);Built+with+C%23+.NET+Windows+Forms+%26+Microsoft+SQL+Server;Auto-Sequential+Index+Generator+%2B+Index-Verified+Parent+Signup;6-Subject+Academic+Mark+Sheets%2C+Built-In+Calculator+%26+Notes+CRUD" alt="Student Management System Highlights" />
</a>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-38BDF8?style=for-the-badge" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white" alt="C#" />
  <img src="https://img.shields.io/badge/.NET_Framework-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET Framework" />
  <img src="https://img.shields.io/badge/Windows_Forms-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="WinForms" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server" />
</p>

<p align="center">
  <a href="#-overview">🔍 Overview</a> •
  <a href="#-role-portals--features">✨ Features</a> •
  <a href="#-architecture">🏗️ Architecture</a> •
  <a href="#-database-schema">🗄️ ER Schema</a> •
  <a href="#-getting-started">🚀 Getting Started</a> •
  <a href="#-project-structure">📂 Project Structure</a>
</p>

</div>

---

## 🔍 Overview

The **Student Management System** is a multi-role Windows desktop application developed as the **IT Diploma Final Project at ESOFT Metro Campus**. Engineered with **C# Windows Forms (`.NET Framework`)** and **Microsoft SQL Server (`ADO.NET`)**, it replaces paper-heavy school workflows with dedicated, authenticated portals for **Teachers**, **Students**, and **Parents**.

---

## ✨ Role Portals & Features

| 👨‍🏫 **Teacher Portal** | 🎒 **Student Portal** | 👨‍👩‍👧 **Parent Portal** |
| :--- | :--- | :--- |
| Full Student Registration (`CRUD`) | Index-Verified Account Registration | Index-Verified Parent Registration & Agreement |
| Auto-Sequential Index IDs (`SIst000001`…) | View 6-Subject Academic Mark Sheets | Real-Time Child Mark Sheet Inspection |
| Search & Filter Records via `DataGridView` | Automatic Total & Percentage Calculation | Date-Indexed Personal Notes (`Save`/`Search`/`Delete`) |
| 6-Subject Term Marks Entry & Updates | Built-In Arithmetic Calculator & Notes CRUD | Dedicated Secure Login Portal |

### Key Engineering Highlights
- 🔐 **Index-Gated Onboarding** — `IndexNoCheckerforStudent` and `IdexNoCheckerforParent` verify that an official teacher-issued student index exists in SQL Server before allowing Student or Parent account creation.
- 🔢 **Sequential Index Generator** — Automatically generates formatted, collision-free student index numbers (`SIst000001`, `SIst000002`, …).
- 📊 **6-Subject Academic Tracking** — Stores and evaluates marks across **Mathematics, Science, Sinhala, Buddhism, History, and English**.
- ✅ **Strict Form Validation** — Validates NIC format, phone numbers, gender selection, and password visibility toggles across all forms.

---

## 🏗️ Architecture

```mermaid
flowchart TB
    subgraph UI["🖥️ Presentation Layer (C# Windows Forms — EsoftProject)"]
        Home["Home Portal Selector"]
        T["Teacher Login • Registration • Marks Entry"]
        S["Student Index Checker • Login • Marks • Calculator"]
        P["Parent Index Checker • Agreement • Login • Marks & Notes"]
    end

    subgraph Logic["⚙️ Application & Validation Layer"]
        Auth["Role Authentication & Index Verification"]
        IDGen["Sequential Index Generator (SIst######)"]
        CRUD["Student, Marks & Notes Controllers"]
        Calc["Built-In Calculator Engine"]
    end

    subgraph DB["💾 Data Layer (ADO.NET)"]
        SQL[("Microsoft SQL Server\n(7 Relational Tables)")]
    end

    Home --> T & S & P
    T --> Auth & IDGen & CRUD
    S --> Auth & CRUD & Calc
    P --> Auth & CRUD
    Auth & IDGen & CRUD --> SQL
```

---

## 🗄️ Database Schema

Backed by **7 relational tables** in Microsoft SQL Server:

```mermaid
erDiagram
    TeacherLogin {
        int ID PK
        string Username
        string Password
    }
    StudentRegistration {
        int ID PK
        string IndexNo UK
        string FullName
        string NIC
        string Gender
        string Address
        string PhoneNo
    }
    StudentSignup {
        int ID PK
        string IndexNo FK
        string Username
        string Password
    }
    ParentSignup {
        int ID PK
        string IndexNo FK
        string Username
        string Password
    }
    StudentMarks {
        int ID PK
        string IndexNo FK
        int Mathematics
        int Science
        int Sinhala
        int Buddhism
        int History
        int English
    }
    StudentNotes {
        int ID PK
        string IndexNo FK
        date NoteDate
        string NoteContent
    }
    ParentNotes {
        int ID PK
        string IndexNo FK
        date NoteDate
        string NoteContent
    }

    TeacherLogin ||--o{ StudentRegistration : "registers"
    StudentRegistration ||--o| StudentMarks : "has"
    StudentRegistration ||--o| StudentSignup : "verifies"
    StudentRegistration ||--o| ParentSignup : "verifies"
    StudentRegistration ||--o{ StudentNotes : "authors"
    StudentRegistration ||--o{ ParentNotes : "linked"
```

---

## 🚀 Getting Started

### Prerequisites
- **Visual Studio 2019 / 2022** with `.NET Desktop Development` workload
- **Microsoft SQL Server 2017+** (Express or Developer Edition) & **SSMS**
- **.NET Framework 4.7+**

### Setup & Run
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/ShelumHansana/Student-Management-System.git
   cd Student-Management-System
   ```
2. **Configure SQL Server:** Create the database in SSMS matching the 7-table schema above and update the `Data Source` connection string inside `EsoftProject/App.config` (and form data connections if pointing to a custom SQL instance).
3. **Launch in Visual Studio:** Open **`EsoftProject.sln`**, build the solution (`Ctrl + Shift + B`), and press **`F5`** to run.

---

## 📂 Project Structure

```text
Student-Management-System/
├── EsoftProject.sln                        # Visual Studio Solution file
├── LICENSE                                 # MIT License
└── EsoftProject/                           # Main C# Windows Forms Project
    ├── Program.cs                          # Application entry point
    ├── App.config                          # Runtime & SQL connection settings
    ├── Home.cs                             # Role selection landing screen
    ├── Login Teacher.cs                    # Teacher portal authentication
    ├── RegisterationForm.cs                # Student CRUD & auto-index generator
    ├── MarksEnterTeacher.cs                # 6-subject academic marks entry
    ├── IndexNoCheckerforStudent.cs         # Student index verification gate
    ├── Login Student.cs                    # Student authentication & signup
    ├── StudentMenu.cs / StudentMarks.cs    # Student dashboard & grade viewer
    ├── Calculator.cs                       # Built-in student utility calculator
    ├── IdexNoCheckerforParent.cs           # Parent index verification gate
    ├── AgreementforParent.cs               # Parent onboarding agreement
    ├── ParentRegister.cs / Login Parent.cs # Parent signup & authentication
    ├── ParentMenu.cs / MarksParent.cs      # Parent progress viewer
    └── ParentNote.cs                       # Date-based parent notes CRUD
```

---

## 📄 License

Distributed under the **MIT License** — see [`LICENSE`](LICENSE) for details.

<div align="center">

<br/>

**Built with ❤️ by [Shelum Hansana](https://github.com/ShelumHansana)**  
*IT Diploma Final Project — ESOFT Metro Campus*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:060c1a,50:0f1d3a,100:38bdf8&height=110&section=footer" width="100%" alt="Footer" />

</div>
