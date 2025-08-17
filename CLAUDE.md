# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

GreenieSnowie is a dual-season landscaping and snow removal service website built with PHP, MySQL, and vanilla JavaScript. The application automatically switches between two seasonal themes and services:

- **Greenie** (April 1 - November 30): Garden and lawn care services
- **Snowie** (November 15 - April 15): Snow removal services

The site is deployed on Vercel using the `vercel-php@0.7.3` runtime.

## Architecture

### Core Application Flow
- `api/index.php` serves as the main entry point and handles all routing
- Seasonal switching is controlled by date-based logic in `api/index.php:18-23`
- The application uses a single-page architecture with dynamic content switching via JavaScript
- All PHP files are routed through Vercel's routing configuration in `vercel.json`

### Database Architecture
The application uses MySQL with a custom SQL wrapper function in `api/config.php:10-41`:
- `mailing` table: Newsletter subscriptions
- `sent-mail` table: Contact form submissions
- Database connection uses mysqli with prepared statements

### Frontend Architecture
- CSS custom properties for theming (`:root` variables in `api/style/main.css`)
- Dynamic theme switching via JavaScript in `api/index.php:915-980`
- GSAP for animations and ScrollTrigger for scroll-based effects
- jQuery for DOM manipulation and AJAX form submissions

### Admin System
- Simple session-based authentication using SHA-256 hash comparison
- Admin panel at `/admin/` shows statistics and manages newsletters
- Authentication check: `$_SESSION["password"] !== "cd266770485788344504f162552237244c3f0a5aae9527165f55dccc3d05353b"`

## Development Commands

### Local Development
```bash
# Install PHP dependencies
composer install

# Start local PHP development server (if testing locally)
php -S localhost:8000 -t api/
```

### Database Setup
The application expects a MySQL database named `greeniesnowie` with connection details in `api/config.php:3`:
- Host: localhost
- Username: root
- Password: se4%*ssprtl
- Database: greeniesnowie

Required tables:
- `mailing` (email, date)
- `sent-mail` (mfrom, context, date)

## Key Configuration Files

### `api/config.php`
- Database connection and global variables
- Custom SQL wrapper function for prepared statements
- Site configuration (`$sitename`, `$domain`, `$sitelink`)

### `vercel.json`
- Vercel deployment configuration
- PHP runtime specification
- Route handling for all PHP files and clean URLs

### `composer.json`
- Single dependency: PHPMailer for email functionality

## Content Management

### Seasonal Content Arrays
Located in `api/index.php:30-467`:
- `$pagecontent["greenie"]`: All Greenie-themed content
- `$pagecontent["snowie"]`: All Snowie-themed content
- `$accent[]`: CSS custom properties for each theme
- `$experiences[]`: Service gallery items

### Form Handling
- Contact forms: `api/actions/send-mail.php` (uses PHPMailer with SMTP)
- Newsletter: `api/actions/save-newsletter.php` (database storage only)
- Both use numeric response codes for error handling

### Asset Organization
```
api/assets/
├── greenie/           # Greenie theme assets
├── snowie/            # Snowie theme assets
├── logo/              # Shared logos and branding
├── icons/             # UI icons and badges
└── favicon/           # Favicon files
```

## Email Configuration
PHPMailer is configured in `api/actions/send-mail.php:26-43`:
- SMTP server: ssl://smtp.zoho.com:465
- Credentials are hardcoded (consider moving to environment variables)
- Sends to: contact@greeniesnowie.com

## Security Considerations
- The codebase contains hardcoded credentials that should be moved to environment variables
- Admin authentication uses a simple session-based approach
- Form validation includes regex patterns for names and phone numbers
- HTML entities are escaped for display