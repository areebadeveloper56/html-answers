# HTML Theory Questions

## Q0. What is HTML and what is the difference between HTML and HTML5?

HTML (HyperText Markup Language) is the standard language used to create web pages. It structures content such as headings, paragraphs, images, and links.

HTML5 is the latest version of HTML. It introduced new semantic tags, multimedia support, better forms, and APIs without needing extra plugins.

### Differences:

* HTML5 supports audio and video directly.
* HTML5 introduced semantic tags like `<header>` and `<article>`.
* HTML5 supports local storage and modern APIs.
* Older HTML versions relied more on plugins like Flash.

Example:

```html
<video controls>
  <source src="movie.mp4" type="video/mp4">
</video>
```

---

## Q1. What are semantic HTML tags? Why are they important in web development?

Semantic tags clearly describe the meaning of content to browsers and developers.

Examples:

* `<header>`
* `<footer>`
* `<article>`
* `<section>`

They are important because:

* Improve SEO
* Make code easier to read
* Help screen readers for accessibility

Example:

```html
<header>
  <h1>My Website</h1>
</header>
```

---

## Q2. What is the difference between `<div>` and `<span>` tags?

`<div>` is a block-level element used for larger sections of content.

`<span>` is an inline element used for styling small parts of text.

Example:

```html
<div>
  <p>This is inside a div.</p>
</div>

<p>This is <span style="color:red;">red</span> text.</p>
```

---

## Q3. Explain the difference between block-level elements and inline elements.

### Block-level elements:

* Start on a new line
* Take full width

Examples:

```html
<div>, <p>, <h1>
```

### Inline elements:

* Stay in the same line
* Take only needed width

Examples:

```html
<span>, <a>, <strong>
```

---

## Q4. What is the purpose of the DOCTYPE declaration in HTML?

The `<!DOCTYPE html>` declaration tells the browser that the document uses HTML5.

It helps browsers render pages correctly.

Example:

```html
<!DOCTYPE html>
<html>
<head>
  <title>Page</title>
</head>
<body>
</body>
</html>
```

---

## Q5. What is the difference between `id` and `class` attributes?

### id

* Unique for one element
* Used for specific styling or JavaScript

### class

* Can be used on multiple elements
* Used for reusable styles

Example:

```html
<h1 id="title">Welcome</h1>

<p class="text">Paragraph 1</p>
<p class="text">Paragraph 2</p>
```

---

## Q6. How do you create a form in HTML? Which input types are commonly used?

Forms are created using the `<form>` tag.

Common input types:

* text
* email
* password
* number
* checkbox
* radio
* submit

Example:

```html
<form>
  <input type="text" placeholder="Name">
  <input type="email" placeholder="Email">
  <input type="password" placeholder="Password">
  <input type="submit">
</form>
```

---

## Q7. What are meta tags in HTML and why are they used?

Meta tags provide information about the webpage.

They are used for:

* SEO
* Character encoding
* Responsive design
* Browser instructions

Example:

```html
<meta charset="UTF-8">
<meta name="description" content="HTML tutorial">
```

---

## Q8. Explain the purpose of the alt attribute in the `<img>` tag.

The `alt` attribute provides alternative text if an image cannot load.

It also improves accessibility for screen readers.

Example:

```html
<img src="cat.jpg" alt="White cat sitting on a chair">
```

---

## Q9. How do you make an image clickable in HTML?

You can place an image inside an anchor `<a>` tag.

Example:

```html
<a href="https://example.com">
  <img src="logo.png" alt="Logo">
</a>
```

---

## Q10. What is the difference between JPG, PNG, SVG, and WebP image formats in web development?

### JPG

* Small file size
* Best for photos

### PNG

* Supports transparency
* Better quality images

### SVG

* Vector format
* Scales without losing quality

### WebP

* Modern format
* Smaller size with good quality

---

## Q11. What are semantic tags introduced in HTML5 such as `<header>`, `<footer>`, `<section>`, and `<article>`?

These tags describe webpage structure clearly.

### `<header>`

Top section of a page

### `<footer>`

Bottom section of a page

### `<section>`

Groups related content

### `<article>`

Independent content like blog posts

Example:

```html
<article>
  <h2>News Article</h2>
  <p>Content goes here.</p>
</article>
```

---

## Q12. What is the difference between `<script>`, async, and defer in HTML?

### Normal script

Stops HTML parsing until script loads.

### async

Loads script in parallel and executes immediately after download.

### defer

Loads script in parallel but executes after HTML parsing is complete.

Example:

```html
<script src="app.js"></script>

<script async src="app.js"></script>

<script defer src="app.js"></script>
```

---

## Q13. How do you embed audio and video in HTML5?

HTML5 provides `<audio>` and `<video>` tags.

Example:

```html
<audio controls>
  <source src="song.mp3" type="audio/mpeg">
</audio>

<video controls width="400">
  <source src="movie.mp4" type="video/mp4">
</video>
```

---

## Q14. What is the difference between relative paths and absolute paths in HTML?

### Relative path

Points to files inside the project folder.

Example:

```html
<img src="images/photo.jpg">
```

### Absolute path

Uses the complete URL.

Example:

```html
<img src="https://example.com/photo.jpg">
```

---

## Q15. What are data attributes in HTML (`data-*`)? Where are they used?

Data attributes store custom information inside HTML elements.

They are commonly used with JavaScript.

Example:

```html
<button data-id="101">Buy</button>
```

JavaScript can access this value later.

---

## Q16. What is the purpose of the viewport meta tag in responsive web design?

The viewport tag helps websites display properly on mobile devices.

Example:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

It makes layouts responsive and mobile-friendly.

---

## Q17. How can you improve SEO using HTML?

SEO can be improved by:

* Using semantic tags
* Adding meta descriptions
* Using proper heading structure
* Writing meaningful alt text
* Using descriptive titles

Example:

```html
<title>Learn HTML Basics</title>
<meta name="description" content="Beginner HTML tutorial">
```

---

## Q18. What are accessibility best practices in HTML?

Accessibility makes websites usable for everyone.

Best practices:

* Use semantic HTML
* Add alt text to images
* Use labels for forms
* Ensure keyboard navigation
* Maintain proper heading order

Example:

```html
<label for="email">Email</label>
<input type="email" id="email">
```

---

## Q19. What is the difference between `<strong>` vs `<b>` and `<em>` vs `<i>` tags?

### `<strong>`

Shows strong importance.

### `<b>`

Makes text bold only.

### `<em>`

Adds emphasis.

### `<i>`

Makes text italic only.

Example:

```html
<strong>Important text</strong>
<b>Bold text</b>

<em>Emphasized text</em>
<i>Italic text</i>
```
