# Laravel Socialite Integration

This project is a Laravel application integrated with Laravel Socialite to provide authentication via **GitHub** and **Google**. It is built on top of the Laravel Livewire starter kit.

## Prerequisites

Ensure you have the following installed on your local machine:
- [PHP](https://www.php.net/) 8.2 or higher
- [Composer](https://getcomposer.org/)
- [Node.js](https://nodejs.org/) and NPM

## Installation

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd socialite
   ```

2. **Install PHP dependencies:**
   ```bash
   composer install
   ```

3. **Install and build Node dependencies:**
   ```bash
   npm install && npm run build
   ```

4. **Environment Setup:**
   Copy the example environment file and generate the application key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Database Setup:**
   Configure your database in `.env` (default is usually SQLite or MySQL). Run migrations to create the necessary tables:
   ```bash
   php artisan migrate
   ```

## Configuration

To enable Social Login, you must configure the following credentials in your `.env` file.

### GitHub Authentication
1. Go to [GitHub Developer Settings](https://github.com/settings/developers).
2. Create a new **OAuth App**.
3. Set the **Authorization callback URL** to: `http://localhost:8000/auth/github/callback`
4. Copy the **Client ID** and **Client Secret** to your `.env` file:

```env
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-client-secret
GITHUB_REDIRECT_URI="${APP_URL}/auth/github/callback"
```

### Google Authentication
1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Create a new project and configure the **OAuth consent screen**.
3. Create **OAuth 2.0 Client IDs** credentials.
4. Set the **Authorized redirect URI** to: `http://localhost:8000/auth/google/callback`
5. Copy the **Client ID** and **Client Secret** to your `.env` file:

```env
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI="${APP_URL}/auth/google/callback"
```

## Usage

1. Start the development server:
   ```bash
   php artisan serve
   ```

2. Visit `http://localhost:8000` in your browser.
3. Navigate to **Log in** `http://localhost:8000/login` or **Register** `http://localhost:8000/register`.
4. Click on the **Continue with GitHub** or **Continue with Google** buttons to authenticate.

## License

The Laravel framework is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
