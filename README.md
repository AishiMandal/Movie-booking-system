# Movie-booking-system
A terminal-based Movie Booking System built with Python and MySQL, featuring CRUD operations, foreign key relationships, and interactive command-line menus.
# 🎬 Movie Booking System (Python + MySQL)

A lightweight, terminal-based application that allows administrators to manage movie listings and users to book tickets. This project demonstrates core CRUD (Create, Read, Update, Delete) concepts and relational database management using Python and MySQL. 

## ✨ Features

* **Admin Controls:** Add, update, view, and delete movie listings (Title, Theatre, Hall, Showtime).
* **User Booking:** Users can view available movies and book a ticket simply by entering a Movie ID.
* **Relational Database:** Utilizes Foreign Keys to link user bookings directly to movie listings.
* **Data Joining:** Uses SQL `JOIN` queries to fetch and display comprehensive ticket details (combining user data with movie data).
* **Interactive CLI:** Easy-to-use command-line interface with a structured menu system.

## 🛠️ Technologies Used

* **Language:** Python 3.x
* **Database:** MySQL
* **Library:** `mysql-connector-python`

## 🗄️ Database Schema

The database (`movie_db`) consists of two relational tables:

1. **`movie_list`**: Stores available movies.
   * `id` (Primary Key), `movie_name`, `theatre_name`, `hall_number`, `showtime`
2. **`user_booking`**: Stores user tickets.
   * `id` (Primary Key), `name`, `movie_id` (Foreign Key referencing `movie_list.id`)

