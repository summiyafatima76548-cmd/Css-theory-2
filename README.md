# Assignment 2: Explain CSS Selectors with Examples

## Introduction

CSS Selectors are used to target HTML elements and apply styles to them. They help developers control the appearance of web pages by selecting specific elements based on their tag name, class, ID, relationship, or other criteria.

Selectors are one of the most important concepts in CSS because they determine **which HTML elements will receive the styles**.

---

# 1. Element Selector

## Definition

An **Element Selector** targets HTML elements by their tag name.

It applies the same style to all elements of that type.

### Example

#### HTML

```html
<h1>Welcome to My Website</h1>
<p>This is a paragraph.</p>
<p>This is another paragraph.</p>
```

#### CSS

```css
p {
    color: blue;
    font-size: 18px;
}
```

### Output

All `<p>` elements will appear blue with a font size of 18px.

---

# 2. Class Selector

## Definition

A **Class Selector** targets elements using the `class` attribute.

Classes are reusable and can be applied to multiple elements.

### Syntax

```css
.className {
    property: value;
}
```

### Example

#### HTML

```html
<h2 class="highlight">Heading</h2>
<p class="highlight">Paragraph</p>
```

#### CSS

```css
.highlight {
    background-color: yellow;
    color: black;
}
```

### Output

Both the heading and paragraph will have a yellow background.

### Important Point

✅ A class can be used on multiple elements.

```html
<p class="highlight">Paragraph 1</p>
<p class="highlight">Paragraph 2</p>
<p class="highlight">Paragraph 3</p>
```

---

# 3. ID Selector

## Definition

An **ID Selector** targets a specific element using the `id` attribute.

IDs should be unique within a page.

### Syntax

```css
#idName {
    property: value;
}
```

### Example

#### HTML

```html
<h1 id="main-title">My Website</h1>
```

#### CSS

```css
#main-title {
    color: red;
    text-align: center;
}
```

### Output

The heading will appear red and centered.

### Important Point

❌ The same ID should NOT be used on multiple elements.

#### Wrong Example

```html
<p id="info">Paragraph 1</p>
<p id="info">Paragraph 2</p>
```

#### Correct Example

```html
<p id="info1">Paragraph 1</p>
<p id="info2">Paragraph 2</p>
```

---

# 4. Group Selector

## Definition

A **Group Selector** allows multiple elements to share the same CSS rules.

This reduces code duplication.

### Example

#### HTML

```html
<h1>Heading</h1>
<h2>Sub Heading</h2>
<p>Paragraph</p>
```

#### CSS

```css
h1,
h2,
p {
    font-family: Arial, sans-serif;
    color: navy;
}
```

### Output

The same styles will be applied to all selected elements.

---

# 5. Descendant Selector

## Definition

A **Descendant Selector** targets elements that are inside another element, regardless of how deeply nested they are.

### Syntax

```css
parent child {
    property: value;
}
```

### Example

#### HTML

```html
<div>
    <p>This paragraph is inside div.</p>
</div>

<p>This paragraph is outside div.</p>
```

#### CSS

```css
div p {
    color: green;
}
```

### Output

Only the paragraph inside the `<div>` will become green.

---

# 6. Child Selector

## Definition

A **Child Selector** targets only the direct child of a parent element.

### Syntax

```css
parent > child {
    property: value;
}
```

### Example

#### HTML

```html
<div>
    <p>Direct Child Paragraph</p>

    <section>
        <p>Nested Paragraph</p>
    </section>
</div>
```

#### CSS

```css
div > p {
    color: purple;
}
```

### Output

Only the direct child paragraph will become purple.

The nested paragraph inside `<section>` will not be affected.

---

# 7. Universal Selector

## Definition

The **Universal Selector** selects all elements on a webpage.

### Syntax

```css
* {
    property: value;
}
```

### Example

#### CSS

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

### Output

All HTML elements will have zero margin and padding.

This is commonly used for CSS resets.

---

# Class vs ID

| Feature                          | Class                     | ID                       |
| -------------------------------- | ------------------------- | ------------------------ |
| Syntax                           | `.className`              | `#idName`                |
| Reusable                         | Yes                       | No                       |
| Can be used on multiple elements | Yes                       | No                       |
| Specificity                      | Lower                     | Higher                   |
| Purpose                          | Styling multiple elements | Styling a unique element |

### Example

```html
<h1 id="header">Website Title</h1>

<p class="text">Paragraph 1</p>
<p class="text">Paragraph 2</p>
<p class="text">Paragraph 3</p>
```

---

# Which Selector Has Higher Specificity?

The **ID Selector** has higher specificity than the **Class Selector**.

### Example

#### HTML

```html
<p id="demo" class="text">
    Hello World
</p>
```

#### CSS

```css
.text {
    color: blue;
}

#demo {
    color: red;
}
```

### Result

The text color will be **red** because the ID selector has higher specificity.

---

# Direct Child vs Descendant

## Descendant Selector

Targets all matching elements inside a parent.

```css
div p {
    color: green;
}
```

### Matches

```html
<div>
    <p>Matched</p>

    <section>
        <p>Also Matched</p>
    </section>
</div>
```

---

## Child Selector

Targets only direct children.

```css
div > p {
    color: blue;
}
```

### Matches

```html
<div>
    <p>Matched</p>

    <section>
        <p>Not Matched</p>
    </section>
</div>
```

---

# Can the Same Class Be Used on Multiple Elements?

## Yes ✅

A class is designed to be reused.

### HTML

```html
<button class="btn">Login</button>
<button class="btn">Register</button>
<button class="btn">Contact</button>
```

### CSS

```css
.btn {
    background-color: blue;
    color: white;
    padding: 10px;
}
```

### Result

All buttons receive the same styling.

---

# Can the Same ID Be Used on Multiple Elements?

## No ❌

An ID should be unique on a page.

### Wrong Example

```html
<p id="item">Item 1</p>
<p id="item">Item 2</p>
```

### Correct Example

```html
<p id="item1">Item 1</p>
<p id="item2">Item 2</p>
```

---

# Code Task: CSS Rules Using All Seven Selector Types

## HTML

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Selectors Example</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <h1 id="main-title">CSS Selectors Demo</h1>

    <p>This paragraph uses the element selector.</p>

    <p class="highlight">
        This paragraph uses the class selector.
    </p>

    <div class="container">
        <p>Direct child paragraph.</p>

        <section>
            <p>Nested paragraph.</p>
        </section>
    </div>

    <h2>Heading Two</h2>

</body>
</html>
```

## CSS

```css
/* 1. Universal Selector */
* {
    margin: 0;
    padding: 0;
}

/* 2. Element Selector */
p {
    font-size: 18px;
}

/* 3. Class Selector */
.highlight {
    background-color: yellow;
}

/* 4. ID Selector */
#main-title {
    color: red;
}

/* 5. Group Selector */
h1,
h2 {
    font-family: Arial, sans-serif;
}

/* 6. Descendant Selector */
.container p {
    color: green;
}

/* 7. Child Selector */
.container > p {
    font-weight: bold;
}
```

---

# Conclusion

CSS Selectors are used to target HTML elements and apply styles efficiently. The seven commonly used selectors are:

1. Element Selector
2. Class Selector
3. ID Selector
4. Group Selector
5. Descendant Selector
6. Child Selector
7. Universal Selector

Understanding these selectors is essential because they form the foundation of CSS styling. Classes are reusable and suitable for multiple elements, while IDs are unique and have higher specificity. Child and descendant selectors help target elements based on their relationship within the HTML structure.

---

