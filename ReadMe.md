# 🔐 Login Page

A clean, minimal login page built with HTML and CSS, featuring custom SVG icons and the Montserrat font from Google Fonts.

## 📁 Project Structure

```
project/
├── index.html
├── style.css
└── Images/
    ├── Group.svg       # Background/decorative image
    ├── user.svg        # Username field icon
    └── lock.svg        # Password field icon
```

## ✨ Features

- Simple and clean login form UI
- Username and password input fields with SVG icons
- Custom styling via external `style.css`
- Google Fonts integration (Montserrat)
- Responsive viewport meta tag

## 🚀 Getting Started

### Prerequisites

No build tools or dependencies required. Just a modern web browser.

### Running the Project

1. **Clone or download** the repository.
2. Make sure the folder structure is maintained, especially the `Images/` directory with all three SVG files.
3. Open `index.html` in any modern web browser:

```bash
# Option 1: Open directly
open index.html

# Option 2: Use a local dev server (e.g., VS Code Live Server)
# Right-click index.html → Open with Live Server
```

## 🧩 HTML Structure

| Element | Description |
|---|---|
| `<section class="login-form-section">` | Outer wrapper for the login section |
| `<div class="form-inner-section">` | Inner container holding the form elements |
| `<img class="img-ground">` | Decorative background SVG image |
| `<img class="image-user">` | Icon displayed alongside the username field |
| `<input type="text">` | Username input field |
| `<img class="image-password">` | Icon displayed alongside the password field |
| `<input type="password">` | Password input field (masked) |
| `<button>LOGIN</button>` | Submit/login button |

## 🎨 Fonts

This project uses the **Montserrat** font family loaded from [Google Fonts](https://fonts.google.com/specimen/Montserrat), supporting weights from 100 to 900 in both normal and italic styles.

## 📌 Notes

- The form currently has **no backend integration** — the login button does not submit data anywhere.
- To make it functional, consider adding:
  - A `<form action="..." method="POST">` wrapper
  - Input `name` attributes (e.g., `name="username"`, `name="password"`)
  - Server-side authentication logic or a JavaScript handler
- Passwords should always be transmitted over **HTTPS** in production.

## 🛠️ Customization

| What to change | Where |
|---|---|
| Colors, layout, spacing | `style.css` |
| Icons | Replace SVGs in `Images/` folder |
| Font | Update the Google Fonts `<link>` in `<head>` |
| Button behavior | Add JavaScript or wrap in a `<form>` tag |

## 📄 License

This project is open source and free to use for personal or educational purposes.

---

## 👨‍💻 Author
> devByAnas