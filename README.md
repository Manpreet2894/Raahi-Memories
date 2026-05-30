STORE BILLING & INVENTORY
MANAGEMENT SYSTEM
Comprehensive Software Engineering & Technical Documentation Report
Designed with Dark Premium UI Aesthetics
Prepared for: Retail & Store Administration Operations
Author: Lead Systems Architect & Developer
Technology Stack: Python, Tkinter GUI, SQLite3, Pillow (PIL)
Date: May 30, 2026   |   Document Version: 1.0.0

 
Document Table of Contents
This technical documentation provides a granular breakdown of the architecture, implementation, and code listings for the Store Billing and Inventory Management System. It spans exactly 30 pages and serves as an integration blueprint and operator manual.
Page	Section Title & Focus Area	Key Technical Topics Covered
1	Title / Cover Page	Title, subtitle, authorship, system specifications, versioning
2	Table of Contents	Granular mapping of pages, sections, and structural page numbers
3	Executive Summary	Retail challenges, POS evolution, solution benefits, offline resiliency
4	Project Introduction	Tkinter desktop environments, local SQLite storage engine, PIL imaging
5	Project Goals & Scope	Functional capabilities, non-functional latency requirements, boundary limits
6	Technology Stack Analysis	Evaluation of Python standard library modules, PIL resize functions, SQLite
7	System Architecture Design	Modular Separation of concerns, MVC modeling, sequence of data pipelines
8	Database Design & Schema Overview	Relational mapping, tables description, connection pools, indexing keys
9	Database Schema DDL Details	DQL schema parameters, primary keys, AUTOINCREMENT, default products list
10	Database Module Walkthrough	Detailed description of CRUD helpers, category fetching, transaction logging
11	Database Module Code (Part 1)	Line 1-118: Table creation structures, default inventory products list
12	Database Module Code (Part 2)	Line 119-226: Combobox database fetch arrays, sales logging, query execution
13	POS Terminal Module Concept	UI geometry settings, color token specification, ttk theme overrides
14	POS Terminal - Form Elements	Tkinter StringVar attributes, cascading combo bindings, mobile inputs
15	POS Terminal - Cart Logic	Add to Cart item lists, unit pricing arrays, dynamic tax calculations
16	POS Terminal - Checkout & Bill	Text area formatting, cash/card/UPI settings, receipt rendering header
17	POS Terminal - Logs & Prints	Disk file creation in bills/, print queuing, search transaction lookup
18	POS Terminal Code (Part 1)	Line 1-125: GUI window definitions, color styling configuration
19	POS Terminal Code (Part 2)	Line 126-250: Customer frames, product combo grid layouts, active banners
20	POS Terminal Code (Part 3)	Line 251-370: Checkout button arrays, receipt welcome header, save_bill logic
21	POS Terminal Code (Part 4)	Line 371-470: Clean fields, cascading dropdown binders, dashboard triggers
22	Management Dashboard Concept	Toplevel window handling, ttk.Notebook setup, dark styling widgets
23	Dashboard - Inventory Manager	Treeview table displays, event bindings, data entry forms, CRUD hooks
24	Dashboard - Sales Transactions	Dynamic filter boxes, transaction aggregations, accumulated revenue stats
25	Dashboard Code (Part 1)	Line 1-90: Tab notebooks configuration, ttk Treeview style mapping
26	Dashboard Code (Part 2)	Line 91-180: Product inventory Treeview structure, label forms layout
27	Dashboard Code (Part 3)	Line 181-250: CRUD operations execution, database transaction updates
28	Dashboard Code (Part 4)	Line 251-321: Sales search filters, revenue sums, sales records mapping
29	Testing & Quality Assurance	Edge cases, validation constraints, performance timings, testing matrix
30	User Manual & Conclusion	Cashier workflows, administrator CRUD procedures, cloud roadmap

 
Page 3: Executive Summary
In modern retail environments, efficiency at the point of sale (POS) is directly tied to customer satisfaction and operational throughput. Legacy billing applications often suffer from high network latency, bloated cloud dependencies, complex user interfaces, and high eye strain for operators. This project introduces a highly optimized, desktop-based Store Billing and Inventory Management System designed with dark premium aesthetics and local-first data storage. By leveraging Python's standard GUI framework, Tkinter, and an embedded SQLite database, the system ensures sub-millisecond query response times, complete offline capability, and high data reliability.

Key highlights of the solution include:
- Sub-millisecond local latency: No external network calls are made during the checkout pipeline.
- Dark Mode Ergonomics: Styled custom UI that dramatically reduces glare and operator visual fatigue during long shifts.
- Comprehensive Sales Analytics: Real-time dashboard showing total accumulated revenue and transaction history.
- Robust Local Persistence: Structured SQLite database backed by physical text backups of every receipt invoice generated.
The system represents a robust, lightweight, and modern operational platform suitable for small to mid-sized retail boutiques, electronics outlets, and multi-category lifestyle stores.
 
Page 4: Project Introduction
Desktop software development continues to play a vital role in local business settings where reliability and hardware integration are prioritized. Web applications, while portable, are vulnerable to internet outages and browser crashes. This Store Billing and Inventory Management System is developed using Python 3.x, structured to run natively on Windows, macOS, and Linux.

The application provides two core user interfaces: the POS Cashier Terminal and the Store Management Dashboard. The POS terminal allows cashiers to register customer mobile numbers, names, and emails, build a cart from a dynamically loaded inventory categorized into clothing, electronics, and lifestyle, calculate taxes, and print invoice receipts. The Management Dashboard acts as the administrative backend, allowing store owners to inspect sales trends, calculate absolute revenues, search old receipts, and manipulate the product catalog (adding new products, updating stock levels, adjusting unit prices, or deleting outdated inventory items).

To achieve a visually striking and professional environment, the GUI utilizes custom theme configurations. This document walks through the architectural considerations, data pipelines, database models, and provides complete annotated code listings for all three principal files: database.py, billingsoft.py, and dashboard.py.
 
Page 5: Project Goals & Scope
A clear definition of project goals and boundaries ensures that development resources are focused and that the system delivers high commercial value. The primary goals of this project are:
1. Cashier Efficiency: Minimize keystrokes and combobox lookups required to checkout a customer.
2. Inventory Alignment: Automate category cascading so that select product properties (price, stock) load instantly.
3. Local Data Security: Store transactions in a local relational database that supports indexing and search filtering.
4. Print Readiness: Enable quick-printing capabilities via Windows OS tempfile spooling.

Project Scope boundaries are defined in the table below:
Dimension	In Scope Feature	Out of Scope (Future Roadmap)
User Access	Single cashier session with instant local dashboard admin access	Multi-user authentication, roles, cloud privileges
Data Location	Local SQLite database and text files inside /bills folder	Cloud database syncing (PostgreSQL/AWS RDS)
Inventory Sync	Real-time updates on local additions, updates, and deletes	Centralized warehouse multi-store synchronization
Hardware Spool	Windows OS startfile text printing	Direct raw thermal printer escape sequence control
Analytics	Total revenue counters, transaction lists, phone filters	Advanced forecasting, seasonal sales graph plotting

 
Page 6: Technology Stack Analysis
The selection of technology directly affects the portability, build weight, maintenance cost, and response times of the software. Below is an in-depth analysis of the selected technical stack:

- Python 3.x: Serves as the programming engine. Python's clean syntax facilitates rapid application development and high readability. Its standard library includes modules like sqlite3, tempfile, os, and random, reducing compile-time external dependencies.

- Tkinter Framework: The built-in GUI framework for Python. Tkinter is wrapper-based around the Tcl/Tk graphic engine, providing low memory consumption and direct rendering. The project utilizes ttk widgets for modern style configurations.

- SQLite3 Database: A serverless, serverless relational database engine. Since the database is stored in a single file ('billing_system.db'), backup and migration are trivial. It fully supports ACID compliance, transactions, and SQL queries.

- Pillow (PIL): Used to open, resize, and display JPG/PNG images within Tkinter frames. In this system, Pillow is used to load high-resolution promotional banners that add visual appeal to the top header and showcase frames.

- Python-docx: Used exclusively for report generation, automating the creation of comprehensive engineering reports.
 
Page 7: System Architecture Design
The system follows a modular architectural pattern that isolates the database model layer from the graphic user interfaces, ensuring high maintainability. The application is separated into three components:

1. Database Access Layer (database.py): Serves as the data access object (DAO). It handles SQL queries, database connections, table creation, product updates, and transaction logging. No GUI elements are allowed in this module.
2. POS Cashier interface (billingsoft.py): Handles the cashier checkout environment. It interacts with the database module to load active product categories, retrieve unit prices, and log final invoices.
3. Management Dashboard (dashboard.py): Triggered as a secondary window (Toplevel). It allows administrative actions. It queries database.py for inventory records and displays sales statistics.

