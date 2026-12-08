## Build and release
What the continuous integration does, how versions are numbered, and what a release consists of.

## Version numbering
A release number has the form `major.minor.patch[.revision]`.

- When only the **revision** changes — `0.36.3` → `0.36.3.1` — the release contains **no** Flyway
  database migration and only carries source changes.
- Every other release **does** update the database.

Unless otherwise described, GT only gets a new version when the new features require a database
update. The goal is that `master` always contains the most reliable and feature-rich source.

This is why a pull request has to state whether it contains a migration — it decides which digit
moves. See [Contributing](Contributing) and [Database migrations](Database-Migrations).

## Continuous integration
Three GitHub Actions workflows in `.github/workflows/`:

| Workflow | Trigger | What it does |
|---|---|---|
| `angular.yml` | push touching `frontend/**`, or manual on master | Builds the production bundle with Node 22.22.3 — installing with `npm ci` from the committed `frontend/package-lock.json` — packs it as `latest.tar.gz` and uploads it to the GitHub release tagged "Latest". This tarball is what `gtupdate.sh` pulls, so the front end is not built on the target machine. |
| `javadoc.yml` | push to `master` touching `backend/**`, or manual | Generates the aggregated Javadoc and deploys it to GitHub Pages. |
| `docker.yml` | a **published release**, or manual | Builds and pushes the Docker images to GHCR. Publishing a release is the single trigger — reacting to the tag push as well would start a second concurrent run pushing identical tags. |

**What CI does not do:** backend tests, Vitest and Playwright are **not** wired into GitHub Actions.
They run locally only. That makes the pre-pull-request checklist in [Contributing](Contributing) the
actual quality gate, and wiring the test suites into CI an open follow-up — see
[Testing](Testing#continuous-integration).

## Local builds
```
cd backend
mvn clean install -DskipTests          # never -Dmaven.test.skip=true, it breaks the build
mvn package -DskipTests                # production build, produces the runnable jar

cd ../frontend
npm run buildprod                      # bundle with --base-href /grafioschtrader/
```

Details and the test-jar pitfall behind the flag choice: [Development](Development#first-build).

Javadoc for all modules: `mvn -B javadoc:aggregate`.

## Release artefacts
- **Back end**: `grafioschtrader-server/target/grafioschtrader-server-X.Y.Z.jar`, run with
  `JASYPT_ENCRYPTOR_PASSWORD` set. On an installed server it sits in the home directory of the user
  `grafioschtrader` and is rebuilt by `./gtupbackend.sh` after a property change.
- **Front end**: `latest.tar.gz` on the "Latest" GitHub release, unpacked into the document root.
- **Docker images**: on GHCR, see the
  [Docker README](https://github.com/grafioschtrader/grafioschtrader/blob/master/docker/README.md).
  Newly published packages need their visibility set to public by hand.
- **Install and update scripts**:
  [`util/shellscripts/`](https://github.com/grafioschtrader/grafioschtrader/tree/master/util/shellscripts),
  which is what the [installation](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) and
  [update](Updating-GT) procedures use.

## Generated sources
`db/migration/gt_ddl.sql` and the generated test migrations are produced by a release preparation
step, not written by hand. Never edit them; see [Database migrations](Database-Migrations).
