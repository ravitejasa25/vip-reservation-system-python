# 🎬 VIP Entry System

A Streamlit-based VIP entry management application designed to simulate a secure entry system for a movie pre-release event.

The application validates VIP passes, verifies special guest status, and determines whether a guest receives front-row access.

## ✨ Features

* 🎟️ VIP pass validation
* 🔐 Security checkpoint for guest entry
* ⭐ Special guest verification
* 👑 Front-row access decision
* 🔄 Prevention of repeated VIP pass usage
* 📊 Live event dashboard
* 📝 Security entry log
* 🔢 Total VIP passes tracking
* ✅ Verified entries tracking
* ⭐ Special guest pass tracking
* 🎫 Remaining pass tracking
* 🔄 Reset event security option
* 🌙 Dark-themed interactive Streamlit interface

## 🔄 Security Decision Flow

The application follows a four-step security process:

```text
🎟️ VIP Pass
      ↓
🔍 Validate Pass
      ↓
⭐ Verify Special Guest
      ↓
👑 Access Decision
      ↓
Front Row / Denied
```

The system checks whether the entered VIP pass is valid, whether it has already been used, and whether the guest qualifies as a registered special guest before making the final access decision.

## 🖥️ Application Sections

### 🎬 Movie Event

Displays information about the movie pre-release event and front-row access.

### 🛡️ Security Validation

Provides the main security checkpoint where the security team can:

* Enter the VIP Pass ID
* Enter the guest name
* Indicate whether the guest is claiming special guest status
* Verify the pass and determine access

### 🔐 Security Decision Flow

Displays the four stages of the entry verification process:

1. VIP Pass
2. Validate
3. Special Guest
4. Decision

### 📊 Live Event Dashboard

Displays real-time event statistics including:

* Total VIP Passes
* Verified Entries
* Special Guest Passes
* Remaining Passes

### 📝 Security Entry Log

Records verified guest entries and displays information such as:

* Guest name
* Pass ID
* VIP pass status
* Special guest status
* Final access decision

## 🛠️ Tech Stack

* **Python**
* **Streamlit**
* **Streamlit Components**

## 📂 Project Structure

```text
vip-reservation-system-python/
│
├── app.py
└── README.md
```

## 🚀 Installation

Make sure Python 3.10 or later is installed.

Install Streamlit:

```bash
pip install streamlit
```

## ▶️ Run the Application

Open a terminal in the project directory and run:

```bash
streamlit run app.py
```

The application will open in your browser at:

```text
http://localhost:8501
```

## 🎯 Purpose

This project demonstrates how Python and Streamlit can be used to build an interactive security validation system with real-time status tracking and a simple decision-making workflow.

## 👨‍💻 Author

**Ravi Tejas**

GitHub: [@ravitejasa25](https://github.com/ravitejasa25)
