# React CSS Modules & Architecture Guide

A reference project for mastering component-based folder structures and scoped styling in React.

## 🚀 Project Overview
* **Repository Name:** `react-modular-css-basics`
* **Description:** This project demonstrates how to organize React components into dedicated folders and implement **CSS Modules** to ensure styles remain isolated and conflict-free.

---

## 📁 Folder Structure
The project uses a "Component Folder" pattern where each UI element has its own directory:
```text
src/
 ├── components/
 │    ├── button/
 │    │    ├── Button.jsx
 │    │    └── Button.module.css
 │    └── header/
 │         ├── Header.jsx
 │         └── Header.style.css
 ├── App.jsx
 └── main.jsx

🔗 Importing Components
When importing components into App.jsx, you must provide the relative path from the src level down into the specific component folder.

Standard Import:
{import Button from './components/button/Button};

🎨 CSS Modules
CSS Modules allow you to write CSS that is scoped locally to the component, preventing styles from "leaking" and affecting other parts of the application.

1. File Naming
To trigger modular behavior, the stylesheet must use the .module.css extension.

Example: Button.module.css

2. Importing into JSX
Inside your component, import the CSS file as an object (commonly named styles). Since the CSS file is in the same folder as the JSX file, use the ./ prefix.

import styles from './Button.module.css';

3. Applying Classes
Instead of passing a string to className, you use the imported styles object.

const Button = () => {
  return (
    <button className={styles.btn}>
      Contact Us
    </button>
  );
};

Relative Pathing: ./ looks in the current directory. To import a style into its own component file, use ./FileName.module.css.

Style Isolation: CSS Modules transform class names into unique hashes (e.g., _btn_1as42_1) so that a .btn class in one component never conflicts with a .btn class in another.

Maintainability: Keeping logic (.jsx) and styles (.module.css) in the same folder makes components easier to find, move, and reuse.