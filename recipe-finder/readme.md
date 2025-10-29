# 🍳 Recipe Finder App

A simple and elegant web application that lets users search for recipes from around the world using **TheMealDB API**.
Built with **HTML, CSS, and JavaScript**, this app allows users to search meals, view detailed recipes, ingredients, and even watch cooking videos.

---

## 🚀 Features

* 🔍 **Search Recipes** by name or keyword
* 📄 **View Detailed Recipe Information** — includes instructions, ingredients, and category
* 🎥 **Watch YouTube Tutorials** directly from the app
* ⚠️ **Error Handling** for invalid or empty searches
* 📱 **Responsive UI** — works seamlessly across devices

---

## 🛠️ Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **API:** [TheMealDB API](https://www.themealdb.com/api.php)
* **Icons:** Font Awesome

---

## 📸 Screenshots

### 🏠 Home Page

Users can search for meals by name or ingredients.

### 🍲 Recipe Details

Displays instructions, ingredients, and a YouTube video link (if available).

---

## ⚙️ How It Works

1. User enters a search term (e.g., "chicken")
2. JavaScript fetches data from TheMealDB API endpoint

   ```
   https://www.themealdb.com/api/json/v1/1/search.php?s=chicken
   ```
3. Matching recipes are displayed as cards
4. Clicking a recipe shows full details, including ingredients and video

![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

---

## 📂 Project Structure

```
recipe-finder/
│
├── index.html        # Main HTML file
├── style.css         # Styling for the app
├── script.js         # JavaScript logic
└── README.md         # Project documentation
```

---

## 💡 Learning Highlights

* Asynchronous JavaScript (`async/await` with `fetch`)
* Dynamic DOM manipulation
* API data rendering
* Error handling and edge case management
* Responsive design using CSS Grid and Flexbox

---

## 🔗 Live Demo

> Coming soon on GitHub Pages / Netlify

---

## 🧑‍💻 Author

**Keerthana Anandhan**
Frontend Developer | Passionate about building interactive web apps

