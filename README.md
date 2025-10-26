# Il Risparmio Essenziale | Blog

This repository contains the static HTML and CSS files for "Il Risparmio Essenziale" (Essential Savings), a storytelling companion blog for the main `cataloguethisweek.com` website. The site is designed to connect with users on a human level, sharing narratives about the experience of saving money in supermarkets around the world, all built without JavaScript.

## Project Overview

The blog's purpose is to find the human element in the act of saving. It moves away from purely transactional advice and instead tells stories—about discovering new recipes, connecting with family, or finding joy in simple, smart choices. It supports the main `cataloguethisweek.com` platform by providing thoughtful, engaging content that resonates with readers on a deeper level.

### Design & Tone Choices

Based on the project's random selection requirements, the following identity was established for this version of the blog:

*   **Language:** Italian
*   **Theme:** PureLine (Interpreted as a **Minimalist Clean** theme with a focus on white space, clean typography, and a simple color palette of white, light gray, and a single blue accent).
*   **Font:** Inter (A highly readable and modern sans-serif font from Google Fonts).
*   **Tone of Voice:** Storytelling / Narrative

This results in a blog with a calm, elegant, and thoughtful aesthetic that presents saving money not just as a practical task, but as part of a meaningful lifestyle.

### Technical Specifications

*   **Frameworks:** None. This is a pure HTML5 and CSS3 static website.
*   **Styling:** A single `styles.css` file manages all styling, including the minimalist theme, responsive layouts, and typography.
*   **Responsiveness:** The layout is mobile-first, using CSS Flexbox and Grid for a seamless experience on all screen sizes.
*   **Dependencies:** The only external resource is the "Inter" font fetched from Google Fonts.
*   **Images:** Placeholder images from `https://picsum.photos` are used to enhance the visual storytelling.

## File Structure

The project uses a simple, flat structure for easy management.

```
/
├── index.html                    # Homepage - Introduces the blog's philosophy and features the latest stories
├── offers.html                   # A curated list of flyers, framed as inspiration for new stories
├── about.html                    # About Us page, telling the story behind the blog's mission
├── contact.html                  # A contact page inviting readers to share their own savings stories
├── styles.css                    # All CSS styles for the website
├── article-kroger-us.html        # A story about shopping at Kroger in the US
├── article-tesco-uk.html         # A story about shopping at Tesco in the UK
├── article-aldi-de.html          # A story about shopping at ALDI in Germany
├── article-walmart-ca.html       # A story about shopping at Walmart in Canada
├── article-woolworths-au.html    # A story about shopping at Woolworths in Australia
├── article-pick-n-pay-za.html    # A story about shopping at Pick n Pay in South Africa
└── README.md                     # This documentation file
```

### How to Add a New Article

Adding a new story to the blog is straightforward:

1.  **Create a New File:** Create a new HTML file in the root directory (e.g., `article-new-story-it.html`).
2.  **Use a Template:** Copy the entire content from an existing article file (like `article-kroger-us.html`) and paste it into your new file.
3.  **Update Head Content:** In the `<head>` section, update the `<title>` and `<meta>` description/keywords tags in Italian to reflect the new story.
4.  **Update Article Header:** Change the main `<img>` source, the `<h1>` title, the publish date, and the category.
5.  **Write New Content:** Replace the sample text within the `<div class="article-content">` with your new 600-word story in Italian, maintaining the narrative tone.
6.  **Update Sidebars:** Update the "Altre Storie" list in your new article's sidebar. It is also best practice to add a link to your new story in the sidebars of the *other* existing articles.
7.  **Add to Homepage:** Open `index.html` and add a new `<article class="article-card">` block in the "Storie Recenti" section. Update the link, image, title, and excerpt to point to your new article file.
