````md
# Luma Living Website

## Project Overview
Luma Living is a simple interior décor and home styling website created using HTML and CSS.  
The website showcases luxury-inspired home décor products such as beddings, frames, lamps, mirrors, sofas, and vases.

The project contains:
- A homepage with featured products
- An about page
- A contact page with a contact form
- Navigation bar and footer sections

---

# Features

- Responsive navigation bar
- Product display cards
- Product pricing section
- Star rating display
- Contact form
- Simple and clean UI design
- Consistent styling across pages

---

# Technologies Used

- HTML5
- CSS3

---

# CSS Architecture Documentation

The CSS for this project is organized in a simple and beginner-friendly structure to improve readability and maintenance.

## 1. Global Styles
Global styles are used to define the basic appearance of the website.

Examples include:
- Background colors
- Font styles
- Margins and padding resets
- Text alignment

```css
body {
    background-color: #e8e3dc;
    font-family: Arial, sans-serif;
}
```

---

## 2. Navigation Bar Styling
The navigation bar styles control:
- Logo positioning
- Menu alignment
- Spacing between links
- Hover effects

Example:
```css
nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

---

## 3. Product Card Styling
Each product section is designed using reusable card styles.

The product card styling includes:
- Card background
- Border radius
- Shadows
- Button styling
- Image sizing

Example:
```css
.card {
    background-color: white;
    border-radius: 20px;
    padding: 20px;
}
```

---

## 4. Button Styling
Buttons use consistent colors and rounded borders for a modern appearance.

Example:
```css
button {
    background-color: #8a7ce6;
    border-radius: 20px;
}
```

---

## 5. Form Styling
The contact form uses styled input fields and spacing for better user experience.

Features include:
- Rounded input fields
- Padding inside fields
- Styled submit button

Example:
```css
input, textarea {
    border-radius: 10px;
    padding: 10px;
}
```

---

## 6. Footer Styling
The footer is styled separately to maintain consistency across all pages.

Features:
- Centered text
- Background color
- Padding spacing

---

# File Structure

```plaintext
Luma-Living/
│
├── index.html
├── about.html
├── contact.html
├── style.css
├── images/
│   ├── bedding.jpg
│   ├── frames.jpg
│   ├── lamp.jpg
│   └── other-images
│
└── README.md
```

---

# Browser Compatibility Report

The website was tested on the following browsers:

| Browser | Status |
|---------|---------|
| Google Chrome | Compatible |
| Microsoft Edge | Compatible |

## Testing Notes
- Navigation links function correctly
- Product cards display properly
- Images load correctly
- Contact form layout works as expected
- Styling remains consistent across tested browsers

---

# Challenges Faced

- Aligning product cards evenly
- Creating consistent spacing
- Styling forms and buttons uniformly
- Managing layout positioning using CSS

---

# Future Improvements

Possible future improvements include:
- Adding JavaScript functionality
- Making the website fully responsive on mobile devices
- Adding animations and hover effects
- Connecting the contact form to a backend
- Adding a shopping cart system

---

# Conclusion

This project demonstrates the use of HTML and CSS to create a clean and visually appealing home décor website.  
It also shows understanding of:
- Web page structuring
- CSS styling
- Navigation design
- Basic UI/UX principles

---
© 2026 Luma Living
````
