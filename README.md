# Laundry Mart Login Page

A simple login page built with HTML and CSS, focusing on learning CSS Flexbox fundamentals.

## What I Learned About Flexbox

### Core Concepts
- **display: flex** - Turns an element into a flex container
- **flex: 1** - Makes elements share available space equally
- **justify-content: center** - Centers items horizontally
- **align-items: center** - Centers items vertically
- **flex-direction: column** - Stacks items vertically

### How I Used Flexbox
1. **Main Container**: Used `display: flex` to create side-by-side layout
2. **Centering**: Combined `justify-content: center` and `align-items: center` to perfectly center content
3. **Form Layout**: Used `flex-direction: column` to stack form elements
4. **Responsive Design**: Changed flex direction on mobile screens

## Challenges I Faced

### 1. Understanding Flex Properties
- Initially confused between `justify-content` and `align-items`
- Had to learn that `justify-content` works on the main axis (horizontal by default)
- `align-items` works on the cross axis (vertical by default)

### 2. Centering Issues
- Struggled with vertical centering at first
- Learned that container needs explicit height for vertical centering to work
- Had to use `min-height: 100vh` on body to make centering effective

### 4. Input Field Alignment
- Form elements weren't aligning properly initially
- Had to use `gap` property instead of margins for consistent spacing
- Learned that flex containers affect direct children differently

## Honest Assessment

### What Was Hard
- Remembering which property affects which axis
- Debugging when flex items weren't behaving as expected
- Understanding when to use `flex: 1` vs specific flex values

### Mistakes Made
- Forgot to set container heights initially
- Used wrong flex properties for the desired layout
- Had to rewrite CSS multiple times to get the spacing right

## How to Run

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- No special software needed

### Steps
1. Download or clone this project
2. Open the `index.html` file in your web browser
   - Double-click the file
   - Or right-click → "Open with" → your browser
3. The login page should load immediately

## Project Structure
```
CSS_Login_page/
├── index.html          # Main HTML structure
├── style.css           # CSS styling with flexbox
└── README.md           # This file
```
