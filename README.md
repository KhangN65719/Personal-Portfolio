# Khang Nguyen | Personal Portfolio

[Portfolio](https://khangn65719.github.io/Personal-Portfolio/Index.html) · [Résumé](pdf/resume.pdf) · [LinkedIn](https://www.linkedin.com/in/khangn445) · [GitHub](https://github.com/KhangN65719) · [Email](mailto:KhangN44345@gmail.com)

I’m pursuing a B.S. in Computer Science at the University of Illinois Chicago and expect to graduate in May 2027. I transferred from Nashville State Community College and am looking for backend and systems software engineering roles.

## Featured projects

### Event-Driven HTTP Server
*C · Linux · TCP sockets · epoll*

I built an HTTP/1.1 server in C that handles multiple TCP connections on one thread using Linux epoll. It serves files through a fixed 1 KiB buffer and exposes five endpoints, including `/stats` for request counts, errors and bytes sent.

### [ScholarChain](https://github.com/KhangN65719/ScholarChain) | AI-Driven Course Project
*Scala 3 · AWS · Terraform · Spark · Claude Code*

I directed AI agents that wrote and tested a Scala service for exploring research collaborations. I reviewed the results, approved changes and deployed the service on Amazon ECS with Terraform. I loaded 32,225 vertices and 135,788 edges into Amazon Neptune and ran a 7,428-request load test with up to 48 concurrent clients.

### [Hospital Database System](https://github.com/KhangN65719/Hospital-Database-System)
*MySQL · SQL · Views · Triggers*

I designed a 16-table MySQL database for patient care and billing. Three views report on treatment, staff workloads and balances. The billing view totals charges and payments separately to avoid double-counting. Three triggers reject invalid discharge dates, nonpositive charges and overpayments.

### Homelab
*Debian Linux · Docker Compose · Tailscale · mergerfs*

I run 15+ containers on a Debian server with Docker Compose. I monitor uptime, resource use and drive health, manage remote access with SSH keys and Tailscale, and automate transfers from SSD staging to a 4 TB hard drive using a shared storage path.

## Technical skills

- **Languages** — Go (Golang), Java, C, C++, Python, SQL, Bash
- **Backend and data** — REST APIs, HTTP, TCP/IP, JSON, MySQL, SQLite
- **Infrastructure** — Linux, Docker, Docker Compose, AWS (ECS, SQS, Neptune), Terraform, Railway
- **Tools and testing** — Git, GitHub, Maven, JUnit, Google Test, load testing
