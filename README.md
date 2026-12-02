Book-Shopify

A responsive, front-end online bookstore built with HTML, CSS and JavaScript and deployed on GitHub Pages.

Live Demo Show Image Show Image Show Image Show Image

Table of Contents
Overview
Features
Pages
Tech Stack
Project Structure
Getting Started
Deployment
Roadmap
Author
License
Overview

Book-Shopify is a static e-commerce storefront that demonstrates the core user interface of an online bookshop: product browsing, promotional offers, customer reviews, a blog section and account pages. It focuses on clean layout, smooth in-page navigation and a responsive design that works across desktop, tablet and mobile screens.

Live site: https://ragunathapoorva.github.io/Book-shopify/

Features
Area	Description
Navigation	Sticky header with smooth-scroll links to Home, Featured, Arrivals, Reviews and Blogs
Authentication UI	Sign-in form with remember-me, forgot-password and create-account flows
Hero Section	Promotional banner (up to 25% off) with a book showcase and call-to-action
Service Highlights	Worldwide delivery, secure payment and 24/7 support
Featured Books	Eight curated titles showing discounted and original prices, each linking to its own purchase page
New Arrivals	Grid of recently added books with offer pricing
Deal of the Day	Promotional banner with offers up to 50%
Customer Reviews	Testimonial cards from customers
Blog	Reading-focused articles such as book recommendations and building a personal library
Footer	Store locations, quick links, account links and contact information
Responsive Design	Adapts to desktop, tablet and mobile viewports
Pages
File	Purpose
index.html	Landing page with all main sections
account.html	Account creation page
forgot.html	Password recovery page
buy1.html to buy8.html	Purchase pages for individual books
scv.html	Additional page linked from the header
Tech Stack
Markup: HTML5
Styling: CSS3
Scripting: JavaScript
Hosting: GitHub Pages
Project Structure
text
Book-shopify/
├── image/            # Book covers, banners, reviewer photos, blog images
├── index.html        # Home page
├── account.html      # Account creation
├── forgot.html       # Password recovery
├── buy1.html         # Purchase pages (buy1 to buy8)
├── scv.html          # Additional page
└── README.md
Getting Started
Prerequisites

A modern web browser

Git (optional, for cloning)

Run Locally

bash

# Clone the repository

git clone https://github.com/RagunathApoorva/Book-shopify.git

# Navigate into the project
cd Book-shopify

# Open index.html in your browser

For automatic reloads during development, use the Live Server extension in Visual Studio Code.

Deployment

The site is deployed with GitHub Pages:

Push the project to a GitHub repository.

Open Settings → Pages.

Under Source, select the main branch and the / (root) folder.

Save. The site will be available at https://<username>.github.io/Book-shopify/.

Roadmap
[ ] Functional shopping cart and checkout

[ ] Backend authentication and user accounts

[ ] Payment gateway integration

[ ] Search and category filtering

[ ] Database-driven product catalog

[ ] Order history and wishlist




Author

Ragunath

GitHub: @RagunathApoorva
Portfolio: ragunathapoorva.github.io/Ragunath-portfolio
Email: ragunathsuresh2004@gmail.com
