# My Web Development Learning Journey

This README is my own record of what I learned during the first phase of my internship starting from the very basics of "what actually happens when you open a website," going through Git/GitHub, HTML, CSS, and finally the tools I actually use every day to write code.

## 1. What Happens When a Website Loads?

Before writing a single line of HTML, I first learned *what actually happens behind the scenes* when someone types a URL and hits enter. It's not magic it's a sequence of well-defined steps, and every one of them adds a bit of delay (even if it's just milliseconds).

There are **5 major steps**:

```mermaid
flowchart LR
    A[User types URL] --> B[DNS Lookup]
    B --> C[TCP Connection]
    C --> D[TLS Handshake]
    D --> E[HTTP Request/Response]
    E --> F[Rendering]
```

1. **DNS (Domain Name System)** The browser doesn't understand "google.com," it understands IP addresses. So the first step is asking a DNS server to translate the human-friendly domain name into an actual server IP address. Think of it like a phonebook: you know the person's name, DNS gives you their number.

2. **TCP (Transmission Control Protocol)** Once the browser has the IP address, it needs to actually establish a reliable connection with that server. This happens through the TCP **3-way handshake**: SYN â†’ SYN-ACK â†’ ACK. This makes sure both sides (browser and server) agree they're ready to talk before any real data flows.

3. **TLS (Transport Layer Security)** If the site is HTTPS (which almost all modern sites are), a secure encrypted tunnel needs to be set up before any actual content is exchanged. This is the TLS handshake it's what makes the little padlock icon appear in the browser and ensures nobody in between can read or tamper with the data.

4. **HTTP Request/Response** Now that a secure connection exists, the browser actually *asks* for the webpage ("GET /index.html") and the server *responds* with the actual files HTML, CSS, JS, images, etc.

5. **Rendering** The browser takes all that raw HTML/CSS/JS and turns it into the actual visual page we see this involves building the DOM, applying CSS (CSSOM), painting pixels, and running JavaScript.

**Why this matters:** every one of these steps costs time. That's exactly why later I learned things like "convert images to WebP" or "avoid tables for layout" because they directly affect how much data has to be downloaded and how fast rendering happens. It all connects back to this one flow.

---

## 2. Shared vs Dedicated Servers

Before jumping into code, I also learned where a website actually *lives* because a website isn't just files, it's files sitting on a server somewhere that's always running.

| | Shared Hosting | Dedicated Hosting |
|---|---|---|
| **What it means** | Your website shares one physical server with many other websites | You (or your company) get an entire server exclusively |
| **Cost** | Cheap | Expensive |
| **Performance** | Can slow down if other sites on the same server get heavy traffic | Consistent, since resources aren't shared |
| **Control** | Limited configuration | Full control over server settings |
| **Good for** | Small projects, portfolios, students learning | Large-scale apps, companies with heavy traffic |

A simple way I remember this: shared hosting is like living in a PG/hostel cheaper, but you share the kitchen and washroom with others. Dedicated hosting is like having your own flat costs more, but nobody else's usage affects you.

---

## 3. Git and GitHub Version Control Deep Dive

This was one of the biggest chunks of learning, because it's not really "one topic" it's a whole way of working that every developer needs. I want to be careful here because people (including me, at first) mix up **Git** and **GitHub** as if they're the same thing. They aren't.

### Git vs GitHub the core difference

```mermaid
flowchart TB
    subgraph Local["Your Computer"]
        A[Git] --> B["Tracks changes in your project<br/>(commits, branches, history)"]
    end
    subgraph Remote["The Cloud"]
        C[GitHub] --> D["Hosts your Git repositories online<br/>(backup, sharing, collaboration)"]
    end
    Local -- "git push" --> Remote
    Remote -- "git pull / clone" --> Local
```

- **Git** is a **tool** specifically, a *version control system* that runs locally on your computer. It doesn't need the internet at all. Its whole job is to track every change you make to your project's files over time, so you can always go back to an earlier version, see who changed what, or work on a different "branch" of the project without breaking the main code.

- **GitHub** is a **platform/website** that hosts Git repositories in the cloud. It's built *on top of* Git, but adds things Git itself doesn't have: a place to store your repo online, a UI to browse code, collaboration features (pull requests, issues), and social/portfolio features (like your profile, followers, stars).

Put simply: **Git is the engine, GitHub is the garage where you park and show off the car.** You can use Git without ever touching GitHub (you'd just be tracking history locally). But you can't have a GitHub repo without Git working underneath it.

### Core Git Concepts I Learned

- **Repository (repo)** a folder that Git is tracking. It contains your project files plus a hidden `.git` folder that stores all the history.
- **Commit** a "save point" or snapshot of your project at a specific moment, along with a message describing what changed. Good commit messages matter `"fixed navbar alignment bug"` is far more useful than `"update"` when you're looking back at history months later.
- **Branch** a parallel version of your project. The default branch is usually called `main`. Branches let you experiment or build a feature without touching the working/main version until it's ready.
- **Clone** copying a GitHub repo down to your own computer so you have a full local working copy.
- **Push** sending your local commits up to GitHub, so the online repo matches your computer.
- **Pull** pulling down the latest changes from GitHub to your computer (important when working with others, or across multiple devices).

```mermaid
flowchart LR
    A[Working Directory<br/>edit files] -- "git add" --> B[Staging Area]
    B -- "git commit" --> C[Local Repository]
    C -- "git push" --> D[GitHub<br/>Remote Repository]
    D -- "git pull" --> C
```

### GitHub-Specific Things I Learned

- **README files** every good repo needs one. It's the first thing anyone sees, so it should explain what the project is, how to run it, and anything important about it (which is exactly what I'm practicing by writing this one!).
- **GitHub Pages** a free way to host a static site directly from a GitHub repo. This is how I hosted my resume project live at `unishkabisht.github.io/resume` no separate hosting needed.
- **Profile README** a special repo named exactly the same as your username, which GitHub renders on your profile page. This is where I added stats cards, badges, and streak widgets to make my profile look more professional to recruiters.
- **Commit conventions** writing clean, descriptive, and consistent commit messages instead of vague ones, so the project history actually tells a story.
- **Contribution streaks** GitHub's activity graph (the green squares) tracks daily commits, which is a nice way to stay consistent, though I learned not to over-focus on "green squares for the sake of it" quality of commits matters more than just quantity.

---

## 4. HTML The Skeleton of a Website

### What HTML Actually Is
HTML (HyperText Markup Language) isn't a programming language it doesn't have logic or calculations. It's a **markup language**, meaning its whole job is to describe the *structure* and *meaning* of content on a page. Think of it as the skeleton of a body it gives shape, but no styling and no behavior on its own.

### Semantic Tags
This was one of the most important shifts in how I thought about HTML. Instead of wrapping everything in generic `<div>` tags, semantic tags actually describe *what* the content is:

```html
<header>...</header>
<nav>...</nav>
<main>
  <article>...</article>
  <section>...</section>
  <aside>...</aside>
</main>
<footer>...</footer>
```

**Why semantic tags matter:**
- **Accessibility** screen readers for visually impaired users rely on these tags to understand page structure. A `<div>` tells them nothing; a `<nav>` tells them "this is navigation."
- **SEO** search engines like Google use semantic structure to understand what's important on your page (e.g., `<article>` vs random `<div>`s), which affects ranking.
- **Readability for developers** when I open someone else's code and see `<footer>` instead of `<div class="footer-wrapper-2">`, I immediately know what it is.

### Why Not Use Tables for Layout
Early web development (and honestly some beginners even today) used `<table>` tags to arrange page layout putting the navbar in one cell, content in another, sidebar in another. I learned **why this is a bad practice**:

- Tables were designed to display **tabular data** (like a spreadsheet), not for positioning elements on a page.
- Table-based layouts are **heavier** more nested markup means more DOM elements, which means the browser takes longer to parse, compute layout, and render (going back to that "Rendering" step from Section 1!).
- They're **not responsive-friendly** making a table-based layout adapt to mobile screens is a nightmare compared to modern CSS layout tools like Flexbox and Grid.
- They hurt **accessibility**, since screen readers try to read tables as data grids, which confuses users when the table is actually just a layout trick.

So the rule I learned: **use tables only for actual tabular data, never for page layout.**

### Why Convert Images to WebP
This connects directly back to page-load performance:
- **WebP** is a modern image format that gives significantly smaller file sizes compared to JPEG/PNG, often 25â€“35% smaller, at similar visual quality.
- Smaller image size = less data to download = faster HTTP response step = faster overall page load.
- Since images are usually the heaviest assets on a webpage, optimizing them has one of the biggest impacts on performance.

---

## 5. CSS Giving the Skeleton Style

If HTML is the skeleton, **CSS (Cascading Style Sheets)** is the skin, clothes, and overall appearance colors, spacing, layout, fonts, everything visual.

### Ways to Add CSS
I learned there are **3 main ways** to apply CSS to HTML:

```mermaid
flowchart TD
    CSS[Ways to add CSS] --> Inline["Inline CSS<br/>(style attribute on the tag itself)"]
    CSS --> Internal["Internal CSS<br/>(inside &lt;style&gt; tag in &lt;head&gt;)"]
    CSS --> External["External CSS<br/>(separate .css file linked via &lt;link&gt;)"]
```

1. **Inline CSS** writing style directly on the element: `<p style="color:red;">`. Quick, but messy and hard to maintain you end up repeating styles everywhere.
2. **Internal CSS** writing a `<style>` block inside the `<head>` of the HTML file. Better than inline, but still tied to a single page.
3. **External CSS** a completely separate `.css` file, linked using `<link rel="stylesheet" href="style.css">`.

**Why external CSS is the best practice:**
- **Separation of concerns** HTML handles structure, CSS handles style. Mixing them makes code messy and hard to maintain.
- **Reusability** one CSS file can style multiple HTML pages, so you don't repeat yourself.
- **Caching** browsers cache external CSS files, so on repeat visits the page loads faster since it doesn't need to re-download the styles.
- **Cleaner collaboration** in team projects, designers/developers can work on CSS without touching HTML structure.

This is exactly why in my resume project, I made sure to keep styles in a separate `style.css` file instead of inline styling.

### CSS Selectors
This is how CSS "targets" which HTML element to style. I learned the main types:

| Selector | Syntax | Targets |
|---|---|---|
| **Universal** | `*` | Every single element on the page |
| **Element/Tag** | `p`, `h1`, `div` | All elements of that tag type |
| **Class** | `.classname` | Any element with that class (reusable across many elements) |
| **ID** | `#idname` | One specific unique element (should only be used once per page) |
| **Nested/Descendant** | `.parent .child` | An element that's inside another specific element |

**Key distinction I learned:** Classes are meant to be reused across multiple elements (like styling every card the same way), while IDs are meant to be unique used for one specific element only (like a specific header or a unique section). Mixing this up is a common beginner mistake.

Nested selectors were especially useful in my projects for example, targeting `.sidebar h2` to style only the headings *inside* the sidebar, without affecting headings elsewhere on the page.

---

## 6. Tools I Actually Use to Write and Test Code

Alongside the concepts, I also got hands-on with a few tools that made learning and building a lot smoother. Each one serves a different purpose in the workflow.

### Dillinger.io Markdown Editor
This is a free, browser-based Markdown editor with a **split-screen view**: I write Markdown on the left, and the formatted output renders live on the right. It's built on the same editor engine that powers VS Code, so it has proper syntax highlighting and a smooth writing experience without needing to install anything.

I mainly used it to draft and preview files like `README.md` and `css.md` before pushing them to GitHub, because GitHub's own preview only shows up *after* committing Dillinger lets me see the rendered version instantly while I'm still writing, and it can even export the file straight to Markdown, HTML, or PDF, or sync directly with GitHub.

### CodePen.io Front-End Playground
CodePen is an online code editor specifically for front-end code it gives you three side-by-side panels for **HTML, CSS, and JavaScript**, with a live preview that updates instantly as you type. There's nothing to install and no setup required.

I used it mainly for **quick experiments** trying out a CSS hover effect, testing a small layout idea, or checking why a piece of styling wasn't behaving as expected without needing to open a full project folder just to test one small thing. It's also a genuinely useful learning resource, because CodePen is a big public community, so you can look at how other developers solved similar problems ("Pens") and even fork them to study or modify.

### Antigravity IDE vs VS Code Why I'm Exploring It

**VS Code** is the editor most of the industry uses lightweight, has a massive extension ecosystem, and is essentially the standard for writing HTML/CSS/JS. Most of my actual project files were still written and organized the traditional way.

**Antigravity** is Google's newer **agent-first IDE**, built as a fork of VS Code, but with a fundamentally different approach layered on top:

| | VS Code | Antigravity |
|---|---|---|
| **Core idea** | You write the code; AI (via extensions like Copilot) suggests completions | You describe the task; AI agents plan, write, test, and verify the code |
| **Testing** | You manually run/check your code in a browser | Comes with a built-in browser agent that actually opens the page, clicks around, and verifies it works |
| **Multi-tasking** | One file/task at a time in the same window | Has a "Manager View" where you can run multiple agents on different tasks in parallel |
| **Extension ecosystem** | Extremely mature, years of plugins | Since it's a VS Code fork, existing extensions and keybindings mostly carry over |
| **Best for** | Full manual control, precise line-by-line coding | Faster prototyping, offloading repetitive/boilerplate work, getting a working feature end-to-end faster |

**Why Antigravity feels better for certain things:** with plain VS Code (even with AI extensions), I still have to manually open the browser, check if my layout broke, look at the console for errors, and fix things one at a time. Antigravity's agent actually **opens a real browser, interacts with the page like a user would, and reports back** if something's broken closer to having someone test the page for me while I focus on the bigger picture. For a beginner building small projects, this doesn't replace actually learning HTML/CSS by hand (which is why I'm still writing my core project code manually), but it's a good example of where the industry is heading and useful for quickly validating an idea or catching a bug I might've missed.

