# Employee Management System using Spring IoC

## 📌 Project Description
This project is a simple **Spring Core application** that demonstrates the concept of **Inversion of Control (IoC)** and **Dependency Injection (DI)** using XML configuration.

It manages basic Employee and Address details and showcases how objects are created and injected by the Spring container.

---

## 🚀 Features
- Spring IoC Container usage
- Constructor Injection
- Setter Injection
- XML-based configuration
- Layered architecture (POJO → Service → Main)

---

## 🛠️ Technologies Used
- Java
- Spring Core (IoC)
- XML Configuration
- Eclipse / IntelliJ IDEA

---

## 📂 Project Structure
src/
├── Address.java
├── Employee.java
├── EmployeeService.java
├── EmployeeServiceImpl.java
├── TestApp.java
└── applicationContext.xml

---

## ⚙️ Dependency Injection Details

### ✔ Constructor Injection
- Used to inject the **Address object into Employee**

### ✔ Setter Injection
- Used to inject primitive values like:
  - id
  - name
  - email
  - age
  - salary

---

## 🔧 Configuration (applicationContext.xml)
- Defines all beans:
  - Address Bean
  - Employee Bean
  - EmployeeService Bean
- Uses:
  - `<constructor-arg>` for constructor injection
  - `<property>` for setter injection

---

## ▶️ How to Run the Project

1. Clone or download the project
2. Open in Eclipse / IntelliJ
3. Add Spring Core libraries (if not added)
4. Run `TestApp.java`

---

## 📌 Expected Output
Employee Added:
Employee ID: 101
Name: Mike
Email: mike@gmail.com

Age: 28
Salary: 60000
City: Bangalore
State: Karnataka
Country: India
Pincode: 560001

Employee Details:
Employee ID: 101
Name: Mike
Email: mike@gmail.com

Age: 28
Salary: 60000
City: Bangalore
State: Karnataka
Country: India
Pincode: 560001


---

## 💡 Key Concepts Explained

### 🔹 Inversion of Control (IoC)
Spring container controls object creation instead of the programmer.

### 🔹 Dependency Injection (DI)
Objects are provided with their dependencies instead of creating them manually.
