<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-hero-light.svg" />
  <img alt="Telat Turan — Full-Stack Developer" src="./assets/profile-hero-dark.svg" width="100%" />
</picture>

<br /><br />

<a href="https://www.linkedin.com/in/telatturan/" target="_blank"><img src="./assets/btn-linkedin.svg" alt="LinkedIn: in/telatturan" height="36" /></a>
&nbsp;
<a href="mailto:telatturan@outlook.com.tr"><img src="./assets/btn-email.svg" alt="E-posta: telatturan@outlook.com.tr" height="36" /></a>
&nbsp;
<a href="https://instagram.com/tetucs" target="_blank"><img src="./assets/btn-instagram.svg" alt="Instagram: @tetucs" height="36" /></a>

<br />

<sub><b>Türkçe</b> &nbsp;·&nbsp; <a href="https://github.com/telatturan">Çift dilli ana profile dön (EN / TR)</a></sub>

</div>

<br />

## Hakkımda

Selam, ben Telat. Bilgisayar programcılığı çıkışlıyım, aktif olarak full-stack geliştirme yapıyorum.

En iyi bildiğim ve en rahat çalıştığım yer **Laravel**. Çoğunlukla SaaS yazılımlarında çalıştım; arka tarafta PHP/Laravel, Node.js, Bun.js, PostgreSQL, MySQL ve Docker, ön yüzde ise React, Next.js, Tailwind CSS ve Bootstrap ile uğraşıyorum.

Günlük işin dışında kendi canımı sıkan geliştirme dertlerine çözüm yazmak hoşuma gidiyor. Şu sıralar Windows'ta yerel ortam için Docker'ın RAM yükünden kurtulmak adına kendi isteğimle yazdığım **Rift** (Rust + Tauri) üzerine çalışıyorum. Şimdilik herkese açık projem yok ama Rift olgunlaştığında açık kaynak paylaşmayı düşünüyorum.

<br />

## Odak Alanlarım

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-focus-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-focus-light.svg" />
    <img alt="Laravel & PHP, React & Next.js, Rust & Tauri, PostgreSQL & Docker" src="./assets/profile-focus-dark.svg" width="100%" />
  </picture>
</div>

<br />

## <img src="./assets/rift-icon.png" alt="Rift" width="28" align="absmiddle" /> &nbsp;Kişisel Projem — Rift

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-rift-v2-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-rift-v2-light.svg" />
    <img alt="Rift v0.4.0 — Docker'sız yerel geliştirme yöneticisi" src="./assets/profile-rift-v2-dark.svg" width="100%" />
  </picture>
</div>

<br />

Windows'ta birkaç Laravel ya da web projesi çalıştırmak için Docker Desktop açmak gereksiz yere gigabaytlarca RAM tüketiyor. Kendi kullandığım tüm araçlara uyan, Laravel Herd tarzı hafif bir yerel ortam istediğim için **Rift**'i Rust, Tauri v2, React 19, TypeScript, Tailwind v4 ve SQLite ile sıfırdan yazdım.

- **Az RAM harcayan yerel çekirdek:** Servisleri Tokio ve Windows Job Objects ile doğrudan yönetiyor, CPU/RAM/ağ kullanımını canlı gösteriyor, boştaki projeleri kendi durduruyor ve Vite bellek optimizasyonuyla (`vendor/` izlemeyi keserek 612 MB'tan 114 MB'a) ciddi tasarruf sağlıyor.
- **Laravel için pratik akış:** PHP + OPcache + proje bazlı Xdebug, Caddy ile otomatik yerel HTTPS/WSS (UAC gerektirmeyen `*.localhost` veya `*.test`), `queue:work` ve `schedule:work` yönetimi, Reverb, Mailpit ve uygulama içi atomik `.env` düzenleyici hazır geliyor.
- **Web, mobil ve Android cihaz yönetimi:** 8 proje türü (Laravel, PHP, Next.js, React, çoklu Node.js 20–26, Bun, Flutter, Expo) ile MySQL (3306 port çakışma algılamalı), PostgreSQL, SQLite, Redis ve Meilisearch tek ekranda; ayrıca kablosuz ADB eşleştirme, tek tıkla release/debug APK kurulumu ve `scrcpy` ile canlı ekran yansıtma / MP4 kayıt desteği var.
- **Güvenlik ve arayüz detayı:** Resmi indirmelerde SHA-256 doğrulaması, tüm servislerde `127.0.0.1` kısıtı, sıkı ADB girdi doğrulaması, 5 dahili tema, yerel çevrimdışı fontlar ve sıkı CSP; CI tarafında `cargo test`, `clippy`, `cargo audit` ve `npm audit`.

> *Şu an özel depoda tutuyorum (v0.4.0), derleyip toparladığımda açık kaynak paylaşmak istiyorum.*

<br />

## Genelde Nelerle Uğraşıyorum?

| Alan | Neler yapıyorum? |
| :--- | :--- |
| **SaaS & Backend** | Laravel ve PHP ile SaaS uygulamaları geliştirme, API yazımı, kuyruk ve zamanlayıcı işleri, kullanıcı ve yetki kurguları. |
| **Web Ön Yüz** | React, Next.js, TypeScript, Tailwind CSS ve Bootstrap ile arayüz geliştirme; gerektiğinde Node.js veya Bun.js servisleri. |
| **Veri & Araçlar** | PostgreSQL ve MySQL veritabanı işleri, Docker kurulumları ve Rift gibi günlük işi kolaylaştıran Rust/Tauri araçları. |

<br />

## Kullandığım Teknolojiler

<div align="center">

**Backend & Ana Stack**

![Laravel](https://img.shields.io/badge/Laravel_%E2%98%85_Ana_Stack-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Bun](https://img.shields.io/badge/Bun.js-14151A?style=for-the-badge&logo=bun&logoColor=FBF0DF)
![Rust](https://img.shields.io/badge/Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)

**Ön Yüz**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

**Veritabanı & Araçlar**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_v2-24C8D8?style=for-the-badge&logo=tauri&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

<br />

## İletişim

<div align="center">

<a href="https://www.linkedin.com/in/telatturan/" target="_blank"><img src="./assets/btn-linkedin.svg" alt="LinkedIn: in/telatturan" height="36" /></a>
&nbsp;
<a href="mailto:telatturan@outlook.com.tr"><img src="./assets/btn-email.svg" alt="E-posta: telatturan@outlook.com.tr" height="36" /></a>
&nbsp;
<a href="https://instagram.com/tetucs" target="_blank"><img src="./assets/btn-instagram.svg" alt="Instagram: @tetucs" height="36" /></a>

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-footer-light.svg" />
  <img alt="Bir fikrin ya da sorun varsa yazabilirsin" src="./assets/profile-footer-dark.svg" width="100%" />
</picture>

</div>