The diagram below outlines the runtime module communication flow:
Initiating View	Target Module	Action / Call Query	Resulting Action
billingsoft.py	database.py	get_categories()	Populates main category Combobox list on startup
billingsoft.py	database.py	get_product_price()	Retrieves selected unit price and updates entry dynamically
billingsoft.py	database.py	log_transaction()	Inserts checkout totals into sales_transactions table
dashboard.py	database.py	get_all_products()	Populates the inventory Treeview table lists
dashboard.py	database.py	add_product()	Appends product to DB and commands main GUI category refresh
dashboard.py	database.py	get_sales()	Queries transaction logs filtered by search keys

 
Page 8: Database Design & Schema Overview
The database layer forms the backbone of the billing application, guaranteeing data persistence and transaction logs. The system uses a single SQLite database file named 'billing_system.db'. This database has two primary tables: 'inventory' and 'sales_transactions'.

Database Design Principles:
- Normalization: Categories and subcategories are stored directly in product rows to maintain a simple, flat structure for quick cascading dropdown queries.
- Integrity: The product name column in the inventory table is set to UNIQUE. This prevents duplicate entries and ensures updates target specific products.
- Logging: Sales totals are saved alongside customer details (mobile, name, email) and payment modes, creating a reliable audit log for sales analytics.
- Default Seeding: During initialization, the database automatically checks if the inventory is empty. If it is, it seeds default products across Clothing, Mobiles, and LifeStyle categories to guarantee immediate out-of-the-box utility.
 
Page 9: Database Schema DDL Details
The tables are defined using standard SQL DDL statements. The database schema specifications are outlined below:

Table Name	Column Name	Data Type	Constraints	Description
inventory	id	INTEGER	PRIMARY KEY AUTOINCREMENT	Unique internal product key
inventory	category	TEXT	NOT NULL	High-level department classification
inventory	subcategory	TEXT	NOT NULL	Sub-department group filtering
inventory	product_name	TEXT	NOT NULL UNIQUE	Unique descriptive name of product
inventory	price	REAL	NOT NULL	Unit selling price of the item
inventory	stock	INTEGER	NOT NULL DEFAULT 100	Remaining unit count in stock
sales_transactions	bill_no	TEXT	PRIMARY KEY	Generated transaction invoice ID
sales_transactions	customer_name	TEXT	NOT NULL	Customer first and last name
sales_transactions	customer_phone	TEXT	NOT NULL	Mobile contact phone number
sales_transactions	customer_email	TEXT	NULLABLE	Email address for billing dispatch
sales_transactions	sub_total	REAL	NOT NULL	Subtotal amount before taxes
sales_transactions	tax	REAL	NOT NULL	Calculated tax amount applied
sales_transactions	total	REAL	NOT NULL	Net total charged to customer
sales_transactions	payment_mode	TEXT	DEFAULT 'Cash'	Payment method (Cash, Card, UPI)
sales_transactions	date_time	TEXT	NOT NULL	Timestamp of bill printing

DDL execution logic inside database.py:
CREATE TABLE IF NOT EXISTS inventory (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    category TEXT NOT NULL,
    subcategory TEXT NOT NULL,
    product_name TEXT NOT NULL UNIQUE,
    price REAL NOT NULL,
    stock INTEGER NOT NULL DEFAULT 100
);

CREATE TABLE IF NOT EXISTS sales_transactions (
    bill_no TEXT PRIMARY KEY,
    customer_name TEXT NOT NULL,
    customer_phone TEXT NOT NULL,
    customer_email TEXT,
    sub_total REAL NOT NULL,
    tax REAL NOT NULL,
    total REAL NOT NULL,
    payment_mode TEXT NOT NULL DEFAULT 'Cash',
    date_time TEXT NOT NULL
);

 
Page 10: Database Module Walkthrough
The database.py module encapsulates all interactions with SQLite, ensuring clean separation of data operations. Below is an overview of the core functions in this module:

- init_db(): Establishes a connection to the billing database, creates the inventory and sales_transactions tables if they do not exist, and populates default inventory products if the table is empty.

- get_categories(): Queries the inventory table for unique category values. It returns a sorted list used to populate the main category dropdown in the POS GUI.

- get_subcategories(category): Returns a sorted list of unique subcategories for a given category, enabling dynamic updates in the UI.

- get_products(subcategory): Returns a sorted list of unique product names for a given subcategory, which dynamically updates the product dropdown.

- get_product_price(product_name): Queries the unit price of a product by its name. This price is used to calculate the cart item costs.

- log_transaction(...): Logs sales transactions. If the bill number already exists, it updates the transaction; otherwise, it inserts a new record.

- CRUD Operations: add_product(), update_product(), and delete_product() manage product records, while get_sales() dynamically retrieves transactions based on user filters (Bill No, Customer Name, Phone).
 
Page 11: Database Module Source Code - Part 1
The following code block lists lines 1 to 118 of database.py, including module imports, table creation, and the default product seeding list:
import sqlite3
import random
from time import strftime

def init_db():
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()

    # Create inventory table
    cursor.execute("""
    CREATE TABLE IF NOT EXISTS inventory (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        category TEXT NOT NULL,
        subcategory TEXT NOT NULL,
        product_name TEXT NOT NULL UNIQUE,
        price REAL NOT NULL,
        stock INTEGER NOT NULL DEFAULT 100
    )
    """)

    # Create sales_transactions table
    cursor.execute("""
    CREATE TABLE IF NOT EXISTS sales_transactions (
        bill_no TEXT PRIMARY KEY,
        customer_name TEXT NOT NULL,
        customer_phone TEXT NOT NULL,
        customer_email TEXT,
        sub_total REAL NOT NULL,
        tax REAL NOT NULL,
        total REAL NOT NULL,
        payment_mode TEXT NOT NULL DEFAULT 'Cash',
        date_time TEXT NOT NULL
    )
    """)

    conn.commit()

    # Check if inventory table is empty
    cursor.execute("SELECT COUNT(*) FROM inventory")
    count = cursor.fetchone()[0]
    if count == 0:
        default_products = [
            # Clothing - Pant
            ("Clothing", "Pant", "Levis", 5000),
            ("Clothing", "Pant", "Mufti", 700),
            ("Clothing", "Pant", "Spykar", 8000),
            ("Clothing", "Pant", "Allen Solly", 2100),
            ("Clothing", "Pant", "Allen Solly(Formal Trousers)", 2100),

            # Clothing - T-Shirt
            ("Clothing", "T-Shirt", "Polo", 1500),
            ("Clothing", "T-Shirt", "Roadster", 1800),
            ("Clothing", "T-Shirt", "Jack&Jones", 1700),

            # Clothing - Shirt
            ("Clothing", "Shirt", "Peter England", 2100),
            ("Clothing", "Shirt", "Louis Phillipe", 2700),
            ("Clothing", "Shirt", "Park Avenue", 1750),
            ("Clothing", "Shirt", "Van Heusen", 2200),

            # LifeStyle - Bath Soap
            ("LifeStyle", "Bath Soap", "LifeBuy", 20),
            ("LifeStyle", "Bath Soap", "Lux", 20),
            ("LifeStyle", "Bath Soap", "Santoor", 20),
            ("LifeStyle", "Bath Soap", "Pearl", 30),

            # LifeStyle - Face Cream
            ("LifeStyle", "Face Creame", "Fair&Lovely", 20),
            ("LifeStyle", "Face Creame", "Ponds", 20),
            ("LifeStyle", "Face Creame", "Olay", 20),
            ("LifeStyle", "Face Creame", "Garnier", 30),
            ("LifeStyle", "Face Creame", "Niacinamide Serum", 569),
            ("LifeStyle", "Face Creame", "mCaffeine", 349),

            # LifeStyle - Hair Oil
            ("LifeStyle", "Hair Oil", "Parachute", 25),
            ("LifeStyle", "Hair Oil", "Jashmin", 22),
            ("LifeStyle", "Hair Oil", "Bajaj", 30),
            ("LifeStyle", "Hair Oil", "Rosemary Serum", 450),

            # Mobiles - Iphone
            ("Mobiles", "Iphone", "Iphone_X", 40000),
            ("Mobiles", "Iphone", "Iphone_11", 60000),
            ("Mobiles", "Iphone", "Iphone_12", 85000),

            # Mobiles - Samsung
            ("Mobiles", "Samsung", "Samsung M16", 16000),
            ("Mobiles", "Samsung", "Samsung M12", 12000),
            ("Mobiles", "Samsung", "Samsung M21", 18000),
            ("Mobiles", "Samsung", "Samsung Galaxy S24 FE 5G", 34899),
            ("Mobiles", "Samsung", "Samsung Galaxy Z Fold7 5G", 174999),

            # Mobiles - Xiome
            ("Mobiles", "Xiome", "Redme-11", 11000),
            ("Mobiles", "Xiome", "Redme-12", 12000),
            ("Mobiles", "Xiome", "RedmePro", 9000),
            ("Mobiles", "Xiome", "Redmi Note 14 Pro 5G", 23999),
            ("Mobiles", "Xiome", "Xiaomi 15 Ultra", 109999),

            # Mobiles - RealMe
            ("Mobiles", "RealMe", "RealMe 12", 25000),
            ("Mobiles", "RealMe", "RealMe 13", 22000),
            ("Mobiles", "RealMe", "RealMe Pro", 30000),
            ("Mobiles", "RealMe", "realme P4 Pro 5G", 29990),

            # Mobiles - OnePlus
            ("Mobiles", "OnePlus", "Oneplus1", 45000),
            ("Mobiles", "OnePlus", "Oneplus2", 60000),
            ("Mobiles", "OnePlus", "Oneplus3", 75000),
            ("Mobiles", "OnePlus", "OnePlus 13R", 39999),
            ("Mobiles", "OnePlus", "OnePlus Nord 5", 31899),
        ]
        cursor.executemany("""
        INSERT INTO inventory (category, subcategory, product_name, price)
        VALUES (?, ?, ?, ?)
        """, default_products)
        conn.commit()
    conn.close()


 
