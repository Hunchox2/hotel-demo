## Module 9: Building with Bootstrap

**Goal:** Use advanced Bootstrap components.

### Tooltip

```html
<button
  class="btn btn-secondary"
  data-bs-toggle="tooltip"
  title="Click to save"
>
  Save
</button>
<script>
  document
    .querySelectorAll('[data-bs-toggle="tooltip"]')
    .forEach((el) => new bootstrap.Tooltip(el));
</script>
```

### Dropdown

```html
<div class="dropdown">
  <button class="btn btn-primary dropdown-toggle" data-bs-toggle="dropdown">
    Menu
  </button>
  <ul class="dropdown-menu">
    <li><a class="dropdown-item" href="#">Profile</a></li>
    <li><a class="dropdown-item" href="#">Logout</a></li>
  </ul>
</div>
```

### Collapse

```html
<button
  class="btn btn-info"
  data-bs-toggle="collapse"
  data-bs-target="#details"
>
  Toggle details
</button>
<div id="details" class="collapse">
  <p class="mt-2">Hidden details revealed here.</p>
</div>
```

### Modal

```html
<button
  class="btn btn-danger"
  data-bs-toggle="modal"
  data-bs-target="#confirmModal"
>
  Delete
</button>
<div class="modal fade" id="confirmModal">
  <div class="modal-dialog">
    <div class="modal-content">
      <div class="modal-header"><h5 class="modal-title">Confirm</h5></div>
      <div class="modal-body">Are you sure?</div>
      <div class="modal-footer">
        <button class="btn btn-secondary" data-bs-dismiss="modal">
          Cancel
        </button>
        <button class="btn btn-danger">Delete</button>
      </div>
    </div>
  </div>
</div>
```

### Slideshow (Carousel)

```html
<div id="carouselExample" class="carousel slide" data-bs-ride="carousel">
  <div class="carousel-inner">
    <div class="carousel-item active">
      <img src="images/room1.jpg" class="d-block w-100" />
    </div>
    <div class="carousel-item">
      <img src="images/room2.jpg" class="d-block w-100" />
    </div>
  </div>
  <button
    class="carousel-control-prev"
    data-bs-target="#carouselExample"
    data-bs-slide="prev"
  >
    ‹
  </button>
  <button
    class="carousel-control-next"
    data-bs-target="#carouselExample"
    data-bs-slide="next"
  >
    ›
  </button>
</div>
```

### Scrollspy

```html
<body
  data-bs-spy="scroll"
  data-bs-target="#navMenu"
  data-bs-offset="70"
  tabindex="0"
>
  <nav id="navMenu">
    <a class="nav-link" href="#section1">Section 1</a>
    <a class="nav-link" href="#section2">Section 2</a>
  </nav>
  <div id="section1">...</div>
  <div id="section2">...</div>
</body>
```

### Google Fonts

Google Fonts

Google Fonts is a free online library of fonts provided by Google. It allows web developers to use different fonts on websites without installing them on the user's computer.

To use a Google Font, you can either add a `<link>` inside the HTML `<head>` or use `@import` in CSS.

**Example**

```html
<head>
  <link
    href="https://fonts.googleapis.com/css2?family=Poppins&display=swap"
    rel="stylesheet"
  />
</head>
```

Then apply it with CSS:

```css
body {
  font-family: "Poppins", sans-serif;
}
```

If the font is **downloaded to your computer**, you can use it on a website with CSS `@font-face`.

**Example**

Suppose you downloaded a font called _Poppins-Regular.ttf_ and placed it in:

```
fonts/
    └── Poppins-Regular.ttf
```

```css
@font-face {
  font-family: "Poppins";
  src: url("fonts/Poppins-Regular.ttf");
}

body {
  font-family: "Poppins", sans-serif;
}
```

**Why use @font-face?**

`@font-face` tells the browser:

"This font is stored in my project. Load it and make it available for use."

You can also include different font weights:

```css
@font-face {
  font-family: "Poppins";
  src: url("fonts/Poppins-Regular.ttf");
  font-weight: 400;
}

@font-face {
  font-family: "Poppins";
  src: url("fonts/Poppins-Bold.ttf");
  font-weight: 700;
}

h1 {
  font-family: "Poppins", sans-serif;
  font-weight: 700;
}
```

### Font Awesome Icons

**Font Awesome** is a popular icon library that provides thousands of icons for websites and applications. It includes icons for social media, navigation, buttons, users, settings, shopping carts, and more.

Font Awesome can be added to a webpage using a CDN or installed as a package.

**Example using CDN:**

```html
<link
  rel="stylesheet"
  href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.7.2/css/all.min.css"
/>
```

You can then add an icon using an `<i>` element:

```html
<i class="fa-solid fa-house"></i>
<i class="fa-solid fa-user"></i>
<i class="fa-solid fa-cart-shopping"></i>
```

Icons can also be styled with CSS:

```css
i {
  font-size: 30px;
  margin: 10px;
}
```

**Advantages:**

- Provides thousands of ready-made icons
- Easy to use with HTML and CSS
- Icons can be resized and styled
- Useful for buttons, menus, navigation, and UI designs
- Available in free and paid collections

### Assignment

Add a hero carousel/slideshow to your website, a modal that opens a "Sign Up" form,

A dropdown menu in the navbar with "login" and "sign up".

The "login" and "sign up" link opens up a form

Build a FAQ accordion-style page using Bootstrap's Collapse component (3 questions, each toggled independently).

Add a facebook, tiktok, instagram links in the footer

Import google fonts `Archivo Black`, use it as hero texts

Import google fonts `Ubuntu`use as the body texts
