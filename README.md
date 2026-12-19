# 🌾 Farm Help – Agricultural Equipment Rental System

## 📌 About the Project

Farm Help is a Python-based desktop application developed to help farmers access agricultural equipment rental services. The application provides a platform where users can register, log in, browse available equipment, add rental products, and manage their shopping cart.

The application uses PyQt5 for its graphical user interface and Firebase Firestore for storing user and rental information.

## ✨ Features

- **User Registration:** Create a new account with personal details.
- **User Login:** Login using registered credentials.
- **Equipment Browsing:** View available agricultural equipment.
- **Add Rental Equipment:** Submit equipment details, quantity, price, and contact information.
- **Shopping Cart:** Add and remove equipment from the cart.
- **Price Calculation:** Calculate the total price of selected items.
- **User Profile:** View user profile information.
- **Firebase Integration:** Store and retrieve user and equipment records using Firestore.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyQt5 | Desktop graphical user interface |
| Firebase Firestore | Cloud database |
| JSON | Local cart and data configuration |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
farm-help/
│
├── assets/
│   ├── images/
│   └── setup/
│
├── src/
│   ├── sign_in.py
│   ├── home.py
│   ├── add_rental.py
│   ├── cart.py
│   └── profile_page.py
│
├── .gitignore
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/nitin0103/farm-equipment-rental-system.git
```

### 2. Navigate to the project directory

```bash
cd farm-equipment-rental-system
```

### 3. Install dependencies

```bash
pip install PyQt5 firebase-admin colorama
```

### 4. Configure Firebase

- Create a Firebase project.
- Enable Cloud Firestore.
- Configure a Firebase service account securely.
- Update the application to load credentials from a secure configuration or environment variable.
- Do not upload Firebase private keys to GitHub.

### 5. Run the application

```bash
python src/sign_in.py
```

Make sure the required image assets and Firebase configuration are available.

## 📚 Concepts Learned

- Python Object-Oriented Programming
- Classes and Objects
- Functions and Modules
- GUI Development using PyQt5
- Firebase Firestore Integration
- Database Operations
- JSON Data Handling
- Event Handling and Input Validation

## 🎯 Project Objective

The main objective of Farm Help is to provide a convenient desktop platform for farmers to access agricultural equipment rental services and manage rental-related information.

## 👨‍💻 Developer

**Nitin Munde**

Electronics and Telecommunication Engineering Graduate

GitHub: https://github.com/nitin0103

Portfolio: https://nitin0103.github.io/

---

*Developed as an academic project to explore Python GUI development and Firebase database integration.*
