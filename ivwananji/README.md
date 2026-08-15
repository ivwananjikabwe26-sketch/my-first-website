Student Name: [IVWANANJI KABWE]
Student ID: [2511383417]
GitHub Repository: [https://github.com/ivwananjikabwe26-sketch]

# Sweet Scoop Ice Cream — HTML Website Development Assignment

## Question 1: Website Creation

This project is a personal website for a fictional ice cream delivery business called **Sweet Scoop Ice Cream**. The site includes:

- A **header** with the business name and logo emoji
- A **navigation bar** with a link to jump to the order section
- A **welcome section** introducing the business, with an image and a list of available flavors
- An **article** highlighting a special promotional offer
- An **order section** containing a form where customers can enter their name, phone number, delivery address, choose a flavor from a dropdown, and select a quantity
- A **footer** with copyright and delivery info

The site uses only HTML, with a clear semantic structure and no external CSS or JavaScript.

## Question 2: HTML Elements

**1. Which 5 elements did I find most challenging to implement and why?**

- `<form>` — required understanding how `action`, `method`, and input `name` attributes work together to actually submit data
- `<select>` / `<option>` — needed to structure nested options correctly and give each one a meaningful value
- `<label>` — connecting labels to their inputs properly (via matching `for`/`id`) for accessibility took extra care
- `<nav>` — deciding what counted as "navigation" content versus a regular link
- `<article>` — understanding when content is genuinely self-contained versus when it should just be part of a `<section>`

**2. How did I use semantic elements to structure my content?**

I used `<header>` for the site title and branding, `<nav>` for the site's navigation link, `<main>` to wrap all primary page content, `<section>` to group related content into logical blocks (the welcome area and the order area), `<article>` for the standalone special-offer announcement, and `<footer>` for closing/contact information. This gives the page a clear, meaningful outline instead of relying on generic `<div>`s.

**3. Which element was most useful for organizing my layout and why?**

`<main>` was the most useful, since it clearly marks the primary content area of the page and gives every other section a consistent parent to sit inside, making the document's structure easy to follow.

## Question 3: HTML Attributes

**1. Which 3 attributes were essential for making my website functional?**

- `href` — without it, the navigation link wouldn't go anywhere
- `src`/`alt` — required for the image to load and display correctly
- `type` — determines input behavior (text field vs. phone field vs. number field) and is required for the form to work as intended

**2. How did I use `class` and `id` differently?**

I used `class="welcome"` to label a section that could later be styled or reused as a general category, while I used `id="order"` and `id="main-content"` for single, unique targets on the page — most notably so the navigation link could jump directly to `#order`.

**3. Which attribute helped improve user experience the most and why?**

`alt` on the image had the biggest UX impact, since it provides a text description for screen readers and ensures the page still makes sense if the image fails to load.

## Question 4: Development Process

**1. How did I plan my website structure before coding?**

I started by listing the sections a customer visiting an ice cream delivery site would expect: an introduction, a flavor list, a promotional offer, and an order form. I then sketched the page outline (header → nav → main → footer) before writing any HTML.

**2. What was my approach to testing and debugging my HTML?**

I built the site section by section and opened the file in a browser after each addition to confirm it rendered correctly and that the navigation anchor link scrolled to the right place.

**3. What challenges did I face and how did I overcome them?**

My form inputs initially had no `name` attributes, which meant submitted data wouldn't be properly labeled. I caught this during testing and added `name` attributes to every input, along with `for`/`id` pairing on labels for accessibility.

## Question 5: Git & GitHub Implementation

**1. What Git commands did I use during development?**

`git init`, `git add`, `git commit -m "message"`, `git remote add origin`, `git push`, and `git status` to check progress along the way.

**2. How many commits did I make and what was my commit message strategy?**

*[Fill in with your actual commit count and history — e.g., "I made X commits, using short, descriptive messages for each stage of development, such as 'Add header and navigation', 'Add order form', 'Add semantic sections'."]*

**3. Why is version control important for web development projects?**

Version control keeps a history of every change, so mistakes can be undone and progress can be tracked over time. It also makes collaboration possible — multiple people (or an instructor reviewing the work) can see exactly what changed and when, without overwriting each other's work.

## Question 6: Code Quality & Best Practices

**1. How did I ensure my HTML was valid and error-free?**

I checked that every tag was properly opened and closed, ran the page in a browser to confirm it rendered as expected, and reviewed the structure for consistent nesting and indentation.

**2. What best practices did I follow for writing clean, readable code?**

I used consistent indentation, meaningful `id`/`class` names, semantic elements instead of generic `<div>`s, and grouped related content together in clearly labeled sections.

**3. How would I improve my website if I had more time?**

I would add CSS for visual styling, JavaScript for form validation, and additional pages (like a full menu or an about page) linked through the navigation.

## Technical Requirements Checklist

- [x] 25+ different HTML elements used
- [x] 15+ different HTML attributes used
- [x] Semantic HTML structure implemented
- [x] Website works in web browser
- [x] GitHub repository with all code
- [x] README.md file with documentation
- [ ] Instructor added as collaborator (username: instructor-webdev)
- [ ] Instructor followed on GitHub
- [ ] Google Classroom submission completed