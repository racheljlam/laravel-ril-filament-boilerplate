
# Project Setup

This project is a Laravel application. Below are concise steps to get it running locally.

## Prerequisites

- PHP (version required by this project; check `composer.json`)
	https://www.php.net/
- Composer
	https://getcomposer.org/
- Node.js and npm/yarn (for building frontend assets)
	https://nodejs.org/
- SQLite (for local development database - lightweight option)
	https://www.sqlite.org/download.html
	Or any other database system (MySQL, PostgreSQL, etc.)

## Quick start — local development

1. Clone the repository and enter the project directory.

2. Install PHP dependencies:

	 composer install

3. Copy the example environment file and set your environment variables (database, mail, etc.):

	 cp .env.example .env

4. Generate the application key:

	 php artisan key:generate

5. **Quick SQLite setup (recommended for local development):**

	 For easy local development, you can use SQLite instead of setting up MySQL/PostgreSQL:

	 - Open `.env` and update the database configuration:
	   ```
	   DB_CONNECTION=sqlite
	   DB_DATABASE=/absolute/path/to/your/project/database/database.sqlite
	   ```

	 - Create the SQLite database file:
	   ```
	   touch database/database.sqlite
	   ```

	 - Skip to step 7 (migrations) if using SQLite.

6. **Alternative: Configure your database connection in `.env`** (MySQL/PostgreSQL):

	 If you prefer MySQL or PostgreSQL, configure these settings in `.env`:
	 (DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD)

7. Run the database migrations:

	 php artisan migrate

	 - To run migrations and also seed the database (if seeds exist):

		 php artisan migrate --seed

	 - To reset the database and run all migrations fresh:

		 php artisan migrate:fresh --seed

8. Install frontend dependencies and build assets (if you plan to work on the frontend):

	 npm install
	 npm run dev

	 Or for production build:

	 npm run build

9. Start the local development server:

	 php artisan serve

	 The app will be available at http://127.0.0.1:8000 by default.

## Additional commands

- Run the test suite:

	./vendor/bin/phpunit

- Clear and cache config/routes/views:

	php artisan config:cache
	php artisan route:cache
	php artisan view:clear

## Troubleshooting

- If migrations fail, verify your database settings in `.env` and ensure the database server is running.
- If composer install errors occur, make sure your PHP version and extensions meet the requirements in `composer.json`.

---

If you'd like, I can add a short section describing the database schema or example `.env` values for local development.
