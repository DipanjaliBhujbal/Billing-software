🧾 Billing Software – Inventory & Billing Management System

A comprehensive desktop billing and inventory management application built using Python and Tkinter, designed for small to medium retail businesses. The software supports billing, inventory tracking, employee management, barcode handling, and receipt printing with a modern UI.

🚀 Features
🧾 Billing & Invoicing

Generate professional invoices

GST-supported billing

Automatic tax calculations

Receipt printing using ESC/POS commands

📦 Inventory Management

Add, edit, and delete products

Track stock levels and pricing

Barcode generation and scanning support

👥 Employee Management

Manage employee records

Role-based access (Admin / Staff)

🖨 Barcode & Printing

Barcode generation for products

Barcode scanning support

Thermal receipt printing (ESC/POS)

📊 Data Management

Export reports and data to CSV

SQLite database for reliable local storage

⚙ Configuration

Customizable store details

GSTIN, address, and contact settings

Billing and barcode preferences

🎨 User Interface

Clean and modern Tkinter UI

Responsive desktop layout

Professional styling

🖼 Screenshots

Screenshots are available in the assets/ directory, including:

Admin login

Product management

Employee management

Billing interface

Reports and settings

🛠 Tech Stack

Python 3

Tkinter – GUI framework

SQLite – Local database

Pillow – Image processing

win32api / win32print – Windows printing support

PyInstaller – Executable generation

📁 Project Structure
Billing-Software/
├── app.py                 # Main application entry point
├── custom_generators.py   # Barcode, sticker & receipt generators
├── config.json            # Store & billing configuration
├── requirements.txt       # Python dependencies
├── Database/
│   └── store.db           # SQLite database
├── assets/                # UI images & screenshots
├── logs/                  # Application logs
├── build/                 # PyInstaller build files
└── dist/                  # Generated executable

🚀 Getting Started
✅ Prerequisites

Python 3.7 or higher

Windows OS (uses Windows-specific APIs)

📥 Installation
1️⃣ Clone the Repository
git clone https://github.com/yourusername/Billing-Software.git
cd Billing-Software

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run the Application
python app.py

📦 Dependencies

Pillow==10.0.1 – Image processing

tkinter – GUI framework (comes with Python)

sqlite3 – Database (built-in)

pywin32 – Windows printing & system APIs

⚙ Configuration

Edit the config.json file to customize:

Store name & GSTIN

Address & contact details

Barcode configuration

Billing preferences

🗄 Database

The application uses SQLite (Database/store.db) to store:

Product details

Sales & invoices

Employee records

Transaction history

🏗 Build Executable (Windows)

To generate a standalone .exe file:

pyinstaller app.spec


The executable will be available in the dist/ directory.

🧑‍💼 Usage Guide

Admin Login – Access all management features

Product Management – Add/edit products with barcode support

Billing – Create invoices and process sales

Reports – View sales and inventory reports

Settings – Configure store preferences

🤝 Contributing

Contributions are welcome!

Fork the repository

Create a feature branch

git checkout -b feature/NewFeature


Commit your changes

git commit -m "Add NewFeature"


Push to the branch

git push origin feature/NewFeature


Open a Pull Request
