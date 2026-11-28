# 🏦 BANKING MANAGEMENT SYSTEM USING INHERITANCE

<p align="center">

**A C# and .NET Console-Based Application**

**HCLTech .NET Training Program**

</p>

---

## 📌 PROJECT OVERVIEW

The **Banking Management System Using Inheritance** is a console-based application developed using C# and .NET as part of the HCLTech .NET Training Program.

This project demonstrates Object-Oriented Programming (OOP) concepts by implementing a banking system with regular bank accounts and savings accounts.

It covers important C# concepts such as **Inheritance, Method Overriding, Method Hiding, Encapsulation, Constructors, Static Methods, and Runtime Polymorphism.**

---

## ✨ FEATURES

- Create a bank account with an account number and initial balance.
- Create a savings account using inheritance.
- Calculate interest for regular and savings accounts.
- Display bank policies.
- Display account numbers.
- Demonstrate service charge functionality.
- Implement runtime polymorphism using a base-class reference.

---

## 💡 CONCEPTS DEMONSTRATED

| Concept | Description |
|---|---|
| **Inheritance** | SavingAccount inherits from BankAccount. |
| **Method Overriding** | CalculateInterest() is overridden in the derived class. |
| **Method Hiding** | BankPolicy() is separately defined in the derived class. |
| **Runtime Polymorphism** | A base-class reference calls the derived-class implementation. |
| **Encapsulation** | Private service-charge logic is accessed through a public method. |
| **Static Methods** | Bank policy methods are called using class names. |
| **Constructors** | Base and derived constructors initialize account details. |
| **Protected Members** | Balance and account number are accessible in derived classes. |

---

## 📂 PROJECT STRUCTURE

```text
BankingManagementSystem/
│
├── Program.cs
├── BankAccount.cs
├── SavingAccount.cs
├── BankingManagementSystem.csproj
└── README.md
```

### 📄 FILE DESCRIPTION

- **Program.cs:** Main entry point of the application and demonstration of banking operations.
- **BankAccount.cs:** Contains the base class with account details, interest calculation, bank policy, and service charge functionality.
- **SavingAccount.cs:** Contains the derived class with savings account-specific functionality.
- **.csproj:** Contains the project configuration for the .NET application.

---

## 🛠️ TECHNOLOGIES USED

- C#
- .NET 7.0
- Object-Oriented Programming (OOP)
- Visual Studio / Visual Studio Code

---

## ⚙️ REQUIREMENTS

- .NET 7 SDK or later
- Visual Studio 2022 or Visual Studio Code
- Basic knowledge of C#

---

## 🚀 GETTING STARTED

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

### 2. Navigate to the Project Directory

```bash
cd YOUR-REPOSITORY
```

### 3. Restore Dependencies

```bash
dotnet restore
```

### 4. Build the Project

```bash
dotnet build
```

### 5. Run the Application

```bash
dotnet run
```

---

## 💻 EXAMPLE OUTPUT

The application creates a regular bank account with a balance of 10,000 and a savings account with a balance of 2,000.

```text
1. BankAccount Interest
Bank Account Interest: 400

2. BankAccount Policy
Bank policy:maintain minimum balance

3. Bank Account Number
AccountNumber: BA101

4. Bank Account Service Charge
Bank service charge :100

5. Saving Account Interest
Saving Account Interest: 120

6. Saving Account Policy
Saving Account Policy: Maintain minimum balance.

7. Savings Account Number
AccountNumber: SA202

8. Savings Service Charge
Saving Account Service Charge: 100

9. Parent Service Charge
Bank service charge :100

10. Runtime Polymorphism
Saving Account Interest: 120
```

---

## 📊 INTEREST CALCULATION

The application uses different interest rates for regular and savings accounts.

| Account Type | Initial Balance | Interest Rate | Interest |
|---|---:|---:|---:|
| Bank Account | 10,000 | 4% | 400 |
| Savings Account | 2,000 | 6% | 120 |

**Interest Formula:**

```text
Interest = Balance × Interest Rate / 100
```

---

## 🎯 LEARNING OUTCOMES

Through this project, I learned:

- How inheritance allows code reusability.
- How to implement method overriding and method hiding.
- How runtime polymorphism works in C#.
- How constructors initialize base and derived classes.
- How access modifiers control data accessibility.
- How to implement encapsulation using private and public methods.
- How to organize a C# console application into multiple classes.

---

## 📝 CONCLUSION

This project helped me strengthen my understanding of C# and Object-Oriented Programming concepts through a practical banking application.

It demonstrates how inheritance and polymorphism can be used to build a simple and structured application.

---

<p align="center">

**Developed as part of the HCLTech .NET Training Program**

</p>
