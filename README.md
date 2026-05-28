
# Code Structure and Design Decisions
## Overview
This project contains two beginner-level HTML projects:
1. Survey Form
2. Product Page

Both projects are created using basic HTML elements without CSS or JavaScript frameworks. The purpose of these projects is to practice webpage structure, form handling, layout creation, and UI organization using simple HTML tags.

# Project 1: Survey Form
## Purpose
The Survey Form collects feedback from users about freeCodeCamp. It allows users to enter personal details, choose options, and provide suggestions.

# Structure of the Survey Form
## `<!DOCTYPE html>`
Defines the document as an HTML5 webpage.
## `<html>`
Root element that contains all webpage content.
## `<body>`
Contains all visible elements displayed on the webpage.
## `<center>`
Used to align all form content in the center for a cleaner appearance.
# Heading Section
## `<h1>`
Displays the main title:

```html id="1qb1ul"
<h1>Survey Form</h1>
```

## `<p>`
Displays a short description under the heading.
# Form Section
## `<form>`
Used to create the survey form structure.
# Input Fields

## Text Input

```html id="1v8dpk"
<input type="text">
```

Used for entering the user's name.
## Email Input
```html id="25vt0q"
<input type="email">
```
Used for entering email addresses with basic validation.
## Number Input
```html id="i44q48"
<input type="number">
```
Allows only numeric values for age input.

# Radio Buttons

```html id="p5kvrq"
<input type="radio" name="rec">
```
### Design Decision
All radio buttons share the same `name` attribute so only one option can be selected at a time.
# Checkboxes

```html id="vfhy0w"
<input type="checkbox">
```
### Design Decision
Checkboxes were chosen because users may want multiple features improved simultaneously.

# Layout Decisions
* `<br>` tags were used for spacing and readability.
* Placeholder text guides users on what to enter.
* A simple centered layout was selected for beginner-friendly design.
# Conclusion of Survey Form
The Survey Form demonstrates the use of:
* Text fields
* Email fields
* Number inputs
* Dropdown menus
* Radio buttons
* Checkboxes

This project focuses on learning basic HTML form creation and user input handling.

---

# Project 2: Product Page

## Purpose
The Product Page is designed to display product details for a luxury watch brand. It simulates a simple e-commerce product page layout using tables and HTML elements.

# Structure of the Product Page
## `<head>`
Contains the webpage title:

```html id="3e8u8o"
<title>Product Page</title>
```
# Background Color
```html id="rxq3je"
<body bgcolor="#eeeeee">
```

### Purpose
Adds a light gray background color to create contrast with the white product container.

# Navigation Bar
## Table Layout

```html id="0gdfpg"
<table width="100%" bgcolor="#1a2a3a">
```

### Purpose
Used as a navigation bar at the top of the page.

# Main Product Container:
## Centered Table

```html id="gkh2jc"
<table width="900" bgcolor="white">
```

### Design Decisions
* White background highlights product details.
* Fixed width keeps the layout balanced.
* Padding improves spacing and readability.

# Product Image Section:
## `<img>`
Used to display:
* Main watch image
* Thumbnail images
### Design Decisions
* Large image highlights the product.
* Small thumbnails simulate a gallery preview system.

# Product Information Section:
## Product Title

```html id="e2yd6w"
<h2>Elegant Luxury Watch</h2>
```
Displays the product name prominently.
# Brand Name

```html id="s8w3zr"
<font color="gray">
```
# Pricing Section

```html id="jlwmx9"
<b>$499.99</b> <s>$799.99</s>
```

### Purpose:
Displays:
* Current price
* Original price
* Discount percentage
# Product Description
## `<p>`
Provides details about the watch features and design.
### Purpose
Helps users understand the product before purchasing.

# Quantity Controls

```html id="qfvv6v"
<button>-</button>
<input type="text">
<button>+</button>
```

# Add to Bag Button
## Table-Based Button Area

```html id="rrjkmc"
<input type="button" value="Add to Bag">
```

### Design Decision
Dark background matches the navigation bar theme for design consistency.
# Promotional Offer Section
## Offer Box
Displays:
* Special discount message
* Sign-up button

# Conclusion of Product Page
This project demonstrates:

* Navigation bar creation
* Product showcase layout
* Image placement
* Pricing display
* Buttons and user interaction elements
* Promotional sections

The project focuses on understanding webpage structure and basic e-commerce UI design using HTML.
