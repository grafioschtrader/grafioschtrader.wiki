## Community participation is needed
We need your experience with different configurations. We are not sure if an external SSD is even necessary for GT instance with only a few users. We really need your help, otherwise the recommendation offered here cannot be optimized.

## Prerequisite
For the Raspberry Pi with **8GB and 4GB memory**, the **64-bit Raspberry Pi OS** is recommended.
- GT needs a minimum of 2GB for execution and **4GB for deployment**. The Angular build needs 4GB of memory.
- Raspberry Pi OS based on Debian 12 or 13, or Ubuntu 22.04, 24.04 or 26.04

## Installation
On Raspberry Pi OS based on Debian 12 or 13 the [Linux installer](Installation-with-the-Linux-installer) is the
simplest way: it offers a swap file below 4000 MB RAM, downloads the prebuilt frontend below 3700 MB, and keeps
32-bit (`armhf`) systems on Node.js 22.

For the manual way, you can follow the installation of [Installation on Debian 12 to 13 and Ubuntu based Linux](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux) since [Raspberry Pi OS](//www.raspberrypi.org/software/) is based on Debian; current releases are based on Debian 12 "bookworm" or Debian 13 "trixie". The following command shows which Debian release your system is based on:
```
cat /etc/os-release
```
## Java 25 on 32-bit
Normally, a 32-bit operating system is installed on an SBC with 2GB. Distributions of Java for 32-bit systems are rare; Bellsoft Liberica provides a 32-bit arm JDK 25 (`linux-arm32-vfp-hflt`), see [Install Java](Install-Java). We have not tried a 64-bit operating system on a 2GB SBC. It is also possible that there is no 64-bit operating system for the SBC.

### Raspberry Pi Swap Size
Building GT may require 4GB of RAM. Therefore, it may be advisable to increase the swap size to the corresponding value beforehand. The settings are made in the `/etc/dphys-swapfile` file at the `CONF_SWAPSIZE` property. This modification was applied with respect to the Raspberry Pi OS 32-bit version and with models with 2GB and 4GB workspaces.
```
# Stop the swapping service:
sudo service dphys-swapfile stop
# Adjust properties depending of avialible memory
sudo nano /etc/dphys-swapfile
# Stop the swapping service:
sudo systemctl start dphys-swapfile
# Check if swapping is working as expected
free
```

#### Raspberry Pi 4GB
If Raspberry Pi 4GB is running on 64-Bit operating system, we recommend:
```
CONF_SWAPSIZE=4096
...
CONF_MAXSWAP=4096
```
These changes are made in the file `/etc/dphys-swapfile`.

### Raspberry Pi 4 and other Single Board Computer (SBC)
The following recommended configuration does not differ if it is a Raspberry Pi 4 or another single board computer (SBC). It is rather about the available RAM or the operation of an SSD. 

### SSD or Micro-SDXC
We have experience with an external SSD and micro SDXC memory card. Some of our portfolio goes over the period of 15 years and has over 2000 transactions. Many of them are of course pure account transactions. But the difference whether an SSD or Micro-SDXC is sometimes hardly noticeable, probably MariaDB optimizes the data accesses. In our opinion, the performance for a single client may be sufficient with a fast Micro-SDXC. In some configurations with an SSD on USB 3.0, the speed advantage is clearly perceptible. The speed becomes clearer with an NVMe. Some SBCs have this option.

#### SBC with SSD or NVMe
If we use an SSD, we configure it as follows: We use an external SSD to store at least the **MariaDB** database and perhaps **DocumentRoot** of Grafioschtrader. The SSD has an **ext4** filesystem. It is lite bit of work to achive this configuration, since you depend on different tutorials. 

### Adjustments depending on the available working memory
For computers with less than 4GB, we assume that GT is allowed to use most of the physically available memory. The following recommendations for the following configurations are based on this.

#### SBC with less 3.7GB RAM
With less than 3.7GB of memory, the frontend cannot be built. Therefore, this is downloaded and deployed by the script [gtupfrontend.sh](//github.com/grafioschtrader/grafioschtrader/blob/master/util/shellscripts/gtupfrontend.sh) from GitHub.

#### SBC with 2GB RAM
Attention! A 32-bit JDK 25 is available (Bellsoft Liberica), but a 2GB SBC remains very memory-constrained, so this configuration may still struggle to build and run GT.

#### MariaDB and Java heap by RAM
GT's MariaDB settings belong in their own file, `/etc/mysql/mariadb.conf.d/60-grafioschtrader.cnf`. Debian and Ubuntu manage `/etc/mysql/my.cnf` themselves (it is a link that reads every file in `mariadb.conf.d`), so a separate file survives package updates and shows at a glance what GT changed. The [Linux installer](Installation-with-the-Linux-installer) creates exactly this file with the values below when `BUFFER_POOL` is answered with `yes`; for a manual installation, create the same file yourself. The RAM limits are those of the installer.

| RAM | `innodb_buffer_pool_size` | `tmp_table_size` and `max_heap_table_size` | `innodb_lock_wait_timeout` | Java heap in `grafioschtrader.sh` |
|---|---|---|---|---|
| less than 3000 MB (2GB SBC) | `384M` | `128M` | `100` | `-Xms128m -Xmx896m` |
| 3000 MB to less than 6000 MB (4GB SBC) | `1G` | `256M` | `100` | `-Xms256m -Xmx1792m` |
| 6000 MB and more (8GB SBC and more) | `2G` | `256M` | `100` | `-Xms512m -Xmx2048m` |

Example for 8GB and more:
```
[mysqld]
innodb_buffer_pool_size=2G
tmp_table_size=256M
max_heap_table_size=256M
innodb_lock_wait_timeout=100
```
- `tmp_table_size` and `max_heap_table_size` are always set together: MariaDB keeps a temporary table in memory only up to the lower of the two values, so `tmp_table_size` alone has no effect while `max_heap_table_size` stays at its default of 16M.
- The query cache (`query_cache_size`) is deliberately not set. A value other than 0 switches it on at startup; it serializes every query through one lock and is generally advised against today.
- The installer lowers the Java heap by one row when heap and buffer pool together would exceed 60% of the RAM.

Restart MariaDB after creating or changing the file and check that the values are in effect:
```
sudo systemctl restart mariadb
sudo mariadb -e "SELECT @@innodb_buffer_pool_size, @@tmp_table_size, @@max_heap_table_size, @@innodb_lock_wait_timeout"
```
The sizes are shown in bytes, for example `2147483648` for `2G` and `268435456` for `256M`.

On MariaDB 11.5 and later (Raspberry Pi OS Trixie ships 11.8) GT up to and including 0.37.3 additionally needs the line `loose-character_set_collations=utf8mb3=utf8mb3_general_ci,utf8mb4=utf8mb4_general_ci` in the `[mysqld]` section, see [MariaDB 11.5 and later](Installation-on-Debian-12-to-13-and-Ubuntu-based-Linux#mariadb-115-and-later-debian-13-raspberry-pi-os-trixie).

An existing installation holds different settings: one made manually from an earlier version of this page has its lines, including `query_cache_size`, in `/etc/mysql/my.cnf`, and one made by an earlier Linux installer has only `innodb_buffer_pool_size` in `60-grafioschtrader.cnf`. Write the four values of your RAM row into `60-grafioschtrader.cnf`, remove GT's former lines from `my.cnf` so that each value is set in one place only, and restart MariaDB as shown.
