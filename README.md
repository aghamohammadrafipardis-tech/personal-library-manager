
# 📚 Personal Library Manager

A desktop-based Personal Library Management System developed using **C# and Windows Forms** as a university final project.

The application allows users to create personal accounts, manage their book collections, search for books, track reading status, and generate statistical reports through a graphical user interface.

## 🎯 Problem

Managing a personal book collection can become difficult as the number of books grows. Keeping track of book details, reading progress, ratings, and personal notes manually can be time-consuming.

**Personal Library Manager** provides a centralized desktop application that helps users organize their collections, manage book information, and monitor their reading activity.

## 🛠️ Project Workflow

1. **User Registration:** Users create personal accounts.
2. **Authentication:** Users log in using their credentials.
3. **Book Management:** Users add, view, update, and delete books.
4. **Book Search:** Users search their personal collections.
5. **Library Organization:** Books are associated with individual user accounts.
6. **Statistical Reports:** The application generates reports about the book collection.
7. **Data Persistence:** Book and account information is stored in local files.

## 🏆 Results

The project delivers a desktop application with the following capabilities:

- User registration and login.
- Personalized book collection management.
- Book CRUD operations.
- Book search functionality.
- Reading status and rating management.
- Statistical reports.
- CSV-based data storage.
- Password hashing.

No quantitative performance benchmarks were evaluated because this is a software application rather than a predictive model.

## 💡 Key Takeaways

- Understanding Object-Oriented Programming (OOP) principles in C#.
- Developing desktop applications using Windows Forms.
- Implementing CRUD operations.
- Working with file handling and CSV-based data persistence.
- Implementing user authentication.
- Developing search and reporting functionality.
- Using Git and GitHub for version control.
- Collaborating on a university software development project.

## ⚠️ Limitations

- Data is stored in local files instead of a centralized database.
- MD5 is used for password hashing, which is not suitable for production-level security.
- The application is designed for Windows environments.
- CSV-based storage has limitations compared with relational databases.
- No cloud synchronization or multi-device access is available.

## 🛠️ Technologies Used

- **C#** – Main programming language.
- **.NET 8** – Application framework.
- **Windows Forms (WinForms)** – Graphical User Interface.
- **LINQ** – Data querying and filtering.
- **CSV & TXT Files** – Local data storage.
- **MD5** – Password hashing implementation.
- **Git** – Version control.
- **GitHub** – Project hosting and collaboration.

## ⚙️ Installation & Usage

### Prerequisites

- Windows operating system.
- .NET 8 SDK.
- Visual Studio 2022 or a compatible .NET development environment.

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/personal-library-manager.git
```

### 2. Navigate to the Project Directory

```bash
cd personal-library-manager
```

### 3. Restore Dependencies

```bash
dotnet restore uni-project.csproj
```

### 4. Build the Project

```bash
dotnet build uni-project.csproj
```

## 📖 What I Learned

Through developing this project, I gained practical experience in:

- Building desktop applications with C# and Windows Forms.
- Applying Object-Oriented Programming concepts.
- Designing graphical user interfaces.
- Managing application data using CSV and text files.
- Implementing authentication and user registration.
- Developing CRUD operations and search functionality.
- Generating statistical reports.
- Organizing a multi-form desktop application.
- Collaborating using Git and GitHub.

## 🚀 Future Improvements

- Replace CSV and text-file storage with SQLite or SQL Server.
- Improve password security using Argon2 or BCrypt.
- Add advanced filtering and sorting options.
- Introduce book categories and custom tags.
- Add reading progress tracking and reading goals.
- Implement book recommendations.
- Improve the user interface.
- Add data backup and restore functionality.
- Support exporting reports in PDF and Excel formats.

## 📁 Project Structure

```text
personal-library-manager/
│
├── Properties/
│
├── Book.cs
├── CreateOrUpdateBook.cs
├── CreateOrUpdateBook.Designer.cs
├── CreateOrUpdateBook.resx
│
├── LoginForm.cs
├── loginForm.Designer.cs
├── loginForm.resx
│
├── SignupForm.cs
├── signupForm.Designer.cs
├── signupForm.resx
│
├── MainForm.cs
├── MainForm.Designer.cs
├── MainForm.resx
│
├── Search.cs
├── search.Designer.cs
├── search.resx
│
├── Report.cs
├── Report.Designer.cs
├── Report.resx
│
├── Program.cs
├── utils.cs
│
├── uni-project.csproj
├── uni-project.slnx
├── .gitignore
└── README.md
```

**Note:** `library.csv` and `users.txt` are used for local data storage at runtime.

## ▶️ How to Run

Run the application using the .NET CLI:

```bash
dotnet run --project uni-project.csproj
```

Alternatively:

1. Open `uni-project.slnx` in Visual Studio.
2. Restore the project dependencies.
3. Build the solution.
4. Run the application.

## 👩‍💻 Author

**Pardis Aghamohammadrafi**

**Ali Akbar Farmanara**

⭐ This project was developed collaboratively as a university final project.