I'm treating Antigravity as something to *explore* alongside VS Code, not a replacement the fundamentals I'm building through manual coding are what actually matter at this stage.

---

## 7. Putting It Into Practice Mini Projects

Theory only really sinks in once you build something. Here's what I actually built to apply all of this:

```mermaid
flowchart TD
    A[Learned HTML + CSS Basics] --> B[Profile Card]
    A --> C[CSS Buttons - 10 variants]
    A --> D[Navigation Bar]
    B --> E[Personal Resume Project]
    C --> E
    D --> E
    E --> F[Regenerated a Template using HTML/CSS]
```

- **Profile Card** my first real mini-project combining a semantic HTML structure with external CSS: image, name, bio, and social links, styled with proper spacing and a card-like shadow effect.
- **CSS Buttons (10 variants)** practiced different button styles (solid, outline, gradient, hover effects, disabled states) to really understand how properties like `background`, `border`, `transition`, and `:hover` work together.
- **Navigation Bar** built using semantic `<nav>` and Flexbox for horizontal alignment, which helped me understand real-world layout thinking instead of just theory.
- **My Own Resume (HTML/CSS)** a two-column layout with a dark sidebar and gold accents, hosted live on GitHub Pages. This was the project where everything came together: semantic tags, external stylesheet, proper class naming, and a layout that's actually responsive-friendly instead of table-based.
- **Regenerating a Template** I took an existing design template and rebuilt it from scratch using clean HTML/CSS, which really tested whether I understood structure and styling on my own, rather than just following a tutorial step by step.

---

## 8. Where I Am Now

Doing these small projects the profile card, the buttons, the navbar, and finally the resume has genuinely made a difference. Before this, HTML and CSS felt like scattered rules I was just memorizing. Now they feel like tools I actually know how to *use* to build something real.

Learning Git and GitHub properly, alongside tools like Dillinger and CodePen, also changed how I think about my workflow it's not just "write code," it's "write code, track it properly, document it well, and test it efficiently." That's a mindset shift, not just a skill.

I feel like my base/fundamentals are properly cleared now I understand not just *how* to write HTML/CSS or use Git, but *why* certain practices (semantic tags, external CSS, avoiding tables for layout, image optimization, clean commits) actually matter, not just as arbitrary rules.

I'm now getting ready to move on to bigger projects going deeper into JavaScript and eventually the MERN stack with a much more solid foundation than when I started.

---
---
