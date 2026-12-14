
# FULL STACK WEB DEVELOPMENT (WEEK 1)

## 1. What is Web Development?

Web development means creating websites and web applications.

There are three main parts:

- **Frontend:** The part users see and interact with.
- **Backend:** Handles business logic, requests, authentication and data processing.
- **Database:** Stores and manages application data.

## 2. Frontend

### 2.1 HTML Fundamentals

HTML stands for HyperText Markup Language.

It defines the structure and content of a webpage.

#### 2.1.1 HTML Tags and Attributes

An HTML element generally has an opening tag, content and closing tag.

Example:

```html
<p>This is a paragraph.</p>
```

An attribute provides additional information about an element.

Example:

```html
<a href="https://www.google.com">Visit Google</a>
```

#### 2.1.2 Common HTML Tags

| Tags | Use |
|------|-----|
| `<h1>` to `<h6>` | Headings |
| `<p>` | Paragraph |
| `<br>` | Line break |
| `<hr>` | Horizontal line |
| `<b>` | Bold |
| `<i>` | Italic |
| `<u>` | Underline |
| `<strong>` | Important text |
| `<em>` | Emphasized text |

#### 2.1.3 Links and Images

**A. Links**

```html
<a href="https://www.github.com">
    My GitHub
</a>
```

**B. Images**

```html
<img src="profile.jpg" alt="My Profile" width="200">
```

- `src` specifies the image location.
- `alt` provides alternative text.
- `width` specifies image width.

#### 2.1.4 Ordered and Unordered Lists

**Ordered List:**

```html
<h2>My Skills</h2>

<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

**Unordered List:**

```html
<ul>
    <li>Reading</li>
    <li>Coding</li>
    <li>Learning</li>
</ul>
```

#### 2.1.5 HTML Tables

Tables display information in rows and columns.

```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Course</th>
    </tr>

    <tr>
        <td>Anshika</td>
        <td>B.Tech</td>
    </tr>

    <tr>
        <td>Student 2</td>
        <td>BCA</td>
    </tr>
</table>
```

**Important Tags:**

- `<table>` creates a table.
- `<tr>` creates a row.
- `<th>` creates a heading cell.
- `<td>` creates a data cell.

#### 2.1.6 HTML Forms

Forms collect information from users.

```html
<form>
    <label>Name:</label>
    <input type="text" placeholder="Enter your name">

    <br><br>

    <label>Email:</label>
    <input type="email" placeholder="Enter email">

    <br><br>

    <label>Password:</label>
    <input type="password">

    <br><br>

    <button type="submit">Register</button>
</form>
```

**Important Input Types:**

- text
- email
- password
- number
- date
- radio
- checkbox
- submit

#### 2.1.7 Semantic HTML

Semantic tags describe the purpose of different sections of a webpage.

| Tag | Purpose |
|-----|---------|
| `<header>` | Top section |
| `<nav>` | Navigation links |
| `<main>` | Main content |
| `<section>` | Content section |
| `<article>` | Independent content |
| `<footer>` | Bottom section |
