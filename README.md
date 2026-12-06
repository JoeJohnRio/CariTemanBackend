# Cari Teman backend

The REST API behind [Cari Teman](https://github.com/JoeJohnRio/Cari-Teman-Skripsi-), the Android app I built for my final-year project at university in 2020. Students use the app to find teammates for internships (PKL) and competitions (Lomba), and to find places that take interns.

I wrote this backend alongside the app, from February to July 2020.

## What the API covers

- **Accounts:** register, log in and check an account, with JWT tokens. New student accounts wait for an admin to verify them.
- **Student profiles:** faculty, study programme and specialisation, skills and hobbies, field of work, profile photo, and competition and organisation experience.
- **Friends:** add and confirm friends, and mark favourites for internships or competitions.
- **Teams (kelompok):** create a team, invite friends, confirm or remove members, and edit the team's details.
- **Internship places:** list and filter them by field of work and city, view a place's profile, add places, save favourites and write reviews.
- **Search:** search students and internship places, with a saved search history.
- **Recommendations:** students recommend each other. The home screen suggests students and places, using counts of experience, recommendations, teams and reviews.
- **History:** recently viewed profiles and internship places.
- **Messages:** direct messages between students and team chats.
- **Admin:** a separate login for admins, who list and confirm students waiting for verification.

All routes are in [`routes/api.php`](routes/api.php).

## How it's built

- Laravel 6 on PHP 7.2
- MySQL, with the schema in Laravel migrations ([`database/migrations`](database/migrations))
- Eloquent models for each table, such as `Mahasiswa` (student), `Kelompok` (team) and `TempatPkl` (internship place)
- [tymon/jwt-auth](https://github.com/tymondesigns/jwt-auth) for token login from the Android app

## Running it

Requirements: PHP 7.2 or newer, Composer and MySQL.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
```

Set the `DB_` values in `.env` to your MySQL database, then:

```bash
php artisan migrate
php artisan serve
```

The API is then at `http://localhost:8000/api`. The server from 2020 is no longer online.
