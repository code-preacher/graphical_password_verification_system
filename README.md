# Graphical Password Authentication System

Combines a text password with selected slices of images at login.

## Features

- Register with images and chosen slices
- Multi-step login
- Change the graphical password, text password, picture or profile details

## Built with

- PHP
- MySQL (MySQLi)
- jQuery

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/graphical_password_verification_system.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `change_graphicalpw/extract_here.zip`, `change_profilepic/extract_here.zip`, `change_text_pw/extract_here.zip`, `change_user_details/extract_here.zip`, `log_in/extract_here.zip`, `registration/extract_here.zip`, `user/extract_here.zip`.
4. Create a MySQL database named `gpas_final` and import `sql/gpas_final.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `change_graphicalpw/db.php`, `change_profilepic/db.php`, `change_text_pw/db.php`, `change_user_details/db.php`, `db.php`, `log_in/db.php`, `registration/db.php`.
6. Start Apache and MySQL, then open `http://localhost/graphical_password_verification_system/`.

## Database tables

`user`

## Project structure

| Folder | Contents |
| --- | --- |
| `sql/` | Database file |
| `user/` | User pages |
