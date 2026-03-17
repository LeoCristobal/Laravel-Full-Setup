# Laravel Full Setup

This repository contains a pre-configured Laravel application with a modern dev setup.

## 🚀 Getting Started (after `git clone`)

1. **Install PHP dependencies**

    ```bash
    composer install
    ```

2. **Install NPM dependencies**

    ```bash
    npm install
    ```

3. **Copy the environment file**

    ```bash
    cp .env.example .env
    ```

4. **Generate the application key**

    ```bash
    php artisan key:generate
    ```

5. **Set up the database**
    - Update `.env` with your database credentials (DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD).
    - Run migrations + seeders:

        ```bash
        php artisan migrate --seed
        ```

6. **Build frontend assets**
    - For development (watch mode):

        ```bash
        npm run dev
        ```

    - For production:

        ```bash
        npm run build
        ```

7. **Start the local server**

    ```bash
    php artisan serve
    ```

## 📌 Helpful Commands

- Run tests (preferred):

    ```bash
    php artisan test
    ```

- Run tests (direct Pest binary):

    ```bash
    ./vendor/bin/pest
    ```

- Run PHPStan (static analysis):

    ```bash
    ./vendor/bin/phpstan analyse
    ```

- Run formatter (Rector + Pint):

    ```bash
    composer run format
    ```

- Run rector rules:

    ```bash
    ./vendor/bin/rector process
    ```

## � Installed Tools & Setup

### Playwright (browser testing)

```bash
composer require pestphp/pest-plugin-browser --dev
npm install playwright@latest
npx playwright install
```

### Rector (code refactoring + formatting)

```bash
composer require rector/rector --dev
composer require --dev driftingly/rector-laravel
vendor/bin/rector
```

Rector configuration lives in `rector.php`.

### Boost (dev helpers)

```bash
composer require laravel/boost --dev
php artisan boost:install
```

## �🧩 Notes

- This project uses **Laravel**, **Inertia**, and **Vite**.
- Make sure you have **PHP 8.2+**, **Composer**, **Node.js 20+**, and **npm/yarn/pnpm** installed.

---

If you run into any issues, check the output of `php artisan optimize:clear` and verify your `.env` values are correct.
