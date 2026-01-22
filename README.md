# Viraj-Sapkal
The website use phor phone daitels
[
  {
    "name": "iPhone 16 Pro",
    "brand": "Apple",
    "price": "₹95,000",
    "ram": "8GB",
    "storage": "256GB",
    "battery": "4200mAh",
    "camera": "48MP + 12MP",
    "release_year": 2025
  },
  {
    "name": "Samsung Galaxy Z Flip 6",
    "brand": "Samsung",
    "price": "₹85,000",
    "ram": "12GB",
    "storage": "512GB",
    "battery": "3700mAh",
    "camera": "50MP + 12MP",
    "release_year": 2025
  },
  {
    "name": "Realme C72",
    "brand": "Realme",
    "price": "₹22,000",
    "ram": "6GB",
    "storage": "128GB",
    "battery": "5000mAh",
    "camera": "64MP + 8MP",
    "release_year": 2025
  },
  {
    "name": "OnePlus 13",
    "brand": "OnePlus",
    "price": "₹55,000",
    "ram": "12GB",
    "storage": "256GB",
    "battery": "4800mAh",
    "camera": "50MP + 50MP",
    "release_year": 2025
  }
]<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Smartphone Hub</title>
    <style>
        body { font-family: Arial, sans-serif; margin: 20px; }
        .search { margin-bottom: 20px; }
        .phone { border: 1px solid #ccc; padding: 10px; margin: 10px 0; display: flex; }
        .phone img { width: 100px; height: 100px; margin-right: 10px; }
        .details { flex: 1; }
    </style>
</head>
<body>
    <h1>Smartphone Hub - All Details & Prices</h1>
    <div class="search">
        <input type="text" id="search" placeholder="Search by brand or model...">
        <button onclick="filterPhones()">Search</button>
    </div>
    <div id="phones">
        <!-- Dummy data; replace with dynamic content -->
        <div class="phone" data-brand="Samsung">
            <img src="https://via.placeholder.com/100" alt="Samsung Galaxy S23">
            <div class="details">
                <h3>Samsung Galaxy S23</h3>
                <p><strong>Specs:</strong> 8GB RAM, 128GB Storage, 50MP Camera, 3900mAh Battery</p>
                <p><strong>Price:</strong> ₹79,999 (Flipkart) | $799 (Amazon)</p>
            </div>
        </div>
        <div class="phone" data-brand="Apple">
            <img src="https://via.placeholder.com/100" alt="iPhone 15">
            <div class="details">
                <h3>iPhone 15</h3>
                <p><strong>Specs:</strong> 6GB RAM, 128GB Storage, 48MP Camera, 3349mAh Battery</p>
                <p><strong>Price:</strong> ₹79,900 (Apple Store) | $799 (Best Buy)</p>
						</div>
</body>
</html>
const phones2025 = [
  {name: "iPhone 16 Pro", brand: "Apple", price: "₹95,000", ram: "8GB", storage: "256GB", battery: "4200mAh", camera: "48MP + 12MP"},
  {name: "Samsung Galaxy Z Flip 6", brand: "Samsung", price: "₹85,000", ram: "12GB", storage: "512GB", battery: "3700mAh", camera: "50MP + 12MP"},
  {name: "Realme C72", brand: "Realme", price: "₹22,000", ram: "6GB", storage: "128GB", battery: "5000mAh", camera: "64MP + 8MP"},
  {name: "OnePlus 13", brand: "OnePlus", price: "₹55,000", ram: "12GB", storage: "256GB", battery: "4800mAh", camera: "50MP + 50MP"}
];

// Example: display in console
phones2025.forEach(phone => {
    console.log(`${phone.name} | ${phone.brand} | ${phone.price}`);
});const phones2025 = [
  {name: "iPhone 16 Pro", brand: "Apple", price: "₹95,000", ram: "8GB", storage: "256GB", battery: "4200mAh", camera: "48MP + 12MP"},
  {name: "Samsung Galaxy Z Flip 6", brand: "Samsung", price: "₹85,000", ram: "12GB", storage: "512GB", battery: "3700mAh", camera: "50MP + 12MP"},
  {name: "Realme C72", brand: "Realme", price: "₹22,000", ram: "6GB", storage: "128GB", battery: "5000mAh", camera: "64MP + 8MP"},
  {name: "OnePlus 13", brand: "OnePlus", price: "₹55,000", ram: "12GB", storage: "256GB", battery: "4800mAh", camera: "50MP + 50MP"}
];

// Example: display in console
phones2025.forEach(phone => {
    console.log(`${phone.name} | ${phone.brand} | ${phone.price}`);
});<table border="1">
  <tr>
    <th>Name</th>
    <th>Brand</th>
    <th>Price</th>
    <th>RAM</th>
    <th>Storage</th>
    <th>Battery</th>
    <th>Camera</th>
    <th>Release Year</th>
  </tr>
  <tr>
    <td>iPhone 16 Pro</td>
    <td>Apple</td>
    <td>₹95,000</td>
    <td>8GB</td>
    <td>256GB</td>
    <td>4200mAh</td>
    <td>48MP + 12MP</td>
    <td>2025</td>
  </tr>
  <tr>
    <td>Samsung Galaxy Z Flip 6</td>
    <td>Samsung</td>
    <td>₹85,000</td>
    <td>12GB</td>
    <td>512GB</td>
    <td>3700mAh</td>
    <td>50MP + 12MP</td>
    <td>2025</td>
  </tr>
  <tr>
    <td>Realme C72</td>
    <td>Realme</td>
    <td>₹22,000</td>
    <td>6GB</td>
    <td>128GB</td>
    <td>5000mAh</td>
    <td>64MP + 8MP</td>
    <td>2025</td>
  </tr>
  <tr>
    <td>OnePlus 13</td>
    <td>OnePlus</td>
    <td>₹55,000</td>
    <td>12GB</td>
    <td>256GB</td>
    <td>4800mAh</td>
    <td>50MP + 50MP</td>
    <td>2025</td>
  </tr>
</table>[
  {
    "name": "iPhone 16 Pro",
    "brand": "Apple",
    "price": "₹95,000",
    "ram": "8GB",
    "storage": "256GB",
    "battery": "4200mAh",
    "camera": "48MP + 12MP",
    "release_year": 2025
  },
  {
    "name": "Samsung Galaxy Z Flip 6",
    "brand": "Samsung",
    "price": "₹85,000",
    "ram": "12GB",
    "storage": "512GB",
    "battery": "3700mAh",
    "camera": "50MP + 12MP",
    "release_year": 2025
  },
  {
    "name": "Realme C72",
    "brand": "Realme",
    "price": "₹22,000",
    "ram": "6GB",
    "storage": "128GB",
    "battery": "5000mAh",
    "camera": "64MP + 8MP",
    "release_year": 2025
  },
  {
    "name": "OnePlus 13",
    "brand": "OnePlus",
    "price": "₹55,000",
    "ram": "12GB",
    "storage": "256GB",
    "battery": "4800mAh",
    "camera": "50MP + 50MP",
    "release_year": 2025
  }
]
<!DOCTYPE html>
<html>
<head>
  <title>Mobile Phone Info 2025</title>
</head>
<body>
  <h1>Latest Phones 2025</h1>
  <input type="text" id="searchInput" placeholder="Search phone name..."/>
  <button onclick="searchPhone()">Search</button>
  <div id="results"></div>

  <script>
    function searchPhone() {
      let query = document.getElementById("searchInput").value;
      let url = `https://api-mobilespecs.azharimm.site/v2/search?q=${encodeURIComponent(query)}`;

      fetch(url)
        .then(response => response.json())
        .then(data => {
          let html = "";
          if (data && data.data && data.data.phones) {
            data.data.phones.forEach(phone => {
              html += `
                <div style="border:1px solid black; margin:8px; padding:8px;">
                  <h3>${phone.phone_name}</h3>
                  <p>Brand: ${phone.brand}</p>
                </div>
              `;
            });
          } else {
            html = "<p>No phones found!</p>";
          }
          document.getElementById("results").innerHTML = html;
        })
        .catch(err => {
          document.getElementById("results").innerHTML = "<p>Error fetching data</p>";
        });
    }
  </script>
</body>
</html>[
  {"name":"Moto G35 5G","price":"₹9,999","ram":"4GB","storage":"128GB","battery":"5000mAh","camera":"50MP","category":"budget"},
  {"name":"Redmi A4 5G","price":"₹7,998","ram":"4GB","storage":"64GB","battery":"5160mAh","camera":"50MP","category":"budget"},
  {"name":"Poco M7 5G","price":"₹9,499","ram":"4GB","storage":"128GB","battery":"5000mAh","camera":"50MP","category":"budget"},
  {"name":"Realme P4x 5G","price":"₹16,999","ram":"?","storage":"?","battery":"7000mAh","camera":"?","category":"mid"},
  {"name":"Samsung Galaxy A17 5G","price":"₹18,999","ram":"6GB/8GB","storage":"?","battery":"5000mAh","camera":"50MP","category":"mid"},
  {"name":"iQOO Z10 5G","price":"₹13,499","ram":"8GB/12GB","storage":"128GB/256GB","battery":"?","camera":"?","category":"mid"},
  {"name":"Vivo Y400 5G","price":"₹21,999","ram":"8GB","storage":"128GB/256GB","battery":"6000mAh","camera":"50MP","category":"mid"},
  {"name":"Google Pixel 8a","price":"₹34,999","ram":"8GB","storage":"256GB","battery":"4500mAh","camera":"64MP","category":"upper"},
  {"name":"Vivo V50","price":"₹34,999","ram":"8GB","storage":"128GB","battery":"6000mAh","camera":"50MP","category":"upper"},
  {"name":"Google Pixel 9a","price":"₹49,999","ram":"8GB","storage":"256GB","battery":"5100mAh","camera":"48MP","category":"upper"},
  {"name":"Samsung Galaxy A36","price":"₹32,999","ram":"8GB/12GB","storage":"128GB/256GB","battery":"5000mAh","camera":"50MP","category":"upper"}
]
