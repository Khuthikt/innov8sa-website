# Innov8 SA — Business Website

Responsive multi-page business website I designed and built for **Innov8 SA**, a South African client, including a secure PHP contact form.

🔗 **Live site:** [innov8sa.co.za](https://www.innov8sa.co.za/)

<!-- Add a screenshot: docs/home.png -->

## What I built
- Multi-page responsive layout — Home, About, Services, Contact, Thank-you
- Contact form that emails enquiries via **PHPMailer** over SMTP
- **Rate limiting** on the form to block spam and repeat submissions
- Deployed and maintained on the client's cPanel hosting

## Tech
HTML5 · CSS3 · JavaScript · PHP 8 · PHPMailer (Composer)

## Structure
```
index.html, about.html, services.html, contact.html, thank-you.html
assets/      css, js, images
rate_limit/  per-visitor submission timestamps
```

## Run locally
1. Clone the repo into your web server folder (e.g. XAMPP `htdocs`).
2. `composer install` to pull PHPMailer.
3. Add your own SMTP settings in a config file kept out of Git.
4. Open `http://localhost/innov8sa-website`.

## Author
**Khuthadzo Netshiswinzhe** — Lead Software Engineer · [GitHub](https://github.com/Khuthikt)
