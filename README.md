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

The **complete WordPress site**: WordPress core, the theme, every plugin, all uploaded images and locally hosted fonts, plus `database/full-site.sql`.

For privacy, the database export has **no** admin password hash, login sessions, security keys, chatbot log, payment settings, orders or form submissions. `wp-config.php` is not included either (it holds database settings and secret keys); use the `wp-config-sample.php` that comes with WordPress.

## Run it locally (XAMPP)

1. Clone this repo into `C:\xampp\htdocs\3-Food-Website`.
2. Create a MySQL database in phpMyAdmin and import `database/full-site.sql`.
3. Copy `wp-config-sample.php` to `wp-config.php` and fill in the database name, user and password. Add fresh keys from https://api.wordpress.org/secret-key/1.1/salt/
4. If you use a different folder or domain, run `wp search-replace 'http://localhost/3-Food-Website' 'http://YOUR-SITE' --all-tables`.
5. Set an admin password: `wp user update admin --user_pass=NEW-PASSWORD`.
6. Go to Settings > Permalinks and click Save, then open the site.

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
