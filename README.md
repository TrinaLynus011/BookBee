BookBee 🐝📚

A Java-Based Book Recommendation System

Discover. Play. Read. – Personalized recommendations powered by Java & MySQL

📖 About

BookBee is a smart book recommendation system built with Java Swing and MySQL, designed to make reading more engaging and personalized.
It uses a hybrid recommendation algorithm (collaborative + content-based filtering) to provide tailored book suggestions that evolve with user preferences.

✨ Features
🏠 Welcome Frame

Login, registration & profile management

Clean teal-themed UI for easy navigation

📝 Smart Questionnaire

16-question survey capturing detailed preferences

Covers genres like Adventure, Romance, Fantasy, Horror, Mystery, Business, Self-Help & more

🎮 Mystery Luck Game

Gamified, genre-based discovery

Users pick from 3 random mystery books

⭐ Ratings & Reviews

Interactive star rating (1–5) with optional reviews

Feedback enhances future recommendations

📚 Personalized Recommendations

3 curated book suggestions per session

Includes title, author, publisher, rating, summary, and genre

🗄️ Database Integration

Secure MySQL-backed storage for users & books

40+ curated titles across multiple genres

SHA-256 password hashing & input validation

🛠️ Tech Stack

Language: Java

GUI: Swing

Database: MySQL

Connectivity: JDBC

Principles: OOP, Inheritance, Interfaces

🚀 Getting Started
Prerequisites

JDK 8+

MySQL 5.7+

MySQL Connector/J

IDE (Eclipse / IntelliJ IDEA / NetBeans)

Database Setup
CREATE DATABASE bookbee;
USE bookbee;

CREATE TABLE users (M
  id INT AUTO_INCREMENT PRIMARY KEY,
  user VARCHAR(50) UNIQUE NOT NULL,
  email VARCHAR(100) UNIQUE NOT NULL,
  pwd VARCHAR(255) NOT NULL
);

CREATE TABLE books (
  id INT AUTO_INCREMENT PRIMARY KEY,
  genre VARCHAR(50) NOT NULL,
  title VARCHAR(200) NOT NULL,
  author VARCHAR(100) NOT NULL,
  image_path VARCHAR(255),
  details TEXT
);

CREATE TABLE users_genre (
  id INT AUTO_INCREMENT PRIMARY KEY,
  genre TEXT NOT NULL
);


Update connection credentials in Java files:

Default: localhost:3306/bookbee

Username: root | Password: <your-password>

Installation
# Clone repository
git clone https://github.com/TrinaLynus011/BookBee.git
cd BookBee

# Populate database
java BookBee.BookDataInserter

# Launch application
java BookBee.WelcomePage

🏗️ Architecture

Core Components:

WelcomePage.java – Entry point

RegistrationForm.java – User registration

LoginPage.java – Authentication & recovery

EditDetailsPage.java – Profile editing

QuestionnaireForm.java – Preference survey

MysteryLuckGame.java – Gamified discovery

StarRatingSystem.java – Ratings & reviews

BookDataInserter.java – Database setup

Book.java – Book entity

Database Schema:

users → authentication & profiles

books → catalog of titles

users_genre → preference tracking

📚 Book Collection

Includes 40+ titles across categories:

Fantasy – The Hobbit, Harry Potter

Sci-Fi – Dune, Foundation

Mystery – Gone Girl

Romance – Pride & Prejudice

Horror – The Shining, Bird Box

Thriller – The Da Vinci Code

Historical – The Book Thief

YA – Hunger Games

Biography – Becoming, Steve Jobs

Self-Help – Atomic Habits

Classics – 1984, To Kill a Mockingbird

🔒 Security

Password strength validation (8+ chars, mixed)

SHA-256 hashing for secure storage

SQL injection protection

Email verification for recovery

💡 Innovation

Gamified discovery via Mystery Game

Hybrid recommendation algorithm

Continuous improvement with user ratings

Interactive & visual UI elements

🎯 Workflow

Register / Login

Complete preference questionnaire

Play Mystery Game

Receive curated recommendations

Rate & review books

Explore new genres

🚧 Roadmap

 AI-driven recommendation engine

 Social & community features

 Mobile app (Android/iOS)

 Online bookstore integration

 Reading progress tracking

 Book clubs & discussions

 Multi-language support

🐞 Troubleshooting

DB Connection Error → Check MySQL service & credentials

JDBC Driver Missing → Add MySQL Connector/J to classpath

Empty Results → Run BookDataInserter.java
