## Preface
Grafioschtrader (GT) is a multi-tenant portfolio management application. This wiki covers the
**installation**, **operation** and **development** of GT and its software components.

It does **not** explain how to use the application. That is what the user manual is for:
[English](https://grafioschtrader.github.io/gt-user-manual/en/intro/) ·
[German](https://grafioschtrader.github.io/gt-user-manual/de/intro/).

The wiki is divided into three sections. Use the sidebar, or start here:

## [Installation](Installation-with-the-Linux-installer)
How to get a GT server running. There are three ways, and it is worth knowing about them before you
start. Since this is a client/server application, Linux is an excellent operating system for the
purpose.

**With the Linux installer — recommended.** One script sets up everything on a fresh Debian 12/13 or
Ubuntu 24.04/26.04 host: toolchains, MariaDB, the build, the service, the web server for the local network,
optionally a domain with TLS, and the mail check. It asks in dialogs, shows the plan before it changes
anything and can be resumed:
→ **[Installation with the Linux installer](Installation-with-the-Linux-installer)**

**With Docker.** Run the database, backend and HTTPS web server in containers. The installer supports
local HTTP and DuckDNS with an explicit choice of IPv4/NAT, IPv6 only or both. One script updates it to a new
release, another removes it while keeping its data by default:
→ **[Grafioschtrader with Docker](Grafioschtrader-with-Docker)**

**Manually from source with the shell scripts.** More steps, but full control over every component, and the
way for systems the installer does not support:

- [Installation on Debian 12 to 13 and Ubuntu based Linux](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) — the main walkthrough
- [Installation on Raspberry Pi 4 or 5](Installation-on-Raspberry-Pi-4-or-5) — memory, swap and storage specifics
- [Experience with other single board computers](Installation-on-single-board-computer) — hardware recommendations
- [Installation with an AI agent](Installation-with-an-AI-agent) — the manual way carried out by an agent: a prompt to
  copy makes it ask the right questions and show its plan first

Single components, referenced from the walkthrough:
[Java](Install-Java) ·
[Apache Maven](Installing-the-Latest-Release-of-Apache-Maven) ·
[Dynamic DNS (DuckDNS)](Dynamic-DNS-with-DuckDNS) ·
[Apache2](Install-and-Configure-Apache2) ·
[nginx](Install-and-Configure-nginx)

### Why not Windows or macOS in production?
Although the current main developer develops GT under Windows, productive operation is primarily
intended for Linux systems. Why?
- There are no license fees for Linux.
- A GT server is designed for 24/7 continuous operation, and with appropriate single-board computers
  cost-effective operation is possible.
- Just as the desktop is dominated by Windows and macOS, so is Linux dominant as a web server on the
  internet.

## [Operations](Updating-GT)
Running an installed instance.

- [Updating GT](Updating-GT) — the `./gtupdate.sh` update cycle, database migration with
  [Flyway](https://flywaydb.org/), and changes to `application.properties`. A Docker installation is updated
  with `./update.sh`, see [Grafioschtrader with Docker](Grafioschtrader-with-Docker#update)
- [Problem solving](Problem-solving) — SSL/PKIX certificate failures in data feed connectors, and
  GTNet machine-to-machine connection problems

## [Development](Development)
Everything needed to build GT from source and contribute changes.

- [Getting started](Development) — prerequisites, database preparation, first build, IDEs
- [Contributing](Contributing) — issues, branches, commit messages, pull requests
- [Architecture overview](Architecture-Overview) — the Maven modules, the Angular modules, and how they fit together
- [Coding guidelines](Coding-Guidelines) — house style, plus the [backend](Backend-Guidelines) and [frontend](Frontend-Guidelines) rules
- [Testing](Testing) — the two test stacks, Vitest, and how to turn UI-entered data into a fixture and a test.
  Per stack: [application](Testing-Grafioschtrader) (`grafioschtrader_t`) ·
  [library](Testing-Grafiosch) (`grafiosch_t`)
- [Database migrations](Database-Migrations) — Flyway conventions and the idempotency requirement
- [Internationalization](Internationalization) — every user interface text lives in the backend
- [AI-assisted development](AI-Assisted-Development) — using Claude Code, Codex and similar agents on this repository
- [Build and release](Build-and-Release) — CI workflows, version numbering, release artefacts
