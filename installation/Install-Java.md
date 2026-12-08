## Install Java 25

Install Java from the package manager whenever it offers a usable JDK 25, because `apt upgrade` then delivers the Java security updates. A vendor archive is only needed where no such package exists. The Linux installer decides the same way.

Run the following commands as root to find out which case applies:

```sh
dpkg --print-architecture
apt update
apt-cache policy openjdk-25-jdk-headless
```

| Architecture | `apt-cache policy` shows | Install with |
|---|---|---|
| `amd64` or `arm64` | a `Candidate:` of version 25 | [APT](#with-apt) |
| `amd64` or `arm64` | no output, or `Candidate: (none)` | [vendor archive](#manual-installation-from-a-vendor-archive): Eclipse Temurin |
| `armhf` (32-bit ARM) | anything | [vendor archive](#manual-installation-from-a-vendor-archive): Liberica |

Debian 13 and Ubuntu 22.04, 24.04 and 26.04 offer the package. Debian 12 (Bookworm), including the Radxa ROCK 4C+ Bookworm image, does not. Rely on the output above rather than on the operating-system version.

**Never use the APT package on `armhf`, even though a candidate is listed.** Debian builds it there as the interpreter-only Zero VM. Maven and the backend run unusably slowly with it: its first TLS handshake takes about 30 seconds, so Maven Central drops the connection and the build fails.

### With APT

```sh
apt install openjdk-25-jdk-headless
java --version
javac --version
```

The headless package contains everything a server needs, including `javac`, and pulls in no desktop libraries. Its JDK directory is `/usr/lib/jvm/java-25-openjdk-amd64`, or `/usr/lib/jvm/java-25-openjdk-arm64` on `arm64`.

The package registers itself with `update-alternatives`. If `java --version` still reports another version, for example because a Java was already installed or the Maven package has pulled in another one, select Java 25 with `update-alternatives --config` as shown under [System-wide installation](#system-wide-installation), or configure it [only for the GT user](#java-only-for-gt-user).

### Manual installation from a vendor archive

Possible sources for Java 25 are:

- [Eclipse Temurin](https://adoptium.net/temurin/releases/?version=25)
- [Liberica JDK](https://bell-sw.com/pages/downloads/#jdk-25-lts)
- [Amazon Corretto 25](https://docs.aws.amazon.com/corretto/latest/corretto-25-ug/downloads-list.html)
- [Azul Zulu](https://www.azul.com/downloads/?package=jdk#zulu)
- [Microsoft Build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/download)
- [Oracle JDK](https://www.oracle.com/java/technologies/downloads/)

The following commands use the same vendors and directories as the Linux installer: **Eclipse Temurin 25.0.5+8** on `amd64` and `arm64`, and **Liberica JDK 25.0.5.0.3+5** on `armhf`, because Temurin ships no 32-bit ARM JDK. These were the current Java 25 releases on **2026-11-09**. Before a later installation, check the two download pages above for newer Java 25 updates.

Run **one** of the following blocks as root. Each one downloads the archive, stops at a checksum that does not match, and unpacks the JDK into a new, empty directory below `/opt`. The `+` of the version becomes `_` in the directory name so that the path can be used literally in scripts.

For x64 Linux (`amd64`):

```sh
wget https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5%2B8/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5_8.tar.gz
wget https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5%2B8/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5_8.tar.gz.sha256.txt
sha256sum -c OpenJDK25U-jdk_x64_linux_hotspot_25.0.5_8.tar.gz.sha256.txt && \
  mkdir /opt/jdk-25.0.5_8-temurin && \
  tar -xzf OpenJDK25U-jdk_x64_linux_hotspot_25.0.5_8.tar.gz \
    -C /opt/jdk-25.0.5_8-temurin --strip-components=1
/opt/jdk-25.0.5_8-temurin/bin/java --version
/opt/jdk-25.0.5_8-temurin/bin/javac --version
```

For ARM64 Linux (`arm64`), including the Radxa ROCK 4C+ and Raspberry Pi with a 64-bit operating system:

```sh
wget https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5%2B8/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5_8.tar.gz
wget https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5%2B8/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5_8.tar.gz.sha256.txt
sha256sum -c OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5_8.tar.gz.sha256.txt && \
  mkdir /opt/jdk-25.0.5_8-temurin && \
  tar -xzf OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5_8.tar.gz \
    -C /opt/jdk-25.0.5_8-temurin --strip-components=1
/opt/jdk-25.0.5_8-temurin/bin/java --version
/opt/jdk-25.0.5_8-temurin/bin/javac --version
```

For 32-bit ARM Linux (`armhf`). SHA-1 is the only checksum BellSoft publishes; for a newer release, take it from the BellSoft download page:

```sh
wget https://github.com/bell-sw/Liberica/releases/download/25.0.5.0.3+5/bellsoft-jdk25.0.5.0.3+5-linux-arm32-vfp-hflt.tar.gz
echo "c384ec099dc93df6a82e6a52f01636f282febc3f  bellsoft-jdk25.0.5.0.3+5-linux-arm32-vfp-hflt.tar.gz" | sha1sum -c && \
  mkdir /opt/jdk-25.0.5.0.3_5-liberica && \
  tar -xzf bellsoft-jdk25.0.5.0.3+5-linux-arm32-vfp-hflt.tar.gz \
    -C /opt/jdk-25.0.5.0.3_5-liberica --strip-components=1
/opt/jdk-25.0.5.0.3_5-liberica/bin/java --version
/opt/jdk-25.0.5.0.3_5-liberica/bin/javac --version
```

An archive installation is not updated by `apt upgrade`. Install future Java 25 security updates manually, or use the vendor's APT repository as described in its installation guide. For a manual update, unpack the new release into a new directory instead of mixing its files with the old one, then adapt the paths from the two sections below.

#### System-wide installation
The `update-alternatives` program is recommended for the system-wide installation of JDK 25. The APT package registers itself, so the `--install` commands below are only needed for a vendor archive.
If `update-alternatives` is not installed, it can be installed as follows:
```
apt-get install java-common
```

Now the `update-alternatives` is made aware of the Java that has just been installed. The example uses the Temurin directory; adjust it on `armhf`:
```
update-alternatives --install /usr/bin/java java /opt/jdk-25.0.5_8-temurin/bin/java 1
update-alternatives --install /usr/bin/javac javac /opt/jdk-25.0.5_8-temurin/bin/javac 1
```
The following command displays the installed Java's. The active Java is marked with an asterisk at the beginning of the line. The desired Java can now be selected.
```
update-alternatives --config java
update-alternatives --config javac
```
The following command can be used to check the active Java:
```
java --version
```
### Java only for GT user
Another version of Java may be required on the system and a system-wide Java 25 may not be configured. In such a case, Java 25 can only be configured for GT. Please note that Java 25 is required for building and running GT. 

The following steps can only be carried out once the `grafioschtrader` has been cloned from GitHub and the scripts have been copied to the home directory.

Create a script as user `grafioschtrader`, for example with the name `javaenv.sh` with the following content. Set `JAVA_HOME` to your JDK directory: the directory below `/opt` for a vendor archive as in this example, or `/usr/lib/jvm/java-25-openjdk-amd64` (`-arm64` on `arm64`) for the APT package.
```
export JAVA_HOME=/opt/jdk-25.0.5_8-temurin
export PATH=$JAVA_HOME/bin:$PATH
```
The file is made executable:
```
chmod u+x javaenv.sh
```
Accordingly, the call of `javaenv.sh` must now be supplemented in `.bashrc`. This script is executed automatically with the login or also with `su - grafioschtrader`. It can be called at the end of the file, edit `.bashrc` and add the following content:
```
. ./javaenv.sh
```
A service of `Systemd` calls the script `grafioschtrader.sh`, but `.bashrc` is not executed. We therefore add line 2 to `grafioschtrader.sh` as follows:
```
#!/bin/sh
. ~/javaenv.sh
export JASYPT_ENCRYPTOR_PASSWORD=.....
```

