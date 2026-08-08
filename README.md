# DVLD 3-Tier Project

## 📌 About the Project
A desktop application built using C# and .NET Windows Forms to manage driving licenses and related operations, structured using a clean **3-Tier Architecture**.

---

## 🏗️ Architecture & Structure
The project is divided into three main layers:
1. **DVLD UI:** The presentation layer containing Windows Forms and user interface components.
2. **DVLD.BusinessLayer:** The middle layer responsible for handling business logic and rules.
3. **DVLD.DataAccessLayer:** The data layer responsible for communicating directly with the database.

---

## 🛠️ Key Components & Libraries Used
* **`System.Configuration`**: Used to securely read the database connection string from the configuration file (`App.config`).
* **`System.Transactions`**: Used to manage database transactions and ensure data integrity across operations.
* **`Newtonsoft.Json`**: Used for handling JSON data serialization and parsing.

---

## 🚀 Getting Started
1. Clone the repository:
   ```bash
   git clone [https://github.com/Lama-hup-Coder/DVLD3TierProject.git](https://github.com/Lama-hup-Coder/DVLD3TierProject.git)
