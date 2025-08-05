# 🎓 StudentMasterDetailCRUDSPA

![.NET](https://img.shields.io/badge/.NET%20Core-ASP.NET%20MVC-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)

An ASP.NET Core MVC Single Page Application (SPA) demonstrating a **Master-Details CRUD** pattern. It manages students (master) and their associated modules (details) using AJAX-based partial views in modal dialogs.

---

## ✨ Key Features

- ✅ **Student Management**: Add, edit, delete, and view students.
- ✅ **Master-Details**: Manage a one-to-many relationship between `Student` and `Module`.
- ✅ **SPA Behavior**: Uses AJAX + jQuery to load modals & submit forms without page reload.
- ✅ **Modal Forms**: Partial views rendered in Bootstrap modals.
- ✅ **Dynamic Module Fields**: Add/remove module input rows dynamically using JavaScript.
- ✅ **Profile Upload**: Upload and display profile pictures.
- ✅ **Repository Pattern**: Clean abstraction of data access logic.
- ✅ **Dependency Injection**: Uses built-in ASP.NET Core DI.

---

## 🛠️ Technologies Used

| Layer        | Tech Stack                                |
|--------------|--------------------------------------------|
| **Frontend** | HTML, CSS, Bootstrap, jQuery, Razor Views |
| **Backend**  | ASP.NET Core MVC (C#), Entity Framework Core |
| **Database** | SQL Server (or any supported by EF Core)  |
| **Architecture** | MVC, Repository Pattern, Dependency Injection |

---

## 🚀 Getting Started

### 🧱 Prerequisites

- [.NET SDK 6 or later](https://dotnet.microsoft.com/download)
- SQL Server or LocalDB

---

### 📦 Clone and Run

```bash
git clone https://github.com/mdshohagkhan/StudentMasterDetailCRUDSPA.git
cd StudentMasterDetailCRUDSPA

dotnet restore
dotnet ef database update
dotnet run
Open your browser and go to:
📍 https://localhost:5001 or http://localhost:5000
🗂️ Project Structure (Simplified)
StudentMasterDetailCRUDSPA/
│
├── Controllers/
│   └── StudentsController.cs
│
├── Models/
│   ├── Student.cs
│   └── Module.cs
│
├── ViewModels/
│   └── StudentViewModel.cs
│
├── Views/
│   ├── Home/Index.cshtml
│   └── Students/_CreateStudentPartial.cshtml
│
├── wwwroot/
│   └── images/
│
├── Data/
│   └── ApplicationDbContext.cs
│
├── Interfaces/
│   └── IStudentRepository.cs
│
├── Repositories/
│   └── StudentRepository.cs
│
└── ...
