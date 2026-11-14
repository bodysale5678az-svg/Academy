# 🎓 Academy — Student Management System

A **Student Management** web application built with **ASP.NET Core MVC** and **Entity Framework Core**.

---

## ✨ Features

- 📋 Full **CRUD** for students
- 🧩 **ViewModel** layer (`StudentViewModel`) to separate the view model from the entity
- 🗄️ **EF Core Migrations** for database versioning
- ✅ Server-side validation

---

## 🏗️ Project Structure

```
Academy/
├── Controllers/     → HomeController, StudentController
├── Models/          → Student entity
├── ViewModel/       → StudentViewModel
├── Views/           → Razor views (Student, Home, Shared)
├── Migrations/      → EF Core migrations
└── AcademyDbContext → EF Core database context
```

---

## 🛠️ Tech Stack

![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=c-sharp&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)

---

## 🚀 Getting Started

```bash
dotnet restore
dotnet ef database update
dotnet run
```

---

## 👤 Author

**Mahmoud Saleh** — [@bodysale5678az-svg](https://github.com/bodysale5678az-svg)
