# Hi, I'm Jeshua Abraham Pérez Díaz 👋

**Software developer** focused on **desktop applications, web apps and systems programming**. I like taking a
project all the way: a clean architecture, automated tests, CI, documentation, and an installer or
release that real users can download.

🎓 Multiplatform Software Development student at **Universidad Tecnológica El Retoño** (Aguascalientes, Mexico)
💼 Open to internships and junior developer roles
🌐 Spanish (native) · English (C1 - Cambridge) · Japanese (N5 - JLPT)

---

## 🚀 Featured projects

### [VNRevival](https://github.com/Yamato6/VNRevival): a new engine for old visual novels
`Rust` `SDL2` `Reverse engineering` `Game engine` `Astro`

Plays visual novels made for Windows 98-era systems on **Windows, macOS and Linux**, from the user's own copy, much as
ScummVM does for adventure games ([website](https://yamato6.github.io/VNRevival-web/) ·
[download](https://github.com/Yamato6/VNRevival/releases/latest)):
- **5 original engines reimplemented** from their bytecode, with 5 games playable from start to finish.
- One interface for every game: library, save anywhere, voiced message history, auto mode, CG gallery and music room.
- Translations install as mods, without changing any of the game's files. Interface in English, Spanish and Japanese.
- **340+ automated tests**, CI on the three systems, and packages for each one on every release.
- Its [website](https://github.com/Yamato6/VNRevival-web) (Astro, GitHub Pages) builds the manual and format notes
  straight from the project repositories.

### [AstroPlanner Pro](https://github.com/Yamato6/AstroPlanner-Pro): astrophotography planner
`C#` `.NET 10` `WPF` `TypeScript` `React` `three.js` `SQLite`

A Windows app that answers *what can I photograph tonight, when, and with which gear*:
- An **explainable feasibility score** per target, from light pollution, moonlight, weather, framing and signal-to-noise.
- A **live 3D sky** (three.js in WebView2) with 83,000 stars, driven by the same C# astronomy core as the tables.
- 13,000+ deep-sky objects, comets, asteroids and satellites, searchable in milliseconds.
- Astronomy algorithms implemented from scratch, including SGP4, and checked against JPL Horizons and published
  reference values.
- **Clean Architecture** with MVVM, **850+ automated tests** in C# and TypeScript, CI, and an installer.
- In progress: v3, a planetarium-style interface in React.

Successor of [AstroPlanner](https://github.com/Yamato6/AstroPlanner), my observation planner for Windows.

### [BISUNI](https://github.com/Yamato6/BISUNI-v2): university management system
`Java 21` `JavaFX` `Next.js` `TypeScript` `PostgreSQL` `Flyway` `Drizzle`

A complete school management system with two apps over one PostgreSQL database:
- **Desktop app** (JavaFX) for staff and teachers: admissions, academic periods, groups, conflict-free
  timetables, grades and grade closing, attendance, announcements, and an audit log.
- **Web portal** (Next.js) for students and applicants: grades, transcript with credit progress, timetable,
  attendance, and PDF certificates.
- Business rules enforced **in the database** (constraints and triggers), bcrypt passwords, and an audit trail
  filled automatically by triggers.
- **200+ automated tests** against a real (embedded) PostgreSQL, including an end-to-end flow across both apps,
  plus GitHub Actions CI and a packaged Windows release (jpackage).

Rewrite of my original school project (MySQL, Swing, PHP).

### [VNTools-rs](https://github.com/Yamato6/VNTools-rs) and [VNTools](https://github.com/Yamato6/VNTools): reverse-engineering toolkits for visual novels
`Rust` `Python` `Binary formats` `Video codecs` `Fuzzing`

Tools to extract, inspect, edit and repack the assets of Japanese visual novels for fan translations:
- **VNTools-rs** (Rust): one library crate per engine, a single `vntools` command, and the data layer of VNRevival. It
  covers 5 engines, with script disassemblers, PO translation files and documented formats.
- Video decoders for **Intel Indeo 5 and MPEG-1** written in Rust, 240+ tests, and fuzz targets for the readers.
- **VNTools** (Python): **9 more engines** (FVP, CatSystem2, KiriKiri, SiglusEngine, BGI, NeXAS, AdvHD, Yeti and FS), each
  with a GUI and a CLI, built into standalone `.exe` files. Script rebuilds relocate every jump and pointer, so
  translated lines can be longer than the original.

---

## 🛠️ Tech stack

**Languages**
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)

**Frontend and web**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Desktop**
![JavaFX](https://img.shields.io/badge/JavaFX-4A7C59?style=flat-square&logo=openjdk&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_%2F_WPF-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SDL2](https://img.shields.io/badge/SDL2-1B3A57?style=flat-square&logo=sdl&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)

**Databases**
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

**Tools and practices**
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Cargo](https://img.shields.io/badge/Cargo-000000?style=flat-square&logo=rust&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)

Automated testing · CI/CD · relational modeling and migrations · Clean Architecture / MVVM · reverse engineering · packaging and releases

---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Jeshua_Pérez-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jeshua-abraham-perez-diaz-1b59bb412/)
[![Email](https://img.shields.io/badge/Email-jeshuaabrahamd%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:jeshuaabrahamd@gmail.com)