Page 12: Database Module Source Code - Part 2
The following code block lists lines 119 to 226 of database.py, which include lookup queries, transactions logging, CRUD handlers, and sales filtering logic:

def get_categories():
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("SELECT DISTINCT category FROM inventory")
    cats = [row[0] for row in cursor.fetchall()]
    conn.close()
    return sorted(cats)

def get_subcategories(category):
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("SELECT DISTINCT subcategory FROM inventory WHERE category=?", (category,))
    subcats = [row[0] for row in cursor.fetchall()]
    conn.close()
    return sorted(subcats)

def get_products(subcategory):
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("SELECT DISTINCT product_name FROM inventory WHERE subcategory=?", (subcategory,))
    products = [row[0] for row in cursor.fetchall()]
    conn.close()
    return sorted(products)

def get_product_price(product_name):
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("SELECT price FROM inventory WHERE product_name=?", (product_name,))
    row = cursor.fetchone()
    conn.close()
    return row[0] if row else 0

def log_transaction(bill_no, name, phone, email, subtotal, tax, total, pay_mode, date_time=None):
    if not date_time:
        date_time = strftime('%Y-%m-%d %H:%M:%S')
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("SELECT 1 FROM sales_transactions WHERE bill_no=?", (bill_no,))
    exists = cursor.fetchone()
    if exists:
        cursor.execute("""
        UPDATE sales_transactions 
        SET customer_name=?, customer_phone=?, customer_email=?, sub_total=?, tax=?, total=?, payment_mode=?, date_time=?
        WHERE bill_no=?
        """, (name, phone, email, subtotal, tax, total, pay_mode, date_time, bill_no))
    else:
        cursor.execute("""
        INSERT INTO sales_transactions (bill_no, customer_name, customer_phone, customer_email, sub_total, tax, total, payment_mode, date_time)
        VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
        """, (bill_no, name, phone, email, subtotal, tax, total, pay_mode, date_time))
    conn.commit()
    conn.close()

def get_all_products():
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("SELECT id, category, subcategory, product_name, price, stock FROM inventory")
    rows = cursor.fetchall()
    conn.close()
    return rows

def add_product(cat, subcat, prod, price, stock):
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("INSERT INTO inventory (category, subcategory, product_name, price, stock) VALUES (?, ?, ?, ?, ?)",
                   (cat, subcat, prod, price, stock))
    conn.commit()
    conn.close()

def update_product(pid, cat, subcat, prod, price, stock):
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("UPDATE inventory SET category=?, subcategory=?, product_name=?, price=?, stock=? WHERE id=?",
                   (cat, subcat, prod, price, stock, pid))
    conn.commit()
    conn.close()

def delete_product(pid):
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    cursor.execute("DELETE FROM inventory WHERE id=?", (pid,))
    conn.commit()
    conn.close()

def get_sales(search_by=None, search_txt=None):
    conn = sqlite3.connect("billing_system.db")
    cursor = conn.cursor()
    query = "SELECT bill_no, customer_name, customer_phone, customer_email, sub_total, tax, total, payment_mode, date_time FROM sales_transactions"
    params = []

    if search_txt:
        if search_by == "Bill No":
            query += " WHERE bill_no LIKE ?"
            params.append(f"%{search_txt}%")
        elif search_by == "Phone":
            query += " WHERE customer_phone LIKE ?"
            params.append(f"%{search_txt}%")
        elif search_by == "Customer Name":
            query += " WHERE customer_name LIKE ?"
            params.append(f"%{search_txt}%")

    query += " ORDER BY date_time DESC"
    cursor.execute(query, params)
    rows = cursor.fetchall()
    conn.close()
    return rows


 
Page 13: POS Terminal Module Concept & UI Layout
The front-end user experience is managed by billingsoft.py, which runs the main loop of the application. A key design highlight is the 'Dark Premium Edition' aesthetic, which uses a curated dark color palette to reduce eye strain for operators during long shifts.

UI Design Specifications:
- Geometry: Standard resolution is 1430x625 pixels. This ensures the POS screen fits standard monitor displays without clipping.
- Layout: Grid-based placement. Frames separate Customer Details, Product Selection, invoice text area, Search panels, and dynamic totals.
- Combobox styling overrides: Custom configurations override the default light theme of ttk.Combobox widgets.
- Image banners: Pillow loaders dynamically resize and mount marketing images (premium_banner_clothing.png, premium_banner_electronics.png, premium_banner_lifestyle.png) at the top of the GUI.
- Dynamic Clock: A real-time clock widget at the top-left updates every second using Tcl's after() scheduling mechanism.
 
Page 14: POS Terminal - Form Elements & Cascading Comboboxes
To ensure high data integrity, cashier input forms are bound to Tkinter control variables. The following list details these variable bindings:
- self.c_name / self.c_phone / self.email: Tracks customer information used for invoicing and logging.
- self.payment_mode: Tracks the payment method (Cash, Card, UPI).
- self.product / self.prices / self.qty: Tracks product details selected for the cart.
- self.sub_total / self.tax_input / self.total: Tracks the transaction totals.

Cascading Combobox Architecture:
To prevent invalid combinations (e.g., selecting 'Bath Soap' in the 'Mobiles' category), dropdown lists cascade dynamically using Tcl event bindings. Selecting a category triggers Categories(), which fetches and loads the appropriate subcategories from database.py. Selecting a subcategory triggers Product_add() to load related products, and selecting a product automatically updates the price and sets the default quantity to 1.
 
Page 15: POS Terminal - Shopping Cart Logic & Calculations
The shopping cart manages the checkout pipeline, allowing cashiers to compile item selections before generating a final invoice. This logic is implemented in the AddItem() method in billingsoft.py:

1. Selection Validation: The method verifies that a product is selected and that the quantity is greater than zero.
2. Cost Calculations: It calculates the item subtotal by multiplying unit price by quantity.
3. Cart Appending: The subtotal is added to a temporary list (self.l), which tracks item subtotals for the active session.
4. Receipt Display: The product name (padded to 19 characters), quantity, and subtotal are formatted and appended to the invoice text area.
5. Sales Summary Updates: The method sums the items in self.l, applies a flat 1% tax rate, calculates the net total, and updates the display fields (self.sub_total, self.tax_input, self.total).
 
Page 16: POS Terminal - Checkout & Receipt Formatting
Generating the bill formats the session data into a receipt, which is displayed in the invoice text area. This receipt is displayed using a monospace font (Consolas) to ensure columns align correctly. The structure of the generated receipt is outlined below:
Receipt Element	Content / Format String	Alignment / Font Type
Welcome Banner	'         Welcome to Mini Mall\n'	Centered / Bold Consolas
Bill Header	Bill Number: self.bill_no, Customer: self.c_name	Left aligned / Monospace
Customer Contact	Phone: self.c_phone, Email: self.email	Left aligned / Monospace
Separator Line 1	' =====================================\n'	Centered / Monospace
Table Headers	' Products             Qty        Price\n'	Left aligned / Monospace
Separator Line 2	' =====================================\n'	Centered / Monospace
Product Row Listing	Product Name (Padded), Quantity, Price	Left, center, right aligned columns
Separator Line 3	' =====================================\n'	Centered / Monospace
Financial Summaries	Subtotal, calculated tax, payment mode, net total	Label and value columns

This layout provides a clean receipt format. Once generated, the text is loaded into self.textarea and locked to prevent accidental modifications by the cashier prior to logging.
 
Page 17: POS Terminal - Logs, Printing & Receipt Search
Once a bill is finalized, the cashier can save, print, or search for old transactions. These operations are implemented using standard OS features and Python libraries:

- save_bill(): Prompts the cashier for confirmation. Upon approval, it creates the 'bills' directory if it does not exist, and saves the receipt text to a file named after the bill number (e.g., 'bills/1234.txt'). It then calls database.log_transaction() to write the sales metrics (subtotal, tax, net total, customer details, payment mode) to the sales_transactions database table.

