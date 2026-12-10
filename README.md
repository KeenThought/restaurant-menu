
# 🍽️ Restaurant Menu App

> **The story.** A one-day React and Vite exercise from October 2024: a restaurant menu split into small reusable components (navbar, categories, items, reviews, contact). Practice in breaking a page into parts.
>
> *Learning project, finished. Kept here as part of my journey.*

Welcome to the **Restaurant Menu App** – a dynamic, visually engaging restaurant menu built with **React** and **Vite**. This app showcases a variety of delicious starters, main courses, vegan options, drinks, and desserts with images and descriptions. Perfect for restaurant owners to present their menus in an interactive, modern style!

![menu-preview](https://firebasestorage.googleapis.com/v0/b/adminstorage-3213f.appspot.com/o/Screenshot%202024-10-14%20at%2011.47.37%E2%80%AFAM.png?alt=media&token=13a3b49c-f649-4bbc-9b62-5189e0315807) <!-- Replace with a screenshot of your app -->

---

## 🌟 Features

- **Interactive Menu**: Browse through multiple categories, including starters, main courses, vegan options, drinks, and desserts.
- **Responsive Design**: Optimized for desktops, tablets, and mobile devices.
- **Dynamic Components**: Built with reusable React components for a seamless user experience.
- **Image Support**: Each item includes an image for a visually rich presentation.
- **Vite + SWC for Speed**: Fast and efficient development experience with Vite and SWC.

---

## 📋 Table of Contents

- [Demo](#-demo)
- [Installation](#-installation)
- [Usage](#-usage)
- [Project Structure](#-project-structure)
- [Technologies Used](#-technologies-used)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🎉 Demo

Check out the live demo [here](https://your-demo-link.com) (or add instructions on running it locally).

---

## ⚙️ Installation

To get started, follow these steps:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Breachfix/restaurant-menu.git
   cd restaurant-menu

	2.	Install dependencies:

npm install


	3.	Run the development server:

npm run dev


	4.	Open the app:
Open http://localhost:5173 to view it in the browser.

🚀 Usage

	•	Explore the Menu: Navigate through the menu categories like Starters, Vegan Options, Drinks, and Desserts.
	•	Image Preview: Each item has a picture to make the menu visually attractive.
	•	Price and Description: View prices and descriptions for each item.

## 📂 Project Structure

```plaintext
restaurant-menu/
├── public/
│   └── images/                   # Contains images used in the menu (e.g., food photos)
│       ├── Anti-Inflammatory-Vegan-Green-Smoothie.jpg
│       ├── bruschetta.jpg
│       ├── greenevi-grilled-veggie-skewers.webp
│       └── ...additional images
│
├── src/
│   ├── components/               # Contains reusable React components
│   │   ├── Navbar.jsx            # The navigation bar component
│   │   ├── Menu.jsx              # Main Menu component
│   │   ├── MenuCategory.jsx      # Menu Category component, rendering each category
│   │   ├── MenuItem.jsx          # Menu Item component, rendering each dish
│   │   ├── Welcome.jsx           # Welcome page component
│   │   └── ...other components
│   │
│   ├── styles/                   # Contains CSS modules and styles
│   │   ├── App.css               # Global and general app styling
│   │   ├── Menu.module.css       # Styles specific to the Menu component
│   │   ├── MenuCategory.module.css # Styles for MenuCategory component
│   │   ├── MenuItem.module.css   # Styles for MenuItem component
│   │   └── Navbar.module.css     # Styles for Navbar component
│   │
│   ├── App.jsx                   # Main App component where routes and layout are defined
│   ├── main.jsx                  # Entry point for ReactDOM rendering
│   └── index.css                 # General styles applied to the root app
│
└── README.md                     # Documentation for the app setup and usage

🛠️ Technologies Used

	•	React - JavaScript library for building user interfaces
	•	Vite - Next-generation frontend tooling
	•	JavaScript (ES6+) - Modern JavaScript features
	•	CSS - Styling and layout
	•	SWC - Speedy Web Compiler for faster builds

🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Feel free to contribute by submitting a pull request or filing an issue.

	1.	Fork the Project
	2.	Create your Feature Branch (git checkout -b feature/AmazingFeature)
	3.	Commit your Changes (git commit -m 'Add some AmazingFeature')
	4.	Push to the Branch (git push origin feature/AmazingFeature)
	5.	Open a Pull Request

📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

Made with ❤️ by  Jack Ntihaniraho

---
