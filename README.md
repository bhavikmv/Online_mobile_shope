Admin Login (Demo Credentials)
Email: admin@gmail.com
Password: admin123

# Online_mobile_shope
📱 Phonora – Online Mobile Shop
“Power in Your Palm”

Phonora is a fully working e-commerce style mobile shopping system built using PHP, MySQL, HTML, CSS, and JavaScript.
It includes separate Admin and Client modules, product management, variants, cart system, billing, and more.
Designed with a clean UI and responsive layout for all devices.

🚀 Features Overview
🔹 Client Side
Mobile shop home page
View products with images, RAM/ROM variants, price
Add to cart
Update cart quantities
Remove items
Checkout
Bill generate (Convert to PDF)
Responsive for all devices (mobile, tablet, desktop)

🔹 Admin Side
Admin login & authentication
Manage products
Manage product variants (RAM, ROM, price)
Manage brands
Manage suppliers
Manage stock
Manage bank accounts
View orders and customer details
Upload and store product images
Simple, secure forms with validations

🗄️ Database Structure (Admin Module)
Latest schema includes:
admins
products
product_variants
brands
suppliers
stock
bank_accounts
Image uploads save only the image filename, actual files stored in /uploads/.

🧩 Tech Stack
Frontend
HTML5
CSS3
JavaScript (Vanilla)
Backend
PHP (Procedural)
MySQL Database
Other
Session-based login
PDF generation for bill
Responsive UI

Move this project.
xampp/htdocs/phonora

Import Database
Open phpMyAdmin
Create database phonora
Import phonora.sql file

🧾 Bill Generation
Cart → Checkout → Generate Bill
Bill converted to PDF
Includes customer details, items, quantity, total amount
