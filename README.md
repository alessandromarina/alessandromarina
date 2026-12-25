# Alessandro Marina

I write software at H&S Engineering in Piacenza and I am studying for an MSc in Computer Science and
Engineering at Politecnico di Milano. At work that is mostly C# and .NET on the back end with React
and TypeScript on the front. Outside work I play video games, study and write code, some of it open
source and some closed.

## Now

- Develop Gestanova, a modular ERP that is not tied to one industry, on a base I built with the
  project lead.
- Develop a DHL service that cleans data extracted by AI and turns it into receipts for customs.
- Work on TooLoL.gg and on its versions for Deadlock and Dota 2.
- Attend the MSc at Politecnico di Milano, where I also took my BSc in Computer Engineering.

## Stack

| Area       | Tools                                                                                                                    |
| ---------- | ------------------------------------------------------------------------------------------------------------------------ |
| Languages  | C#, Java, C, C++, TypeScript, JavaScript, Kotlin, Python, PHP, VHDL, VBScript, MIPS assembly, HTML, CSS                  |
| Frameworks | .NET Framework 4.5 to .NET 9, .NET MAUI, Xamarin, React, Next.js, Node.js, Express, Electron, Tailwind CSS               |
| Data       | SQL Server, PostgreSQL, MySQL, MariaDB, Redis, Entity Framework Core, Prisma, Amazon RDS, machine learning               |
| Tools      | Git, Docker, GitHub Actions (CI/CD), AWS, Cloudflare, Stripe, PowerShell, Batch, Figma, VirtualBox, VMware, WSL, AutoCAD |

## Experience

**Software Engineer, H&S Engineering** (Mar 2025 to present, part-time since Jun 2026)

- Started Gestanova from scratch with the project lead and built the base its modules sit on: C# on
  .NET, React and TypeScript with Next.js, PostgreSQL and MariaDB.
- Build its modules: inventory, map in Leaflet, contracts, permissions, data imports and types
  configurable for each plant.
- Keep large inventory trees fast by rendering only the visible rows, with [VirtualizedTree][tree].
- Deliver a new module in two weeks at most, on a shared base and with AI working under rules and
  guardrails.
- Integrate Hengair, the H&S line of IoT sensors, into Gestanova, and work on its web app.
- Maintain the EspoCRM (CRM and invoicing) and osTicket (support tickets) instances connected to
  Gestanova, both customised in PHP.
- Migrated more than ten applications between .NET versions, from .NET Framework 4.5 to .NET 9.
- Work on software that H&S delivers to clients such as DHL, Mediaset, Deutsche Bank, Conad and
  Vitalaire.
- Worked with Vologni on an immersive room, a system of projectors that shows a room in 2.5D inside a
  cube, and handled its hardware purchases.
- Take delivery and architecture decisions when the project lead is away.

**Software Engineering Intern, CGM Telemedicine** (Oct 2024 to Dec 2024)

- Moved a C# codebase of more than a hundred classes from database-first to code-first with Entity
  Framework Core.
- Finished that work, the whole internship plan, in a third of the time and took on two more
  projects.
- Rebuilt in .NET MAUI a Xamarin app that tracks gas cylinders and other items, with their shipping
  and status.
- Designed in Figma the UX of a medical-device platform, working with the Air Liquide team.

**Web Designer and Developer, Arcobaleno S.r.l.s.** (Jul 2024 to Oct 2024)

- Designed and built the company website alone in Nicepage, with a calendar managed from the admin
  area.
- Worked on site as system administrator when needed.

**Project team lead, number plate recognition, ISII G. Marconi** (Sep 2019 to Jun 2021)

- Led the five-person team that wrote the Python engine of an automatic number plate recognition
  system for gate access, one of five teams on the project.

Before that: IT consulting and systems administration for two businesses, an internship at AMADA Italia
and volunteering at Unione Parkinsoniani. Full history on [LinkedIn][linkedin].

## Projects

- **[memory-allocator][alloc]**. Header-only memory allocators for games, in C++17. A fixed-size pool
  and a per-frame arena work behind `std::pmr::memory_resource`.
- **[VirtualizedTree][tree]**. Headless virtualized tree for React, in TypeScript. One hook renders
  only the visible rows; five skins style it. Used in Gestanova for the inventory tree.
- **[Breadcrumb][crumb]**. Headless responsive breadcrumb for React, in TypeScript. One hook measures
  the trail and shortens it one step at a time; five skins style it. Used in Gestanova.
- **[TooLoL.gg][toolol.gg]**. Browser tools for League of Legends teams and players, in JavaScript.
  Tier lists, match preparation, a draft simulator and a map board are online, on a Node.js and
  PostgreSQL back end. Closed source.

## University work

My university projects are on [alessandromarinapolimi][academic], in Java, C and VHDL.

- **[Codex Naturalis][codex]**. Multiplayer board game, in Java. Two clients, TUI and GUI, share one
  model over a client-server protocol. Team of four, graded 30/30 cum laude.
- **[Bakery inventory simulator][bakery]**. Discrete-time simulator of an industrial bakery's
  inventory, in C. It runs within strict limits of 1.500 s and 14.0 MiB. Graded 30/30 cum laude.

## Spoken languages

Italian is my first language. My English is at full professional level: Cambridge First Certificate
B2 at 179/190, where C1 starts at 180, after a CLIL secondary track. I took a Japanese course at
Politecnico di Milano, up to roughly A2, and I know elementary Russian.

## Contact

- Email: AlessandroMarinaPode@gmail.com
- LinkedIn: [alessandro-marina][linkedin]

[academic]: https://github.com/alessandromarinapolimi
[linkedin]: https://www.linkedin.com/in/alessandro-marina
[alloc]: https://github.com/alessandromarina/memory-allocator
[tree]: https://github.com/alessandromarina/VirtualizedTree
[crumb]: https://github.com/alessandromarina/Breadcrumb
[toolol.gg]: https://toolol.gg/
[codex]: https://github.com/TeamIngSwPolimi/IS24_LB02
[bakery]: https://github.com/alessandromarinapolimi/PFAPI24_Marina_10797189
