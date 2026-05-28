# HTML Interview / Study Questions

## Q1. What is HTML and what is the difference between HTML and HTML5?

**HTML (HyperText Markup Language)** is the standard language used to create and structure web pages. It defines elements like headings, paragraphs, images, links, tables, and forms.

### Difference Between HTML and HTML5

| HTML                                 | HTML5                                              |
| ------------------------------------ | -------------------------------------------------- |
| Older version of HTML                | Latest version of HTML                             |
| Limited multimedia support           | Built-in support for audio and video               |
| Required external plugins like Flash | No need for plugins                                |
| Less semantic structure              | Introduced semantic tags                           |
| Limited APIs                         | Added APIs like Geolocation, Canvas, Local Storage |

### Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>HTML5 Example</title>
</head>
<body>
    <video controls>
        <source src="video.mp4" type="video/mp4">
    </video>
</body>
</html>
```

---

## Q2. What are semantic HTML tags? Why are they important in web development?

Semantic HTML tags clearly describe the meaning of the content inside them.

### Examples of Semantic Tags

* `<header>`
* `<nav>`
* `<section>`
* `<article>`
* `<aside>`
* `<footer>`

### Importance

* Improves readability of code
* Helps search engines understand content (SEO)
* Improves accessibility for screen readers
* Makes maintenance easier

### Example

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">About</a>
</nav>

<section>
    <article>
        <h2>Blog Post</h2>
        <p>This is a blog article.</p>
    </article>
</section>

<footer>
    <p>Copyright 2026</p>
</footer>
```

---

## Q3. What is the difference between `<div>` and `<span>` tags?

| `<div>`                          | `<span>`                     |
| -------------------------------- | ---------------------------- |
| Block-level element              | Inline element               |
| Takes full width                 | Takes only required width    |
| Used for larger sections/layouts | Used for small text styling  |
| Starts on a new line             | Does not start on a new line |

### Example

```html
<div style="background: lightblue;">
    This is a div element
</div>

<p>
    This is a <span style="color:red;">span element</span>.
</p>
```

---

## Q4. Explain the difference between block-level elements and inline elements.

### Block-Level Elements

* Start on a new line
* Take full width available
* Can contain inline and block elements

Examples:

* `<div>`
* `<p>`
* `<h1>`
* `<section>`

### Inline Elements

* Do not start on a new line
* Take only necessary width
* Usually used inside block elements

Examples:

* `<span>`
* `<a>`
* `<strong>`
* `<img>`

### Example

```html
<p>This is a block-level element.</p>

<span>This is inline.</span>
<a href="#">This is also inline.</a>
```

---

## Q5. What is the purpose of the DOCTYPE declaration in HTML?

The `<!DOCTYPE html>` declaration tells the browser which version of HTML is being used.

### Purpose

* Ensures the browser renders the page correctly
* Enables standards mode
* Prevents compatibility issues

### Example

```html
<!DOCTYPE html>
<html>
<head>
    <title>Document</title>
</head>
<body>
    <h1>Hello World</h1>
</body>
</html>
```

---

## Q6. What is the difference between `id` and `class` attributes?

| `id`                                     | `class`                    |
| ---------------------------------------- | -------------------------- |
| Unique identifier                        | Reusable identifier        |
| Used for one element                     | Used for multiple elements |
| Accessed with `#` in CSS                 | Accessed with `.` in CSS   |
| JavaScript often targets unique elements | Used for styling groups    |

### Example

```html
<h1 id="mainHeading">Welcome</h1>

<p class="text">Paragraph 1</p>
<p class="text">Paragraph 2</p>
```

```css
#mainHeading {
    color: blue;
}

.text {
    font-size: 18px;
}
```

---

## Q7. How do you create a form in HTML? Which input types are commonly used?

Forms are created using the `<form>` tag to collect user input.

### Common Input Types

* `text`
* `email`
* `password`
* `number`
* `radio`
* `checkbox`
* `file`
* `submit`

### Example

```html
<form action="/submit" method="post">

    <label>Name:</label>
    <input type="text" name="name">

    <label>Email:</label>
    <input type="email" name="email">

    <label>Password:</label>
    <input type="password" name="password">

    <input type="submit" value="Register">

</form>
```

---

## Q8. What are meta tags in HTML and why are they used?

Meta tags provide information about the webpage to browsers and search engines.

### Uses of Meta Tags

* Define character encoding
* Improve SEO
* Control viewport for responsive design
* Provide page description

### Example

```html
<head>
    <meta charset="UTF-8">
    <meta name="description" content="HTML Tutorial">
    <meta name="keywords" content="HTML, CSS, JavaScript">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>
```

---

## Q9. Explain the purpose of the `alt` attribute in the `<img>` tag.

The `alt` attribute provides alternative text for an image.

### Purpose

* Improves accessibility
* Helps screen readers
* Displays text if image fails to load
* Improves SEO

### Example

```html
<img src="cat.jpg" alt="A cute white cat sitting on a sofa">
```

---

## Q10. How do you make an image clickable in HTML?

You can make an image clickable by placing the `<img>` tag inside an `<a>` tag.

### Example

```html
<a href="https://example.com">
    <img src="logo.png" alt="Website Logo">
</a>
```

When the user clicks the image, the link opens.

---

## Q11. What is the difference between JPG, PNG, SVG, and WebP image formats in web development?

| Format   | Features                                      | Best Use                     |
| -------- | --------------------------------------------- | ---------------------------- |
| JPG/JPEG | Compressed, smaller size, lossy quality       | Photos                       |
| PNG      | Lossless quality, supports transparency       | Logos and transparent images |
| SVG      | Vector format, scalable without quality loss  | Icons and illustrations      |
| WebP     | Modern format, smaller size with good quality | Web optimization             |

### Examples

```html
<img src="photo.jpg" alt="JPG Example">

<img src="logo.png" alt="PNG Example">

<img src="icon.svg" alt="SVG Example">

<img src="banner.webp" alt="WebP Example">
```

### Summary
