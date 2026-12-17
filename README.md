AP Store — Dark E-Commerce Website
A complete, single-page e-commerce website with a dark theme, built using plain HTML, CSS, and JavaScript — no frameworks, no dependencies.

📁 Project Structure
text

ap-ecommerce/
├── index.html      # Page structure & content
├── style.css       # All dark-theme styling
├── script.js       # Products, cart, search & budget logic
├── README.md       # This file
└── images/         # 14 product photos
    ├── headphones.jpg
    ├── smartwatch.jpg
    ├── keyboard.jpg
    ├── drone.jpg
    ├── backpack.jpg
    ├── tv.jpg
    ├── mouse.jpg
    ├── speaker.jpg
    ├── phone.jpg
    ├── laptop.jpg
    ├── earbuds.jpg
    ├── controller.jpg
    ├── camera.jpg
    └── shoes.jpg
🚀 How to Run
Extract the ZIP file anywhere on your computer.
Open 
index.html
 in any modern browser (Chrome, Edge, Firefox, Safari).
That's it — no server or internet required.
Keep the images/ folder in the same directory as 
index.html
, or the product photos won't load.

✨ Features
Dark theme — charcoal background with gold accent colors
14 real products with generated product photography
Live search — filter products by name or brand as you type
Shopping cart — slide-out drawer with add/remove items, quantity controls (− / +), and a running total
Budget calculator — automatically computes:
Total products (SKUs)
Units in stock
Inventory budget (price × stock)
Retail value at MRP
Total customer savings
Average product price
Toast notifications — "Added to cart ✓" feedback
Responsive design — works on desktop, tablet, and mobile
🛍️ Product Catalog
#	Product	Price	Stock
1	Wireless Noise-Cancelling Headphones	₹4,999	120
2	Smart Watch Series X	₹6,499	85
3	Mechanical Gaming Keyboard	₹3,299	60
4	Pro Camera Drone 4K	₹15,999	25
5	Minimal Leather Backpack	₹2,799	150
6	4K Ultra HD Smart TV 55"	₹34,999	30
7	Ergonomic Wireless Mouse	₹1,499	200
8	Portable Bluetooth Speaker	₹2,299	95
9	Flagship Smartphone Pro 5G	₹54,999	40
10	UltraSlim Notebook 14"	₹62,999	35
11	True Wireless Earbuds Pro	₹3,499	180
12	Wireless Game Controller	₹4,299	70
13	DSLR Camera 24MP + Lens Kit	₹48,999	20
14	Performance Running Shoes	₹3,999	110
Budget totals: 1,220 units · ₹1,04,93,780 inventory value · ₹1,41,41,280 at MRP

🔧 Customization
Add a product: append an object to the products array in 
script.js
:
JavaScript

{ id: 15, name: "Product Name", brand: "AP Brand", img: "images/photo.jpg",
  price: 999, old: 1499, rating: 4.5, stock: 50, badge: "NEW", badgeType: "" }
The budget section re-calculates automatically.
Change colors: edit the CSS variables at the top of 
style.css
 (--bg, --accent, etc.).
Change prices/stock: edit the values in the products array in 
script.js
.
📄 License
Free to use for personal and commercial projects.
