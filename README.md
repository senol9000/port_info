# port_info
Trabzon port anchorage and pilot area info page

# Trabzon Port – Anchorage Areas Map

Interactive, multilingual web map showing **Trabzon Port anchorage areas**, **port administrative boundaries**, and **pilot boarding point**, built with **Leaflet** and **OpenStreetMap**.

🔗 Live example: https://port.senol.tr

---

## 🌍 Features

- 🗺️ **Interactive map (Leaflet + OpenStreetMap)**
- 📐 **Anchorage areas drawn as real polygons**
- 🚢 **Port administrative boundaries** shown as **true-north (vertical) lines**
- 🧭 **Pilot boarding / disembarking point** marked as a point
- ⚠️ **Dangerous cargo anchorage area** highlighted in **red**
- 🎨 Different colors for each anchorage type
- 🧾 **Collapsible legend** (mobile-friendly)
- 🌐 **Multilingual UI**  
  - English (default)  
  - Turkish  
  - Russian
- 📱 **Fully responsive / mobile-friendly**
- 🔒 Works perfectly behind **Cloudflare Tunnel / Cloudflare SSL**
- 🧩 Single-file deployment (`index.html`)

---

## 🎨 Anchorage Area Classification

| Area | Color | Description |
|-----|------|-------------|
| Area 1 | 🔵 Blue | Non-dangerous cargo & military vessel anchorage area |
| Area 2 | 🔴 Red | **Dangerous cargo anchorage area** |
| Area 3 | 🟢 Green | Long-stay non-dangerous cargo anchorage area |

---

## 🌐 Legend (Multilingual)

Legend text automatically adapts to selected language:

- **EN:** Dangerous Cargo Anchorage Area  
- **TR:** Tehlikeli Yük Demirleme Sahası  
- **RU:** Якорная стоянка для опасных грузов  

Legend can be **collapsed / expanded** and remembers its state.

---

## 📁 Project Structure

```text
.
├── index.html   # Complete application (HTML + CSS + JS)
└── README.md    # Project documentation


🚀 Deployment
Option 1: Static Hosting

Upload index.html to any static web server:

Apache

Nginx

GitHub Pages

Cloudflare Pages