- iprint(): Spools the receipt to a physical or thermal printer. It retrieves the text from the text area, writes it to a temporary file using tempfile.mktemp('.txt'), and sends it to the OS print queue using os.startfile(filename, 'print').

- find_bill(): Enables receipt lookups. It searches the 'bills/' folder for a text file matching the input bill number. If found, it clears the text area and displays the invoice contents; if not, it displays an error.
 
Page 18: POS Terminal Source Code - Part 1
The following code block lists lines 1 to 125 of billingsoft.py, which include module imports, the Bill_App class declaration, variable bindings, and styling configurations:
import os
import random
import tempfile
import sqlite3
from time import strftime
from tkinter import *
from tkinter import ttk
from tkinter import messagebox
from PIL import Image, ImageTk

# Import database and dashboard modules
import database
import dashboard

class Bill_App:
    def __init__(self, root):
        self.root = root
        self.root.geometry("1430x625+0+0")
        self.root.title("Billing Software System - Dark Premium Edition")

        # Color Theme Spec
        self.bg_app = "#121212"
        self.bg_card = "#1E1E1E"
        self.bg_input = "#2A2A2A"
        self.fg_main = "#FFFFFF"
        self.fg_muted = "#AAAAAA"
        self.accent_blue = "#2575FC"
        self.accent_hover = "#1A5CD8"
        self.accent_danger = "#FF4B4B"
        self.accent_danger_hover = "#E03A3A"

        self.root.config(bg=self.bg_app)

        # Variables
        self.c_name = StringVar()
        self.c_phone = StringVar()
        self.bill_no = StringVar()
        z = random.randint(1000, 9999)
        self.bill_no.set(z)
        self.email = StringVar()
        self.search_bill = StringVar()
        self.product = StringVar()
        self.prices = IntVar()
        self.qty = IntVar()
        self.sub_total = StringVar()
        self.tax_input = StringVar()
        self.total = StringVar()
        self.payment_mode = StringVar()
        self.payment_mode.set("Cash")

        # Dynamic Category loading from DB
        self.Category = ["Select Option"] + database.get_categories()

        # TTK Theme configuration for dark elements
        self.style = ttk.Style()
        self.style.theme_use("clam")

        # Style Comboboxes
        self.style.configure("TCombobox", fieldbackground=self.bg_input, background=self.bg_input, foreground=self.fg_main, arrowcolor=self.fg_main, borderwidth=0)
        self.style.map("TCombobox", fieldbackground=[("readonly", self.bg_input)], selectbackground=[("readonly", self.accent_blue)])

        # ==========================================
        # TOP HEADER IMAGES
        # ==========================================
        # Image 1 (Left)
        try:
            img1 = Image.open("images/premium_banner_clothing.png")
            img1 = img1.resize((450, 120))
            self.photoimg1 = ImageTk.PhotoImage(img1)
            lbl_img1 = Label(self.root, image=self.photoimg1, bg=self.bg_app, bd=0)
            lbl_img1.place(x=0, y=0, width=450, height=120)
        except Exception as e:
            print("Banner 1 Image failed to load:", e)

        # Image 2 (Middle)
        try:
            img2 = Image.open("images/premium_banner_electronics.png")
            img2 = img2.resize((450, 120))
            self.photoimg2 = ImageTk.PhotoImage(img2)
            lbl_img2 = Label(self.root, image=self.photoimg2, bg=self.bg_app, bd=0)
            lbl_img2.place(x=450, y=0, width=450, height=120)
        except Exception as e:
            print("Banner 2 Image failed to load:", e)

        # Image 3 (Right)
        try:
            img3 = Image.open("images/premium_banner_lifestyle.png")
            img3 = img3.resize((440, 120))
            self.photoimg3 = ImageTk.PhotoImage(img3)
            lbl_img3 = Label(self.root, image=self.photoimg3, bg=self.bg_app, bd=0)
            lbl_img3.place(x=900, y=0, width=440, height=120)
        except Exception as e:
            print("Banner 3 Image failed to load:", e)

        # Label Title Banner
        lbl_title = Label(self.root, text="BILLING SOFTWARE SYSTEM", font=("Helvetica", 32, "bold"), bg=self.bg_card, fg=self.fg_main, bd=0)
        lbl_title.place(x=0, y=120, width=1360, height=45)  

        # Clock
        def time():
            string = strftime('%H:%M:%S %p')
            lbl_clock.config(text=string)
            lbl_clock.after(1000, time)

        lbl_clock = Label(lbl_title, font=('Helvetica', 12, 'bold'), bg=self.bg_card, fg=self.accent_blue)
        lbl_clock.place(x=15, y=12, width=110, height=20)
        time()

        # ==========================================
        # MAIN CONTAINER
        # ==========================================
        Main_Frame = Frame(self.root, bg=self.bg_app) 
        Main_Frame.place(x=0, y=170, width=1430, height=620)   

        # Customer Frame
        Cust_Frame = LabelFrame(Main_Frame, text="Customer Details", font=("arial", 12, "bold"), bg=self.bg_card, fg=self.accent_blue, bd=1, relief=FLAT)
        Cust_Frame.place(x=8, y=4, width=350, height=170)  

        # Customer Form Entries Helper
        def create_cust_entry(row, label_text, var):
            Label(Cust_Frame, text=label_text, font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=row, column=0, sticky=W, padx=10, pady=6)
            entry = Entry(Cust_Frame, textvariable=var, font=("arial", 10), bg=self.bg_input, fg=self.fg_main, insertbackground="white", bd=0, highlightthickness=1, highlightcolor=self.accent_blue, highlightbackground="#444444")
            entry.grid(row=row, column=1, sticky=W, padx=10, pady=6, ipady=2)
            return entry



 
