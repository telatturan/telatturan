<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-hero-light.svg" />
  <img alt="Telat Turan — Full-Stack Developer" src="./assets/profile-hero-dark.svg" width="100%" />
</picture>

<br /><br />

<a href="https://www.linkedin.com/in/telatturan/" target="_blank"><img src="./assets/btn-linkedin.svg" alt="LinkedIn: in/telatturan" height="36" /></a>
&nbsp;
<a href="mailto:telatturan@outlook.com.tr"><img src="./assets/btn-email.svg" alt="Email: telatturan@outlook.com.tr" height="36" /></a>
&nbsp;
<a href="https://instagram.com/tetucs" target="_blank"><img src="./assets/btn-instagram.svg" alt="Instagram: @tetucs" height="36" /></a>

<br />

<sub><b>EN / TR</b> &nbsp;·&nbsp; <a href="https://github.com/telatturan/telatturan/blob/main/README.tr.md">Sadece Türkçe oku (README.tr.md)</a></sub>

</div>

<br />

## About Me · Hakkımda

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>English</strong>
      <br /><br />
      Hey, I'm Telat. I come from a computer programming background and work as a full-stack developer.
      <br /><br />
      <strong>Laravel</strong> is what I know best and where I feel most at home. Most of my experience is with SaaS products, moving between PHP/Laravel, Node.js, Bun.js, PostgreSQL, MySQL, and Docker on the backend, and React, Next.js, Tailwind CSS, and Bootstrap on the frontend.
      <br /><br />
      Outside of work, I like building tools to solve things that bug me day to day. Lately I've been putting my spare time into <strong>Rift</strong>, a lightweight Windows dev environment I wrote in Rust and Tauri so I don't have to keep heavy Docker VMs running just for local work. Right now my repos are private, though I plan to open-source Rift once it feels ready.
    </td>
    <td width="50%" valign="top">
      <strong>Türkçe</strong>
      <br /><br />
      Selam, ben Telat. Bilgisayar programcılığı çıkışlıyım, aktif olarak full-stack geliştirme yapıyorum.
      <br /><br />
      En iyi bildiğim ve en rahat çalıştığım yer <strong>Laravel</strong>. Çoğunlukla SaaS yazılımlarında çalıştım; arka tarafta PHP/Laravel, Node.js, Bun.js, PostgreSQL, MySQL ve Docker, ön yüzde ise React, Next.js, Tailwind CSS ve Bootstrap ile uğraşıyorum.
      <br /><br />
      Günlük işin dışında kendi canımı sıkan geliştirme dertlerine çözüm yazmak hoşuma gidiyor. Şu sıralar Windows'ta yerel ortam için Docker'ın RAM yükünden kurtulmak adına kendi isteğimle yazdığım <strong>Rift</strong> (Rust + Tauri) üzerine çalışıyorum. Şimdilik herkese açık projem yok ama Rift olgunlaştığında açık kaynak paylaşmayı düşünüyorum.
    </td>
  </tr>
</table>

<br />

## What I Work With · Odak Alanlarım

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-focus-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-focus-light.svg" />
    <img alt="Laravel & PHP, React & Next.js, Rust & Tauri, PostgreSQL & Docker" src="./assets/profile-focus-dark.svg" width="100%" />
  </picture>
</div>

<br />

## <img src="./assets/rift-icon.png" alt="Rift" width="28" align="absmiddle" /> &nbsp;Side Project · Kişisel Projem — Rift

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-rift-v2-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/profile-rift-v2-light.svg" />
    <img alt="Rift v0.4.0 — Docker-free local dev environment for Windows" src="./assets/profile-rift-v2-dark.svg" width="100%" />
  </picture>
</div>

