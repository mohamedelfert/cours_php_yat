# PHP Course Exercises (YAT)

A collection of **PHP learning exercises and mini-projects** written while taking a PHP course at YAT. The repository grows from basic language exercises (operators, arrays, control structures, forms) to small form-driven applications and a full hospital management mini-system with a MySQL database.

## What's inside

### Language basics (`PHP3-1/`)

- First pages and output (`myFirstPage.php`, `MyName.php`)
- Operators and control structures (`operators.php`, `ControlStat.php`)
- Arrays, functions, and drawing tables (`array.php`, `functionPage.php`, `drowTable.php`)
- Forms, a calendar, and a degree/grade exercise (`myform/`, `calender.php`, `Degree.php`)

### Mini calculators & utilities

| Folder | Exercise |
|---|---|
| `+/` | Addition form |
| `div/` | Division form |
| `multi/` | Multiplication |
| `calc/` | Calculator |
| `salary/` | Salary calculator |
| `nationalid/` | National ID helper |
| `char.php` | Character/string exercise |
| `sessoin.php` | PHP sessions exercise |

### File uploads (`UploadFiles/`)

Uploading files and images to the server (`UploadFile.php`, `uploadImg.php`), with an `upload/` target directory.

### Hospital mini-system (`Hospital/`)

A small hospital management application with doctor registration, login, admin and member areas, image uploads, and a MySQL schema (`hospital30_9.sql`).

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP (page-based exercises) |
| Database | MySQL (hospital mini-system) |
| Frontend | HTML, CSS |

## Running the exercises

### Requirements

- PHP with a web server (Apache/XAMPP/WAMP) or PHP's built-in server
- MySQL (only for the `Hospital/` mini-system)

```bash
git clone https://github.com/mohamedelfert/cours_php_yat.git
cd cours_php_yat
php -S localhost:8000
```

Then open the exercise you want, for example `http://localhost:8000/calc`, `http://localhost:8000/PHP3-1/array.php`, or `http://localhost:8000/Hospital`.

For the hospital system, first create a MySQL database, import `Hospital/hospital30_9.sql`, and update the credentials in `Hospital/Conection.php`.
