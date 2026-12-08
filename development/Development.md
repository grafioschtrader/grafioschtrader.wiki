## Development
This page takes you from a fresh clone to a running GT on your own machine. Once that works,
continue with [Contributing](Contributing) for the workflow, and with the
[Architecture overview](Architecture-Overview) to find your way around the source.

Contributions are welcome, and that explicitly includes documentation, translations, new data feed
connectors and tests — see [Growing the test suite](Testing).

## Prerequisites
* [Java JDK 25](https://jdk.java.net/25/) — the Java Development Kit for the back end. GT moved from
  Java 21 to 25 with release 0.36.1, and the JVM that *runs* the application must be 25 as well.
* [Apache Maven](https://maven.apache.org/) 3.6 or newer — the build system for the back end.
* [Node.js with npm](https://nodejs.org/en/) — the build system for the front end. Supported:
  `^22.22.3`, `^24.15.0` or `>=26.0.0`. Angular 22 no longer runs on Node 20.
* [MariaDB](https://mariadb.org/) 10.3.30 or newer — all data is stored in a MariaDB server. Check
  an existing installation with `mysql -u root -p` and `SELECT VERSION();`.
* [HUGO](https://gohugo.io/) — only needed if you want to work on the help pages. These are a
  separate project, [gt-user-manual](https://github.com/grafioschtrader/gt-user-manual); the GT user
  interface links into the generated site.

## Database preparation
Only an empty database with a user is required, everything else is created by Flyway on the first
start of GT. Change at least **YOUR_DB_PASSWORD** in the statement below.

```
mysql -u root -p -e "CREATE DATABASE grafioschtrader; GRANT ALL PRIVILEGES ON grafioschtrader.* TO grafioschtrader@localhost IDENTIFIED BY 'YOUR_DB_PASSWORD'"
```

For running the tests you need two more databases, `grafioschtrader_t` and `grafiosch_t`. Their
creation is described under [Test databases](Testing#test-databases).

### Which database am I pointing at?
This is the most expensive mistake available in this project, so it is worth internalising early.
The back end selects its database through the Spring profile, and **the default is the productive
one**:

| Started with | Properties file | Database |
|---|---|---|
| no profile | `application.properties` | `grafioschtrader` — **your real data** |
| `production` | `application-production.properties` | `grafioschtrader` — **your real data** |
| `e2e` | `application-e2e.properties` | `grafioschtrader_t` |
| `test` (unit/integration tests) | `src/test/resources/application-test.properties` | `grafioschtrader_t` |
| `prod` (tests against real data) | `src/test/resources/application-prod.properties` | `grafioschtrader` — **your real data** |

Always pass the profile explicitly when you start a back end for development or testing, and check
the JDBC URL in the startup log before you do anything destructive. A Spring test class **without**
`@ActiveProfiles` bootstraps the schema and drops all tables. Details:
[Choosing the database profile](Testing-Grafioschtrader#choosing-the-database-profile-test-vs-prod).

## Repository layout
```
backend/            Maven multi-module workspace, see Architecture overview
frontend/           Angular application, plus the standalone grafiosch-host and the e2e suite
docker/             Docker deployment, images and installer
doc/                Working material, requirement drafts, design sources
specification/      Finalized concept specifications
gt-code-style/      Java formatter profile plus the IDE setup notes, see its README
scripts/            Node and Python helper scripts used during development
util/shellscripts/  Install and update scripts for a productive GT server
```

## First build
```
git clone https://github.com/grafioschtrader/grafioschtrader.git
cd grafioschtrader/backend
mvn clean install -DskipTests
```

> **Always use `-DskipTests`, never `-Dmaven.test.skip=true`**, also for a pure production build.
> `grafiosch-server-base` publishes its `src/test/java` as a test-jar — the shared integration test
> fixture in `grafiosch.test.rest` — and `grafioschtrader-server` and `grafiosch-test-integration`
> depend on it. `-Dmaven.test.skip=true` produces no test-jar while Maven still resolves the test
> classpath, so the build stops with
> `Could not find artifact grafioschtrader:grafiosch-server-base:jar:tests`. A machine that kept the
> jar in `~/.m2` from an earlier build does not show the error; a fresh host does.

Front end:
```
cd ../frontend
npm install
```

## Running GT locally
### Back end
The back end needs the Jasypt password for the encrypted properties before it starts:

```
# Windows
set JASYPT_ENCRYPTOR_PASSWORD=your_secret
# Linux / macOS
export JASYPT_ENCRYPTOR_PASSWORD=your_secret

cd backend
mvn package -DskipTests
java -jar grafioschtrader-server/target/grafioschtrader-server-0.36.5.jar
```

Ports: **8080** HTTP, **9090** AJP for a reverse proxy. The REST API is documented at
`http://localhost:8080/swagger-ui/index.html`, the raw OpenAPI document at
`http://localhost:8080/api-docs`.

To start against the test database instead, add `--spring.profiles.active=e2e` (or
`-Dspring-boot.run.profiles=e2e` when using `mvn spring-boot:run`).

Encrypting a new secret: put the plaintext into the property as `DEC(plaintext)` and run
`mvn jasypt:encrypt -Djasypt.encryptor.password="YOUR_SECRET"` in `backend`. Never commit a
plaintext secret, and prefer `application-production.properties`, which an update does not
overwrite.

### Front end
```
cd frontend
npm start          # http://localhost:4200, proxies /api to http://localhost:8080
```

The proxy configuration is in `proxy.conf.json`. Other useful scripts:

| Command | Purpose |
|---|---|
| `npm run build` | development build |
| `npm run buildprod` | production bundle with `--base-href /grafioschtrader/` |
| `npm run watch` | rebuild on change |
| `npm run format` | Prettier over the TypeScript, HTML and SCSS sources |
| `npm run format:check` | the same, reporting only — run this before committing |
| `npm test` | Vitest unit tests |
| `npm run start:grafiosch` | serves the standalone `grafiosch-host` on port 4201 against a back end on 8081 |

`grafiosch-host` is the front end of the reusable library layer alone. It talks to
`grafiosch-test-integration` and is used to verify that the library modules work without any GT
specific code. See the [Architecture overview](Architecture-Overview).

## IDEs and code formatting
The main contributor currently uses:
- **Back end**: [Spring Tools 4 for Eclipse](https://spring.io/tools)
- **Front end**: [IntelliJ IDEA Ultimate](https://www.jetbrains.com/idea/)

The reason for two different IDEs is that it is easier to tell the two components apart in the
Windows GUI when switching context. [Visual Studio Code](https://code.visualstudio.com/) is a fine
alternative for the front end.

Which IDE you use does not decide the formatting. `mvn spotless:apply` formats the Java sources and
`npm run format` the front end sources, both from definitions that live in the repository. Point your
IDE at the same definitions once and it will format on save:

- **Spring Tools / Eclipse** — Preferences → Java → Code Style → Formatter → *Import…*
  `gt-code-style/backend/eclipse/gt-java-formatting.xml`, then select the profile `gt`.
- **IntelliJ IDEA** — Settings → Languages & Frameworks → JavaScript → Prettier → *Automatic Prettier
  configuration*, with *On save* enabled. IDEA then formats through `frontend/.prettierrc.json`; no
  IDEA code style file is shared any more.

Java is 2-space indented with braces at end of line, TypeScript 2-space and single-quoted, and both
wrap at 120 characters. The full setup is in `gt-code-style/README.md`, the rules in the
[Coding guidelines](Coding-Guidelines).

If you work in Eclipse, run **Maven → Update Project** on `grafioschtrader-server` and
`grafiosch-test-integration` after the first build. Otherwise the Eclipse builder can write class
files containing "Unresolved compilation problems" into `target/test-classes`, which Maven then
executes — this surfaces as a confusing `NoClassDefFoundError` during test discovery. A
`mvn clean test` clears it.

## Development under Windows
For development under Windows the installation of
[XAMPP](https://www.apachefriends.org/de/index.html) is convenient. Of its components usually only
MariaDB and phpMyAdmin are used.

## Development under Linux
If you want to install phpMyAdmin on Linux, see
"[Install phpMyAdmin on Debian 12](https://kifarunix.com/install-phpmyadmin-on-debian-12/)".

## Build deployment artefacts
How the deployment works depends on the target system.
1. Install the required software on the target — see the [installation section](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux).
2. [Build and run the back end](https://github.com/grafioschtrader/grafioschtrader/blob/master/backend/README.md)
3. [Build and run the front end](https://github.com/grafioschtrader/grafioschtrader/blob/master/frontend/README.md)

A [Docker deployment](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md)
is available as well. What the CI builds and what a release consists of is described under
[Build and release](Build-and-Release).

## Where to go next
- [Contributing](Contributing) — issues, branches, commits, pull requests
- [Architecture overview](Architecture-Overview) — modules and the reasoning behind them
- [Coding guidelines](Coding-Guidelines) — house style and the rules that guard tests enforce
- [Testing](Testing) — how to run and write tests
- [AI-assisted development](AI-Assisted-Development) — if you work with Claude Code, Codex or similar
