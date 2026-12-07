# Bhoj Bari: Food Website (WordPress)

Lab project 3 of 9 · **Live:** https://bhojbari.masumaflow.com

Developed using WordPress on a local XAMPP server, "Bhoj Bari" presents a Bangladeshi restaurant with a warm and inviting interface. The site was built with the popular Astra theme and the Elementor page builder, and includes Home, Menu, Gallery, About Us and Contact pages. The food menu is organised into four categories, Biryani & Rice, Curry & Bhuna, Snacks & Grill and Lunch Combos, with prices in Taka. Plugins were used to improve the experience: Modula creates a creative-grid image gallery with a lightbox, SureForms powers the table reservation form, and a dropdown menu takes visitors straight to each food category. The setup highlights how effectively WordPress can manage a content-heavy site without deep backend programming.

## Built with

WordPress 7.1.5, on a local XAMPP server, now hosted at https://bhojbari.masumaflow.com

**Theme**

- Astra 4.14.3

**Plugins**

- All-in-One WP Migration and Backup 7.114
- Elementor 4.4.2
- Modula 3.0.22
- Starter Templates 4.7.13
- SureForms 2.14.3
- SureRank SEO 1.11.2
- Ultimate Addons for Elementor (UAE) 2.9.8

## What is in this repo

- `wp-content/uploads/`: images and logos used on the site (Unsplash photos), plus locally hosted fonts
- `wp-content/astra-local-fonts/`: Google Fonts downloaded by Astra so nothing loads from a CDN
- `database/content.sql`: pages, Elementor layouts, menus, products and settings. It has **no** user accounts, passwords, API keys, orders, logs or form entries.

WordPress core and the third-party theme and plugins listed above are not included. Install them from wordpress.org (Pro Elements from its GitHub releases).

## Restore locally

1. Install WordPress and create an admin user.
2. Install and activate the theme and plugins listed above.
3. Copy this repo's `wp-content` folder over the site's `wp-content`.
4. Import `database/content.sql` with phpMyAdmin or `mysql`.
5. Run `wp search-replace 'http://localhost/3-Food-Website' 'http://YOUR-SITE' --all-tables`, then `wp elementor flush-css`.

## Screenshots

**Home**

![Home](screenshots/3-home.jpg)

**Menu with food categories**

![Menu with food categories](screenshots/3-menu.jpg)

**Gallery**

![Gallery](screenshots/3-gallery.jpg)

**Contact & table booking**

![Contact & table booking](screenshots/3-contact.jpg)

---

Made by **Masuma Shikder** for the Web Engineering Lab (0613-228), Department of Multimedia and Creative Technology, Daffodil International University, Summer 2026.
