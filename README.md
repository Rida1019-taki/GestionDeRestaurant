<div align="center">

# 🍽️ Restaurant Management Suite
### Automated Order Processing, Menu Catalog & Table Billing System in Java

[![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![OOP](https://img.shields.io/badge/Paradigm-Clean_OOP_Architecture-brightgreen?style=for-the-badge)](#-system-architecture)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

<p align="center">
  A Java desktop and terminal application designed for culinary businesses to streamline dine-in table reservations, order dish assembly, kitchen tickets, and billing settlement.
</p>

[Architecture](#-system-architecture) • [Getting Started](#-getting-started) • [Author](#-author)

</div>

---

## 📌 Overview

**Restaurant Management Suite** handles day-to-day hospitality operations. It organizes menu items (starters, mains, desserts, drinks), tracks table availability, records customer orders, and calculates receipts with taxes.

---

## ✨ Key Features

- 📜 **Menu Item Catalog:** Categorized dish inventory with pricing, ingredients, and availability toggles.
- 🪑 **Table & Seating Management:** Track occupied vs. free dining tables in real time.
- 🧾 **Bill Generation:** Automatic itemized receipt calculation for dining parties.

---

## 🏗️ System Architecture

```mermaid
classDiagram
    class Plat {
        -String nom
        -double prix
        -String categorie
    }
    class Table {
        -int numero
        -int capacite
        -boolean occupee
    }
    class CommandeRestaurant {
        -int id
        -Table table
        -List~Plat~ plats
        +calculerTotal() double
    }
    CommandeRestaurant --> Table : Assigned to
    CommandeRestaurant o-- Plat : Contains
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/Rida1019-taki/GestionDeRestaurant.git
cd GestionDeRestaurant
javac -d bin src/*.java
java -cp bin Main
```

---

## 👨‍💻 Author

**Rida Taki**  
*Full Stack & Mobile Developer | Java, Spring Boot, React, Flutter*

- 🌐 **Portfolio:** [www.ridataki.dev](https://www.ridataki.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/rida-taki-bb44a8350](https://www.linkedin.com/in/rida-taki-bb44a8350)
- 🐙 **GitHub:** [@Rida1019-taki](https://github.com/Rida1019-taki)
- ✉️ **Email:** [takirida72@gmail.com](mailto:takirida72@gmail.com)

---

<div align="center">
  <sub>Built with ❤️ by Rida Taki. If you found this repository useful, consider giving it a ⭐!</sub>
</div>