<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Why I built it</strong>
      <br /><br />
      Spinning up Docker Desktop on Windows just to run a few local Laravel or web projects eats gigabytes of RAM for no good reason. I wanted something fast and native like Laravel Herd, shaped around all the stacks I actually use, so I built <strong>Rift</strong> from scratch with Rust, Tauri v2, React 19, TypeScript, Tailwind v4, and SQLite.
      <ul>
        <li><strong>Low-RAM native core:</strong> Runs services directly with Tokio and Windows Job Objects, tracks CPU/RAM/network live, auto-stops idle projects, and tunes Vite to cut memory usage (e.g. excluding <code>vendor/</code> dropped Vite from 612 MB to 114 MB).</li>
        <li><strong>Built for Laravel daily work:</strong> PHP + OPcache + per-project Xdebug, automatic local HTTPS/WSS via Caddy (<code>*.localhost</code> with zero UAC or <code>*.test</code>), <code>queue:work</code> &amp; <code>schedule:work</code> controls, Reverb, Mailpit, and an inline atomic <code>.env</code> editor.</li>
        <li><strong>Web, mobile &amp; Android devices:</strong> Drag-and-drop onboarding for 8 project kinds (Laravel, PHP, Next.js, React, Node.js 20–26, Bun, Flutter, Expo) alongside MySQL (with port-3306 conflict detection), PostgreSQL, SQLite, Redis, and Meilisearch — plus wireless ADB pairing, 1-click APK deploy (release/debug), and <code>scrcpy</code> screen mirroring &amp; MP4 recording.</li>
        <li><strong>Security &amp; offline polish:</strong> SHA-256 verified official binaries, everything bound strictly to <code>127.0.0.1</code>, strict ADB input validation, 5 built-in themes with locally bundled fonts and strict CSP, plus CI checks (<code>cargo test</code>, strict <code>clippy</code>, <code>cargo audit</code>, <code>npm audit</code>).</li>
      </ul>
      <em>Currently in a private repo (v0.4.0). Planning to open-source it once it's in good shape.</em>
    </td>
    <td width="50%" valign="top">
      <strong>Neden yazdım?</strong>
      <br /><br />
      Windows'ta birkaç Laravel ya da web projesi çalıştırmak için Docker Desktop açmak gereksiz yere gigabaytlarca RAM tüketiyor. Kendi kullandığım tüm araçlara uyan, Laravel Herd tarzı hafif bir yerel ortam istediğim için <strong>Rift</strong>'i Rust, Tauri v2, React 19, TypeScript, Tailwind v4 ve SQLite ile sıfırdan yazdım.
      <ul>
        <li><strong>Az RAM harcayan yerel çekirdek:</strong> Servisleri Tokio ve Windows Job Objects ile doğrudan yönetiyor, CPU/RAM/ağ kullanımını canlı gösteriyor, boştaki projeleri kendi durduruyor ve Vite bellek optimizasyonuyla (<code>vendor/</code> izlemeyi keserek 612 MB'tan 114 MB'a) ciddi tasarruf sağlıyor.</li>
        <li><strong>Laravel için pratik akış:</strong> PHP + OPcache + proje bazlı Xdebug, Caddy ile otomatik yerel HTTPS/WSS (UAC gerektirmeyen <code>*.localhost</code> veya <code>*.test</code>), <code>queue:work</code> ve <code>schedule:work</code> yönetimi, Reverb, Mailpit ve uygulama içi atomik <code>.env</code> düzenleyici hazır geliyor.</li>
        <li><strong>Web, mobil ve Android cihaz yönetimi:</strong> 8 proje türü (Laravel, PHP, Next.js, React, çoklu Node.js 20–26, Bun, Flutter, Expo) ile MySQL (3306 port çakışma algılamalı), PostgreSQL, SQLite, Redis ve Meilisearch tek ekranda; ayrıca kablosuz ADB eşleştirme, tek tıkla release/debug APK kurulumu ve <code>scrcpy</code> ile canlı ekran yansıtma / MP4 kayıt desteği var.</li>
        <li><strong>Güvenlik ve arayüz detayı:</strong> Resmi indirmelerde SHA-256 doğrulaması, tüm servislerde <code>127.0.0.1</code> kısıtı, sıkı ADB girdi doğrulaması, 5 dahili tema, yerel çevrimdışı fontlar ve sıkı CSP; CI tarafında <code>cargo test</code>, <code>clippy</code>, <code>cargo audit</code> ve <code>npm audit</code>.</li>
      </ul>
      <em>Şu an özel depoda tutuyorum (v0.4.0), derleyip toparladığımda açık kaynak paylaşmak istiyorum.</em>
    </td>
  </tr>
</table>

<br />

## Day to Day · Genelde Nelerle Uğraşıyorum?

| Area / Alan | English | Türkçe |
| :--- | :--- | :--- |
| **SaaS & Backend** | Building SaaS apps with Laravel and PHP, writing APIs, handling queues and scheduled jobs, and keeping business logic clean. | Laravel ve PHP ile SaaS uygulamaları geliştirme, API yazımı, kuyruk ve zamanlayıcı işleri, kullanıcı ve yetki kurguları. |
| **Web Frontend** | Putting together responsive UIs with React, Next.js, TypeScript, Tailwind CSS, and Bootstrap, plus Node.js or Bun.js services when needed. | React, Next.js, TypeScript, Tailwind CSS ve Bootstrap ile arayüz geliştirme; gerektiğinde Node.js veya Bun.js servisleri. |
| **Data & Tooling** | Designing and tuning PostgreSQL and MySQL databases, setting up Docker environments, and tinkering with native Rust/Tauri tools like Rift. | PostgreSQL ve MySQL veritabanı işleri, Docker kurulumları ve Rift gibi günlük işi kolaylaştıran Rust/Tauri araçları. |

<br />

## Tech Stack · Kullandığım Teknolojiler

<div align="center">

**Backend & Core · Backend & Ana Stack**

![Laravel](https://img.shields.io/badge/Laravel_%E2%98%85_Main-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Bun](https://img.shields.io/badge/Bun.js-14151A?style=for-the-badge&logo=bun&logoColor=FBF0DF)
![Rust](https://img.shields.io/badge/Rust-CE422B?style=for-the-badge&logo=rust&logoColor=white)

**Frontend & UI · Ön Yüz**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

**Databases, Desktop & Ops · Veritabanı & Araçlar**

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

## Say Hi · İletişim

<div align="center">

<a href="https://www.linkedin.com/in/telatturan/" target="_blank"><img src="./assets/btn-linkedin.svg" alt="LinkedIn: in/telatturan" height="36" /></a>
&nbsp;
<a href="mailto:telatturan@outlook.com.tr"><img src="./assets/btn-email.svg" alt="Email: telatturan@outlook.com.tr" height="36" /></a>
&nbsp;
<a href="https://instagram.com/tetucs" target="_blank"><img src="./assets/btn-instagram.svg" alt="Instagram: @tetucs" height="36" /></a>

<br /><br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/profile-footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/profile-footer-light.svg" />
  <img alt="Feel free to reach out" src="./assets/profile-footer-dark.svg" width="100%" />
</picture>

</div>
