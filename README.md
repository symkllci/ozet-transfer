# Özet Transfer

Bilingual website for GO OZET GROUP, a VIP transfer company based in Ankara and Bodrum, Türkiye. Visitors browse the services and the fleet, fill in a short form and ask for a price on WhatsApp.

**Live site: [ozetgroup.com](https://www.ozetgroup.com)**

![Home page with the quick booking form](home.png)

> This repository presents the project. The site belongs to a client, so the source code is private.

## The goal

The company needed an online showcase and a fast way for customers to ask for a quote. Instead of a long contact form, the site turns the trip details into a ready WhatsApp message.

## What it includes

- **Quick booking form:** pickup, destination, date, time and passenger count become a WhatsApp message
- **Address suggestions:** locations are completed while typing, using the open source Photon service
- **Two languages:** Turkish and English pages
- **WhatsApp support window:** quick messages for prices, bookings and airport transfers
- **Service and fleet pages:** airport, intercity, corporate and wedding transfers, with the vehicles available
- **Responsive layout:** works on phones, tablets and desktops

## Screenshots

| Services | Fleet |
|---|---|
| ![Services page](services.png) | ![Fleet page](fleet.png) |

| About |
|---|
| ![About page](about.png) |

## Built with

| Area | Technology |
|---|---|
| Backend | ASP.NET Core MVC, C# |
| Frontend | Razor, HTML, CSS, JavaScript, Bootstrap, jQuery |
| Address search | Photon API |
| Hosting | Windows hosting, Plesk, Let's Encrypt |

## How it works

```
Booking form → address suggestions (Photon) → ready message → WhatsApp
```

## Problems I solved

- **Bootstrap loaded twice:** I removed the duplicate so pages download less code.
- **Slow first image:** The main image is now WebP and loads first, while images further down wait until they are needed.

## Results

Measured with Google PageSpeed Insights on 26 December 2026. Scores can change over time.

| Category | Mobile | Desktop |
|---|---|---|
| Performance | 95 | 100 |
| Accessibility | 95 | 95 |
| Best practices | 100 | 100 |
| SEO | 100 | 100 |

## Author

Developed by **Şeyma Kelleci**. The design started from a free Bootstrap template that I customized for the company.

[Portfolio](https://seymakelleci.com) · [LinkedIn](https://www.linkedin.com/in/%C5%9Feyma-k-411530249) · [GitHub](https://github.com/symkllci)

## License and notes

This is a commercial project made for GO OZET GROUP. The source code, client information and server configuration are private and not shared here. The brand name, logo and images belong to the company.