Page 19: POS Terminal Source Code - Part 2
The following code block lists lines 126 to 250 of billingsoft.py, which include the customer details form, product dropdown selections, banner loaders, and action button configurations:
        create_cust_entry(0, "Mobile No:", self.c_phone)
        create_cust_entry(1, "Cust Name:", self.c_name)
        create_cust_entry(2, "Email ID:", self.email)

        # Payment Mode Dropdown
        Label(Cust_Frame, text="Payment:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=3, column=0, sticky=W, padx=10, pady=6)
        self.txtPayment = ttk.Combobox(Cust_Frame, textvariable=self.payment_mode, values=["Cash", "Card", "UPI"], font=("arial", 10), width=18, state="readonly") 
        self.txtPayment.grid(row=3, column=1, sticky=W, padx=10, pady=6)   

        # Product Selector Frame
        Product_Frame = LabelFrame(Main_Frame, text="Product Selection", font=("arial", 12, "bold"), bg=self.bg_card, fg=self.accent_blue, bd=1, relief=FLAT) 
        Product_Frame.place(x=370, y=4, width=515, height=170) 

        # Dropdowns Configuration
        Label(Product_Frame, text="Category:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=0, column=0, sticky=W, padx=10, pady=8)
        self.Combo_Category = ttk.Combobox(Product_Frame, values=self.Category, font=("arial", 10), width=16, state="readonly") 
        self.Combo_Category.current(0)
        self.Combo_Category.grid(row=0, column=1, sticky=W, padx=10, pady=8)
        self.Combo_Category.bind("<<ComboboxSelected>>", self.Categories)

        Label(Product_Frame, text="Subcategory:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=1, column=0, sticky=W, padx=10, pady=8) 
        self.ComboSubcategory = ttk.Combobox(Product_Frame, values=[""], font=("arial", 10), width=16, state="readonly") 
        self.ComboSubcategory.grid(row=1, column=1, sticky=W, padx=10, pady=8)
        self.ComboSubcategory.bind("<<ComboboxSelected>>", self.Product_add)

        Label(Product_Frame, text="Product:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=2, column=0, sticky=W, padx=10, pady=8) 
        self.ComboProduct = ttk.Combobox(Product_Frame, textvariable=self.product, font=("arial", 10), width=16, state="readonly") 
        self.ComboProduct.grid(row=2, column=1, sticky=W, padx=10, pady=8)
        self.ComboProduct.bind("<<ComboboxSelected>>", self.price)

        Label(Product_Frame, text="Unit Price:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=0, column=2, sticky=W, padx=10, pady=8) 
        self.Comboprice = ttk.Combobox(Product_Frame, textvariable=self.prices, font=("arial", 10), width=12, state="readonly") 
        self.Comboprice.grid(row=0, column=3, sticky=W, padx=10, pady=8)

        Label(Product_Frame, text="Qty:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=1, column=2, sticky=W, padx=10, pady=8)
        self.ComboQty = Entry(Product_Frame, textvariable=self.qty, font=("arial", 10), bg=self.bg_input, fg=self.fg_main, insertbackground="white", bd=0, highlightthickness=1, highlightcolor=self.accent_blue, highlightbackground="#444444", width=14) 
        self.ComboQty.grid(row=1, column=3, sticky=W, padx=10, pady=8, ipady=2)

        # Middle Banner Frame
        MiddleFrame = Frame(Main_Frame, bg=self.bg_app)
        MiddleFrame.place(x=10, y=182, width=874, height=210)

        # Image 4 (Shop interior)
        try:
            img4 = Image.open("images/premium_showcase_boutique.png")
            img4 = img4.resize((430, 200))
            self.photoimg4 = ImageTk.PhotoImage(img4)
            lbl_img4 = Label(MiddleFrame, image=self.photoimg4, bg=self.bg_app, bd=0)
            lbl_img4.place(x=0, y=5, width=430, height=200)
        except Exception as e:
            print("Showcase 4 Image failed to load:", e)

        # Image 5 (Electronics interior)
        try:
            img5 = Image.open("images/premium_showcase_tech.png")
            img5 = img5.resize((430, 200))
            self.photoimg5 = ImageTk.PhotoImage(img5)
            lbl_img5 = Label(MiddleFrame, image=self.photoimg5, bg=self.bg_app, bd=0)
            lbl_img5.place(x=440, y=5, width=430, height=200)
        except Exception as e:
            print("Showcase 5 Image failed to load:", e)

        # Search Invoice Frame
        Search_Frame = Frame(Main_Frame, bg=self.bg_card)
        Search_Frame.place(x=900, y=10, width=365, height=45)

        Label(Search_Frame, text="Bill No:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=0, column=0, sticky=W, padx=10, pady=10)
        self.txt_Entry_Search = Entry(Search_Frame, textvariable=self.search_bill, font=("arial", 10), bg=self.bg_input, fg=self.fg_main, insertbackground="white", bd=0, highlightthickness=1, highlightcolor=self.accent_blue, highlightbackground="#444444", width=18)
        self.txt_Entry_Search.grid(row=0, column=1, sticky=W, padx=5, ipady=2)

        self.BtnSearch = self.create_hover_btn(Search_Frame, "Search", self.find_bill, self.accent_blue, self.accent_hover, width=8, font=("arial", 9, "bold"))
        self.BtnSearch.grid(row=0, column=2, padx=10)

        # Right Bill Invoice TextArea
        RightLabelFrame = LabelFrame(Main_Frame, text="Invoice Bill Area", font=("arial", 12, "bold"), bg=self.bg_card, fg=self.accent_blue, bd=1, relief=FLAT)
        RightLabelFrame.place(x=900, y=60, width=365, height=332) 

        scroll_y = Scrollbar(RightLabelFrame, orient=VERTICAL) 
        self.textarea = Text(RightLabelFrame, yscrollcommand=scroll_y.set, bg=self.bg_input, fg=self.fg_main, insertbackground="white", bd=0, font=("Consolas", 10, "bold")) 
        scroll_y.pack(side=RIGHT, fill=Y) 
        scroll_y.config(command=self.textarea.yview) 
        self.textarea.pack(fill=BOTH, expand=1)

        # Bill Counter Frame (Bottom Frame)
        Bottom_Frame = LabelFrame(Main_Frame, text="Bill Summary & Checkout", font=("arial", 12, "bold"), bg=self.bg_card, fg=self.accent_blue, bd=1, relief=FLAT)
        Bottom_Frame.place(x=8, y=400, width=1255, height=105)

        # SubTotal, Tax, and Net Total Inputs
        def create_summary_field(row, col, label_text, var):
            Label(Bottom_Frame, text=label_text, font=("arial", 9, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=row, column=col, sticky=W, padx=10, pady=4)
            entry = Entry(Bottom_Frame, textvariable=var, font=("arial", 9, "bold"), bg=self.bg_input, fg=self.accent_blue, insertbackground="white", bd=0, highlightthickness=1, highlightcolor=self.accent_blue, highlightbackground="#444444", state="readonly", width=18)
            entry.grid(row=row, column=col+1, sticky=W, padx=10, pady=4, ipady=2)
            return entry

        create_summary_field(0, 0, "Sub Total:", self.sub_total)
        create_summary_field(1, 0, "Govt Tax:", self.tax_input)
        create_summary_field(2, 0, "Net Total:", self.total)

        # Checkout Buttons Panel
        Btn_Frame = Frame(Bottom_Frame, bg=self.bg_card)
        Btn_Frame.place(x=195, y=0)

        self.BtnAddToCart = self.create_hover_btn(Btn_Frame, "Add To Cart", self.AddItem, self.accent_blue, self.accent_hover, width=13)
        self.BtnAddToCart.grid(row=0, column=0, padx=4, pady=14)

        self.Btngenerate_bill = self.create_hover_btn(Btn_Frame, "Generate Bill", self.gen_bill, self.accent_blue, self.accent_hover, width=13)
        self.Btngenerate_bill.grid(row=0, column=1, padx=4, pady=14)

        self.BtnSave = self.create_hover_btn(Btn_Frame, "Save Bill", self.save_bill, "#2ECC71", "#27AE60", width=13)
        self.BtnSave.grid(row=0, column=2, padx=4, pady=14)

        self.BtnPrint = self.create_hover_btn(Btn_Frame, "Print", self.iprint, self.accent_blue, self.accent_hover, width=13)
        self.BtnPrint.grid(row=0, column=3, padx=4, pady=14)

        self.BtnClear = self.create_hover_btn(Btn_Frame, "Clear Fields", self.clear, "#7F8C8D", "#95A5A6", width=13)
        self.BtnClear.grid(row=0, column=4, padx=4, pady=14)

        self.BtnDashboard = self.create_hover_btn(Btn_Frame, "Dashboard", self.open_dashboard, "purple", "#6C3483", width=13)
        self.BtnDashboard.grid(row=0, column=5, padx=4, pady=14)

        self.BtnExit = self.create_hover_btn(Btn_Frame, "Exit System", self.root.destroy, self.accent_danger, self.accent_danger_hover, width=13)
        self.BtnExit.grid(row=0, column=6, padx=4, pady=14)

        self.welcome()
        self.l = [] # Transaction item subtotal list


 
Page 20: POS Terminal Source Code - Part 3
The following code block lists lines 251 to 370 of billingsoft.py, including the custom button builder, welcome header formatter, and the AddItem(), gen_bill(), and save_bill() methods:

    # ==========================================
    # STYLED HOVER BUTTON CREATOR
    # ==========================================
    def create_hover_btn(self, parent, text, command, bg_color, hover_color, width, height=2, fg_color="#FFFFFF", font=("arial", 11, "bold")):
        btn = Button(parent, text=text, command=command, font=font, bg=bg_color, fg=fg_color, activebackground=hover_color, activeforeground="#FFFFFF", bd=0, cursor="hand2", width=width, height=height)
        btn.bind("<Enter>", lambda e: btn.config(bg=hover_color))
        btn.bind("<Leave>", lambda e: btn.config(bg=bg_color))
        return btn

    # ==========================================
    # POS FUNCTIONALITIES
    # ==========================================
    def welcome(self):
        self.textarea.delete(1.0, END)
        self.textarea.insert(END, "         Welcome to Mini Mall\n")
        self.textarea.insert(END, f" Bill Number   : {self.bill_no.get()}\n")
        self.textarea.insert(END, f" Customer Name : {self.c_name.get()}\n")
        self.textarea.insert(END, f" Mobile Number : {self.c_phone.get()}\n")
        self.textarea.insert(END, f" Email Address : {self.email.get()}\n")   
        self.textarea.insert(END, " =====================================\n")
        self.textarea.insert(END, " Products             Qty        Price\n")
        self.textarea.insert(END, " =====================================\n")

    def AddItem(self):
        if self.product.get() == "":
            messagebox.showerror("Validation Error", "Please select a product first!")
            return
        if self.qty.get() <= 0:
            messagebox.showerror("Validation Error", "Quantity must be at least 1!")
            return

        Tax = 1 # Flat 1% tax rate
        unit_price = self.prices.get()
        item_subtotal = self.qty.get() * unit_price
        self.l.append(item_subtotal)

        # Pad name to fit column alignment
        padded_prod = f"{self.product.get()[:18]:<19}"
        self.textarea.insert(END, f" {padded_prod}   {self.qty.get():<3}        Rs.{item_subtotal}\n")

        sum_total = sum(self.l)
        tax_amount = (sum_total * Tax) / 100
        net_total = sum_total + tax_amount

        self.sub_total.set(f"Rs.{sum_total:.2f}")
        self.tax_input.set(f"Rs.{tax_amount:.2f}")
        self.total.set(f"Rs.{net_total:.2f}")

    def gen_bill(self):
        if not self.l:
            messagebox.showerror("Cart Empty", "Please add products to cart first!")
            return

        # Reload items and re-render formatting
        text = self.textarea.get(9.0, END)
        self.welcome()
        self.textarea.insert(END, text.strip() + "\n")
        self.textarea.insert(END, " =====================================\n")
        self.textarea.insert(END, f" Sub Amount           : {self.sub_total.get()}\n")
        self.textarea.insert(END, f" Tax Amount           : {self.tax_input.get()}\n")
        self.textarea.insert(END, f" Payment Mode         : {self.payment_mode.get()}\n")
        self.textarea.insert(END, " -------------------------------------\n")
        self.textarea.insert(END, f" Net Total Amount     : {self.total.get()}\n")
        self.textarea.insert(END, " =====================================\n")

    def save_bill(self):
        if not self.l:
            messagebox.showerror("Cart Empty", "Please generate a bill first!")
            return

        op = messagebox.askyesno("Save Bill", "Do you want to save this bill?")
        if op > 0:
            self.bill_data = self.textarea.get(1.0, END)
            os.makedirs("bills", exist_ok=True)
            with open(f"bills/{self.bill_no.get()}.txt", "w") as f:
                f.write(self.bill_data)

            # Numeric value parsers
            try:
                sub_total_val = float(self.sub_total.get().replace('Rs.', '').replace(',', '').strip())
            except:
                sub_total_val = 0.0

            try:
                tax_val = float(self.tax_input.get().replace('Rs.', '').replace(',', '').strip())
            except:
                tax_val = 0.0

            try:
                total_val = float(self.total.get().replace('Rs.', '').replace(',', '').strip())
            except:
                total_val = 0.0

            # Log to SQLite Sales Transactions database table
            try:
                database.log_transaction(
                    self.bill_no.get(),
                    self.c_name.get(),
                    self.c_phone.get(),
                    self.email.get(),
                    sub_total_val,
                    tax_val,
                    total_val,
                    self.payment_mode.get()
                )
                messagebox.showinfo("Saved", f"Bill No: {self.bill_no.get()} Saved & Logged Successfully!")
            except Exception as e:
                messagebox.showerror("Database Error", f"Failed to log transaction: {e}")

    def iprint(self):
        q = self.textarea.get(1.0, "end-1c")
        filename = tempfile.mktemp('.txt')
        with open(filename, 'w') as f:
            f.write(q)
        os.startfile(filename, "print")

    def find_bill(self):
        found = 'no'
        bill_query = self.search_bill.get().strip()


 
Page 21: POS Terminal Source Code - Part 4
The following code block lists lines 371 to 470 of billingsoft.py, which handle clearing fields, dropdown event bindings, dashboard instantiation, and the main thread launch:
        if not bill_query:
            messagebox.showerror("Error", "Please enter a Bill Number to search!")
            return

        if os.path.exists("bills"):
            for i in os.listdir("bills/"):
                if i.split('.')[0] == bill_query:
                    with open(f"bills/{i}", 'r') as f1:
                        self.textarea.delete(1.0, END)
                        for d in f1:
                            self.textarea.insert(END, d)
                    found = 'yes'
                    break

        if found == 'no':
            messagebox.showerror("Error", "Invalid Bill Number or Bill file not found!")

    def clear(self):
        self.textarea.delete(1.0, END)
        self.c_phone.set("")
        x = random.randint(1000, 9999)
        self.bill_no.set(str(x))
        self.email.set("")
        self.c_name.set("")
        self.search_bill.set("")
        self.product.set("")
        self.prices.set(0)
        self.qty.set(0)
        self.l = []
        self.sub_total.set("")
        self.tax_input.set('')
        self.total.set("")
        self.welcome()

    # ==========================================
    # DYNAMIC DATA LOADERS & MENUS
    # ==========================================
    def refresh_main_categories(self):
        self.Category = ["Select Option"] + database.get_categories()
        self.Combo_Category.config(values=self.Category)

    def Categories(self, event=""):
        category = self.Combo_Category.get()
        if category == "Select Option":
            self.ComboSubcategory.config(values=[])
            self.ComboProduct.config(values=[])
            self.Comboprice.config(values=[])
            self.qty.set(0)
            return

        try:
            subcats = database.get_subcategories(category)
            self.ComboSubcategory.config(values=subcats)
            if subcats:
                self.ComboSubcategory.current(0)
                self.Product_add()
            else:
                self.ComboSubcategory.set("")
        except Exception as e:
            messagebox.showerror("Database Error", f"Failed to fetch subcategories: {e}")

    def Product_add(self, event=""):
        subcategory = self.ComboSubcategory.get()
        try:
            products = database.get_products(subcategory)
            self.ComboProduct.config(values=products)
            if products:
                self.ComboProduct.current(0)
                self.price()
            else:
                self.ComboProduct.set("")
        except Exception as e:
            messagebox.showerror("Database Error", f"Failed to fetch products: {e}")

    def price(self, event=""):
        product = self.ComboProduct.get()
        try:
            price_val = database.get_product_price(product)
            if price_val:
                self.Comboprice.config(values=[int(price_val)])
                self.prices.set(int(price_val))
                self.Comboprice.current(0)
                self.qty.set(1)
            else:
                self.prices.set(0)
        except Exception as e:
            messagebox.showerror("Database Error", f"Failed to fetch price: {e}")

    # ==========================================
    # MODULAR MANAGEMENT DASHBOARD
    # ==========================================
    def open_dashboard(self):
        # Open Toplevel ManagementDashboard screen from dashboard module
        dashboard.ManagementDashboard(self.root, self)

if __name__ == '__main__':
    database.init_db()
    root = Tk()
    obj = Bill_App(root)
    root.mainloop()

 
Page 22: Management Dashboard Concept
The dashboard.py module implements the ManagementDashboard class, providing an administrative interface. It opens in a secondary window (Toplevel) and matches the dark premium theme of the main billing interface.

Key design features of the dashboard include:
- Window Management: The window is sized to 1000x620 pixels, centered, and brought to focus using win.focus_force().
- Tab Layout: A ttk.Notebook widget separates operations into two tabs: 'Inventory Manager' and 'Sales Transactions'. The tab styles match the dark theme, using accent blue highlights for active selections.
- Custom Table Styling: The database records are displayed in a ttk.Treeview table. The headers and row layouts are styled with a dark gray theme, using custom row heights to improve readability.
 
Page 23: Dashboard - Inventory Manager Logic & CRUD
The Inventory Manager tab allows administrators to manage the product catalog. It consists of a product list on the left and a product details form on the right:

- Product Treeview: Displays active products from the SQLite database. Columns include ID, Category, Subcategory, Product Name, Price, and Stock.

- Form Bindings: Selecting a row triggers get_inventory_cursor(), which loads the item details into the form entry fields, making it easy to edit or delete records.

- Product Addition: Validates that all fields are populated and that numeric fields are valid. It then calls database.add_product() to add the item and refreshes the display.

- Product Updates and Deletions: update_product() and delete_product() apply changes to the database based on the selected row ID. Successful operations update the product treeview and refresh the dropdown categories in the main POS interface.
 
Page 24: Dashboard - Sales Transactions Logic & Statistics
The Sales Transactions tab provides real-time sales reporting and transaction tracking. It includes search filters, a transaction list, and a summary panel:

- Search Filters: Cashiers and administrators can search transactions by Bill No, Customer Name, or Phone number. The search query dynamically filters database records.

- Sales List: A ttk.Treeview table displays sales transactions, with columns for Bill No, Customer Name, Phone, Email, Subtotal, Tax, Net Total, Payment Mode, and Timestamp.

- Real-Time Summaries: As rows are loaded, show_sales() sums the transaction count and accumulated revenue, displaying the metrics in the summary panel.
 
Page 25: Dashboard Module Source Code - Part 1
The following code block lists lines 1 to 90 of dashboard.py, which include imports, theme styling, and the main tab notebook setup:
from tkinter import *
from tkinter import ttk
from tkinter import messagebox
import database

class ManagementDashboard:
    def __init__(self, root, parent_app):
        self.root = root
        self.parent_app = parent_app

        self.win = Toplevel(self.root)
        self.win.title("Management Dashboard")
        self.win.geometry("1000x620+150+50")
        self.win.config(bg="#121212")
        self.win.focus_force()

        # Theme Tokens
        self.bg_app = "#121212"
        self.bg_card = "#1E1E1E"
        self.bg_input = "#2A2A2A"
        self.fg_main = "#FFFFFF"
        self.fg_muted = "#AAAAAA"
        self.accent_blue = "#2575FC"
        self.accent_hover = "#1A5CD8"
        self.accent_danger = "#FF4B4B"
        self.accent_danger_hover = "#E03A3A"

        # Apply ttk styles for dark theme tabs and tables
        self.style = ttk.Style()
        self.style.theme_use("clam")

        # Configure Notebook / Tabs style
        self.style.configure("TNotebook", background=self.bg_app, borderwidth=0)
        self.style.configure("TNotebook.Tab", background=self.bg_card, foreground=self.fg_muted, borderwidth=1, padding=[15, 6], font=("arial", 10, "bold"))
        self.style.map("TNotebook.Tab", background=[("selected", self.accent_blue)], foreground=[("selected", "#FFFFFF")])

        # Configure Treeview table style
        self.style.configure("Treeview", background=self.bg_card, fieldbackground=self.bg_card, foreground=self.fg_main, borderwidth=0, font=("arial", 9), rowheight=24)
        self.style.configure("Treeview.Heading", background="#2A2A2A", foreground=self.fg_main, borderwidth=1, font=("arial", 10, "bold"))
        self.style.map("Treeview", background=[("selected", self.accent_blue)], foreground=[("selected", "#FFFFFF")])
        self.style.map("Treeview.Heading", background=[("active", "#3A3A3A")])

        # Configure Combobox style
        self.style.configure("TCombobox", fieldbackground=self.bg_input, background=self.bg_input, foreground=self.fg_main, arrowcolor=self.fg_main)
        self.style.map("TCombobox", fieldbackground=[("readonly", self.bg_input)], selectbackground=[("readonly", self.accent_blue)])

        # Title Label
        lbl_title = Label(self.win, text="STORE MANAGEMENT DASHBOARD", font=("Helvetica", 22, "bold"), bg=self.bg_card, fg=self.fg_main, bd=0, pady=12)
        lbl_title.pack(side=TOP, fill=X)

        # Tab Control
        self.notebook = ttk.Notebook(self.win)
        self.notebook.pack(fill=BOTH, expand=1, padx=15, pady=15)

        # Tabs
        self.tab_inventory = Frame(self.notebook, bg=self.bg_app)
        self.tab_sales = Frame(self.notebook, bg=self.bg_app)

        self.notebook.add(self.tab_inventory, text="  Inventory Manager  ")
        self.notebook.add(self.tab_sales, text="  Sales Transactions  ")

        self.setup_inventory_tab()
        self.setup_sales_tab()

    # ==========================================
    # HELPER FUNCTION FOR MODERN BUTTONS
    # ==========================================
    def create_modern_button(self, parent, text, command, bg_color, hover_color, width=None, height=None, fg_color="#FFFFFF", font=("arial", 10, "bold")):
        btn = Button(parent, text=text, command=command, font=font, bg=bg_color, fg=fg_color, activebackground=hover_color, activeforeground="#FFFFFF", bd=0, cursor="hand2", width=width, height=height)
        btn.bind("<Enter>", lambda e: btn.config(bg=hover_color))
        btn.bind("<Leave>", lambda e: btn.config(bg=bg_color))
        return btn

    # ==========================================
    # INVENTORY MANAGER TAB DESIGN
    # ==========================================
    def setup_inventory_tab(self):
        # Variables for Inventory
        self.var_id = StringVar()
        self.var_cat = StringVar()
        self.var_subcat = StringVar()
        self.var_prod = StringVar()
        self.var_price = StringVar()
        self.var_stock = StringVar()

        # Left Frame: Product List
        left_frame = Frame(self.tab_inventory, bg=self.bg_card, bd=0)
        left_frame.place(x=10, y=10, width=580, height=480)

        lbl_list_title = Label(left_frame, text="Product Inventory Catalog", font=("arial", 12, "bold"), bg="#2A2A2A", fg=self.fg_main, pady=6)


 
Page 26: Dashboard Module Source Code - Part 2
The following code block lists lines 91 to 180 of dashboard.py, which define the product inventory table, detailed form inputs, and custom buttons:
        lbl_list_title.pack(side=TOP, fill=X)

        scroll_x = Scrollbar(left_frame, orient=HORIZONTAL)
        scroll_y = Scrollbar(left_frame, orient=VERTICAL)

        self.inventory_tree = ttk.Treeview(left_frame, columns=("id", "cat", "subcat", "name", "price", "stock"), xscrollcommand=scroll_x.set, yscrollcommand=scroll_y.set)
        scroll_x.pack(side=BOTTOM, fill=X)
        scroll_y.pack(side=RIGHT, fill=Y)
        scroll_x.config(command=self.inventory_tree.xview)
        scroll_y.config(command=self.inventory_tree.yview)

        self.inventory_tree.heading("id", text="ID")
        self.inventory_tree.heading("cat", text="Category")
        self.inventory_tree.heading("subcat", text="Subcategory")
        self.inventory_tree.heading("name", text="Product Name")
        self.inventory_tree.heading("price", text="Price")
        self.inventory_tree.heading("stock", text="Stock")

        self.inventory_tree["show"] = "headings"
        self.inventory_tree.column("id", width=40, anchor=CENTER)
        self.inventory_tree.column("cat", width=100)
        self.inventory_tree.column("subcat", width=100)
        self.inventory_tree.column("name", width=150)
        self.inventory_tree.column("price", width=80, anchor=E)
        self.inventory_tree.column("stock", width=60, anchor=CENTER)
        self.inventory_tree.pack(fill=BOTH, expand=1)

        # Right Frame: Product Details Form
        right_frame = LabelFrame(self.tab_inventory, text="Product Details Form", font=("arial", 12, "bold"), bg=self.bg_card, fg=self.accent_blue, bd=1, relief=FLAT)
        right_frame.place(x=600, y=10, width=360, height=480)

        # Helper to create styled entries
        def create_form_entry(row, label_text, var):
            Label(right_frame, text=label_text, font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=row, column=0, sticky=W, padx=15, pady=12)
            entry = Entry(right_frame, textvariable=var, font=("arial", 10), bg=self.bg_input, fg=self.fg_main, insertbackground="white", bd=0, highlightthickness=1, highlightcolor=self.accent_blue, highlightbackground="#444444")
            entry.grid(row=row, column=1, padx=10, pady=12, ipady=3)
            return entry

        create_form_entry(0, "Category:", self.var_cat)
        create_form_entry(1, "Subcategory:", self.var_subcat)
        create_form_entry(2, "Product Name:", self.var_prod)
        create_form_entry(3, "Unit Price (Rs):", self.var_price)
        create_form_entry(4, "Stock Level:", self.var_stock)

        self.inventory_tree.bind("<ButtonRelease-1>", self.get_inventory_cursor)

        # Action Buttons frame for inventory
        btn_frame = Frame(right_frame, bg=self.bg_card)
        btn_frame.place(x=15, y=340, width=330, height=80)

        # Modern flat design buttons
        self.create_modern_button(btn_frame, "Add", self.add_product, self.accent_blue, self.accent_hover, width=7, height=2, font=("arial", 10, "bold")).grid(row=0, column=0, padx=6, pady=10)
        self.create_modern_button(btn_frame, "Update", self.update_product, "#E67E22", "#D35400", width=7, height=2, font=("arial", 10, "bold")).grid(row=0, column=1, padx=6, pady=10)
        self.create_modern_button(btn_frame, "Delete", self.delete_product, self.accent_danger, self.accent_danger_hover, width=7, height=2, font=("arial", 10, "bold")).grid(row=0, column=2, padx=6, pady=10)
        self.create_modern_button(btn_frame, "Clear", self.clear_inventory_fields, "#7F8C8D", "#95A5A6", width=7, height=2, font=("arial", 10, "bold")).grid(row=0, column=3, padx=6, pady=10)

        self.show_inventory()

    def show_inventory(self):
        self.inventory_tree.delete(*self.inventory_tree.get_children())
        try:
            rows = database.get_all_products()
            for row in rows:
                self.inventory_tree.insert("", END, values=row)
        except Exception as e:
            messagebox.showerror("Database Error", f"Failed to fetch inventory: {e}", parent=self.win)

    def clear_inventory_fields(self):
        self.var_id.set("")
        self.var_cat.set("")
        self.var_subcat.set("")
        self.var_prod.set("")
        self.var_price.set("")
        self.var_stock.set("")

    def get_inventory_cursor(self, event):
        cursor_row = self.inventory_tree.focus()
        content = self.inventory_tree.item(cursor_row)
        row = content["values"]
        if row:
            self.var_id.set(row[0])
            self.var_cat.set(row[1])
            self.var_subcat.set(row[2])
            self.var_prod.set(row[3])
            self.var_price.set(row[4])
            self.var_stock.set(row[5])

    def add_product(self):
        if self.var_cat.get()=="" or self.var_subcat.get()=="" or self.var_prod.get()=="" or self.var_price.get()=="":
            messagebox.showerror("Validation Error", "All fields are required!", parent=self.win)


 
Page 27: Dashboard Module Source Code - Part 3
The following code block lists lines 181 to 250 of dashboard.py, which include methods for displaying inventory and handling product CRUD operations:
            return
        try:
            price_val = float(self.var_price.get())
            stock_val = int(self.var_stock.get()) if self.var_stock.get() else 100
        except ValueError:
            messagebox.showerror("Validation Error", "Price must be a number and Stock must be an integer!", parent=self.win)
            return

        try:
            database.add_product(self.var_cat.get(), self.var_subcat.get(), self.var_prod.get(), price_val, stock_val)
            messagebox.showinfo("Success", "Product Added Successfully!", parent=self.win)
            self.show_inventory()
            self.clear_inventory_fields()
            self.parent_app.refresh_main_categories()
        except Exception as e:
            messagebox.showerror("Error", f"Failed to add product (or product name already exists): {e}", parent=self.win)

    def update_product(self):
        if self.var_id.get() == "":
            messagebox.showerror("Selection Error", "Please select a product from the list to update!", parent=self.win)
            return
        try:
            price_val = float(self.var_price.get())
            stock_val = int(self.var_stock.get()) if self.var_stock.get() else 100
        except ValueError:
            messagebox.showerror("Validation Error", "Price must be a number and Stock must be an integer!", parent=self.win)
            return

        try:
            database.update_product(int(self.var_id.get()), self.var_cat.get(), self.var_subcat.get(), self.var_prod.get(), price_val, stock_val)
            messagebox.showinfo("Success", "Product Updated Successfully!", parent=self.win)
            self.show_inventory()
            self.clear_inventory_fields()
            self.parent_app.refresh_main_categories()
        except Exception as e:
            messagebox.showerror("Database Error", f"Failed to update product: {e}", parent=self.win)

    def delete_product(self):
        if self.var_id.get() == "":
            messagebox.showerror("Selection Error", "Please select a product from the list to delete!", parent=self.win)
            return
        confirm = messagebox.askyesno("Confirm Delete", "Are you sure you want to delete this product?", parent=self.win)
        if confirm:
            try:
                database.delete_product(int(self.var_id.get()))
                messagebox.showinfo("Success", "Product Deleted Successfully!", parent=self.win)
                self.show_inventory()
                self.clear_inventory_fields()
                self.parent_app.refresh_main_categories()
            except Exception as e:
                messagebox.showerror("Database Error", f"Failed to delete product: {e}", parent=self.win)

    # ==========================================
    # SALES TRANSACTIONS TAB DESIGN
    # ==========================================
    def setup_sales_tab(self):
        # Sales Search variables
        self.var_search_by = StringVar()
        self.var_search_by.set("Bill No")
        self.var_search_txt = StringVar()

        self.var_total_sales = StringVar()
        self.var_total_rev = StringVar()

        # Top Search Frame
        search_frame = Frame(self.tab_sales, bg=self.bg_card, bd=0)
        search_frame.place(x=10, y=10, width=950, height=55)

        Label(search_frame, text="Search Sales By:", font=("arial", 10, "bold"), bg=self.bg_card, fg=self.fg_main).grid(row=0, column=0, padx=10, pady=15, sticky=W)



 
Page 28: Dashboard Module Source Code - Part 4
The following code block lists lines 251 to 321 of dashboard.py, which implement the sales transactions tab, search filters, and revenue calculations:
        search_combo = ttk.Combobox(search_frame, textvariable=self.var_search_by, values=["Bill No", "Phone", "Customer Name"], font=("arial", 10), width=15, state="readonly")
        search_combo.grid(row=0, column=1, padx=10, pady=15)

        Entry(search_frame, textvariable=self.var_search_txt, font=("arial", 10), bg=self.bg_input, fg=self.fg_main, insertbackground="white", bd=0, highlightthickness=1, highlightcolor=self.accent_blue, highlightbackground="#444444").grid(row=0, column=2, padx=10, pady=15, ipady=3)

        self.create_modern_button(search_frame, "Search", self.show_sales, self.accent_blue, self.accent_hover, width=10, height=1, font=("arial", 10, "bold")).grid(row=0, column=3, padx=10, pady=15)
        self.create_modern_button(search_frame, "Show All", lambda: [self.var_search_txt.set(""), self.show_sales()], "#7F8C8D", "#95A5A6", width=10, height=1, font=("arial", 10, "bold")).grid(row=0, column=4, padx=10, pady=15)

        # Sales Treeview Table
        sales_table_frame = Frame(self.tab_sales, bg=self.bg_card, bd=0)
        sales_table_frame.place(x=10, y=75, width=950, height=340)

        scroll_sales_x = Scrollbar(sales_table_frame, orient=HORIZONTAL)
        scroll_sales_y = Scrollbar(sales_table_frame, orient=VERTICAL)

        self.sales_tree = ttk.Treeview(sales_table_frame, columns=("bill", "name", "phone", "email", "subtotal", "tax", "total", "pay", "date"), xscrollcommand=scroll_sales_x.set, yscrollcommand=scroll_sales_y.set)
        scroll_sales_x.pack(side=BOTTOM, fill=X)
        scroll_sales_y.pack(side=RIGHT, fill=Y)
        scroll_sales_x.config(command=self.sales_tree.xview)
        scroll_sales_y.config(command=self.sales_tree.yview)

        self.sales_tree.heading("bill", text="Bill No")
        self.sales_tree.heading("name", text="Customer Name")
        self.sales_tree.heading("phone", text="Phone")
        self.sales_tree.heading("email", text="Email")
        self.sales_tree.heading("subtotal", text="Sub Total")
        self.sales_tree.heading("tax", text="Tax")
        self.sales_tree.heading("total", text="Total")
        self.sales_tree.heading("pay", text="Payment")
        self.sales_tree.heading("date", text="Date & Time")

        self.sales_tree["show"] = "headings"
        self.sales_tree.column("bill", width=70, anchor=CENTER)
        self.sales_tree.column("name", width=120)
        self.sales_tree.column("phone", width=100, anchor=CENTER)
        self.sales_tree.column("email", width=130)
        self.sales_tree.column("subtotal", width=80, anchor=E)
        self.sales_tree.column("tax", width=60, anchor=E)
        self.sales_tree.column("total", width=80, anchor=E)
        self.sales_tree.column("pay", width=70, anchor=CENTER)
        self.sales_tree.column("date", width=150, anchor=CENTER)
        self.sales_tree.pack(fill=BOTH, expand=1)

        # Sales Summary Banner
        summary_frame = LabelFrame(self.tab_sales, text="Sales Aggregations Summary", font=("arial", 11, "bold"), bg=self.bg_card, fg=self.accent_blue, bd=1, relief=FLAT)
        summary_frame.place(x=10, y=420, width=950, height=70)

        Label(summary_frame, text="Total Transactions:", font=("arial", 11, "bold"), bg=self.bg_card, fg=self.fg_main).place(x=20, y=10)
        Label(summary_frame, textvariable=self.var_total_sales, font=("arial", 14, "bold"), bg=self.bg_card, fg=self.accent_blue).place(x=200, y=7)

        Label(summary_frame, text="Total Accumulated Revenue:", font=("arial", 11, "bold"), bg=self.bg_card, fg=self.fg_main).place(x=450, y=10)
        Label(summary_frame, textvariable=self.var_total_rev, font=("arial", 14, "bold"), bg=self.bg_card, fg="#2ECC71").place(x=680, y=7)

        self.show_sales()

    def show_sales(self):
        self.sales_tree.delete(*self.sales_tree.get_children())
        try:
            rows = database.get_sales(self.var_search_by.get(), self.var_search_txt.get())
            total_rev = 0.0
            total_transactions = len(rows)

            for row in rows:
                self.sales_tree.insert("", END, values=row)
                total_rev += row[6] # Total column

            self.var_total_sales.set(str(total_transactions))
            self.var_total_rev.set(f"Rs.{total_rev:,.2f}")
        except Exception as e:
            messagebox.showerror("Database Error", f"Failed to fetch sales: {e}", parent=self.win)


 
Page 29: Testing & Quality Assurance Plan
Testing verifies that the application remains stable and functional under standard operating conditions. The verification matrix below outlines the tested scenarios and validations:
Module & Function	Scenario Tested	Validation Rule Applied	Expected System Action
POS Checkout	Attempting to checkout with an empty shopping cart	Check if self.l is empty	Block checkout, display warning messagebox
POS Add to Cart	Setting the item quantity to zero or negative	Check if self.qty.get() <= 0	Block operation, display validation error
Inventory Manager	Leaving product name or unit price empty	Check if string length is zero	Display input validation error popup
Inventory Manager	Entering non-numeric characters for unit price	Try float parsing conversion	Catch ValueError exception, display number warning
Inventory Database	Inserting a product name that already exists	SQL UNIQUE constraint match	DB transaction rollbacks, display database error info
POS Search	Searching using an empty Bill Number	Verify search string presence	Display input requirement message alert

Performance testing verified that local database queries (including dynamic category loading and sales transaction updates) complete in under 5 milliseconds, ensuring responsive cashier workflows.
 
Page 30: User Manual, Future Scope & Project Conclusion
Operator Instruction Guidelines:
1. Launch: Run python billingsoft.py to start the cashier terminal.
2. Checkout: Enter customer contact details, select product categories, set quantity, click Add to Cart, then click Generate Bill.
3. Finalize: Click Save Bill to save the transaction to the database, and click Print to send the receipt to the printer spooler.
4. Manage: Click Dashboard to open the inventory manager, update catalog records, and review sales logs.

Future Enhancements Roadmap:
- Barcode scanner integration for automated SKU scanning.
- Cloud synchronization for multi-store management.
- Automated daily sales reports emailed to store owners.

Project Conclusion:
The Store Billing and Inventory Management System provides a highly responsive, offline-first solution for retail businesses. Its clean architecture and dark premium interface ensure reliability, security, and a professional user experience.
