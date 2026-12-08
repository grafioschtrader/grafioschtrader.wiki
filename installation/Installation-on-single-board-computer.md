## Installation on other non Raspi single board computers (SBC)
There are of course other single board computers besides the Raspberry Pi. Here are some experiences regarding the installation on other single board computers. We would be interested to hear about GT users experience with the various single board computers. Occasionally we try installing GT on different single-board computers. We want to make sure that GT can also be installed and updated on inexpensive devices. The **power consumption** of the devices and the **performance of GT** are two important criteria.

Often the operating systems of these SBCs are based on Debian or Ubuntu, so the installation should be possible on SBCs with a minimum of 4GB memory, although we recommend 8GB. Possibly the Linux distributions of the SBC manufacturers are not always up to date. This can complicate the installation of GT. 

### Recommendation for SBC
The following recommendation is made solely with respect to GT. That means we ignore the functionality and software support for GPIO and the playback capability of UHD, 4K or 8K videos. We evaluate the installation of GT and its stable execution over the long period of time. We run SCB with a local network and the Internet. This means that we need two Ethernet connections. Often this is a wired local network and the Internet via WiFi. 

#### Mid 2023
The [Orange Pi 5 Plus](//www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5-plus.html) probably has the best price/performance ratio and with the two 2.5GB Ethernet ports, some configurations can do without a WiFi.

### Compare the CPU performance
The [Geekbench Browser](//browser.geekbench.com/) can be considered for the CPU performance comparison.

### Which operating system
All of these SBCs listed here have a Debian, Ubuntu or both under their official Linux distributions. We prefer the server version of an operating system. If both Debian and Ubuntu are offered, we choose the newer or better supported Linux distribution by the SBC vendor. 

### Where to install the database
Many of the SBCs only have support for microSD, such as the Raspberry Pi 4, so installing an external SSD may increase performance significantly. If an SSD is available via USB 3.0, we recommend installing the database of MariaDB on this external device. A significant speed gain can be achieved with an SBC that has NVMe.

### Add SSD or NVMe to Linux
For connecting an SSD or NVMe, the tutorial "[How To Partition and Format Storage Devices in Linux](https://www.digitalocean.com/community/tutorials/how-to-partition-and-format-storage-devices-in-linux)" can be helpful.

### Asus Tinker Board Series
ASUS offers the "[ASUS TINKER BOARD SERIES](//tinker-board.asus.com/series.html)" with different performances. Unfortunately, the development of the Tinker Board Debian OS lags behind the main distribution of Debian Distribution. Which can complicate the installation of GT unnecessarily.

#### Asus Tinker Board 32-Bit
The Rockchip 3288 of the [Asus Tinker Board](//www.asus.com/networking-iot-servers/aiot-industrial-solutions/tinker-series/tinker-board/) is certainly 20 percent or more slower than the Raspberry Pi 4B according to [Geekbench](//browser.geekbench.com/search?q=ASUS+Tinker+Board+%28S%29). It also does not have USB 3.0 ports.
...
 
### ODROID by HardKernel
[ODROID-XU4, ODROID-C4 and ODROID-N2Plus](//wiki.odroid.com/start) are interesting single board computers for GT. Unfortunately, their offer does not include an SBC with 8GB or more of RAM so far.


#### ODROID-XU4
The Samsung Exynos5422-based Odroid-XU4 is certainly 20 percent slower than the Raspberry Pi 4B. Fortunately, it has 2 x USB 3.0. The temperature-controlled fan can get quite loud for a short time.

In 2023, we installed GT based on **Ubuntu Mate 22.04** on an [ODROID-XU4](https://wiki.odroid.com/odroid-xu4/odroid-xu4). We noticed a few issues, the majority of which are related to the OS:
- With `hostnamectl set-hostname YOUR_HOST_NAME` the hostname should be set. Of course you can keep the existing one.
- UTF-8 was not the code page. This was set on our device with the command `locale-gen en_US.UTF-8`.
- The time zone is set via the Mate user interface.
The Ubuntu 22.04 is also available as minimal or bare OS. Possibly this would be an alternative installation. In this case, the network configuration would have to be done manually.

### Orange Pi
We have experience with the Orange Pi 5 and Orange Pi 5 Plus. Both are operated with the Ubuntu Server version offered by Orange Pi. This Ubuntu is based on 22.04. Orange Pi. Orange Pi provides good user manuals or [Wikis](http://www.orangepi.org/orangepiwiki/index.php/Main_Page). In 2023 [Orange Pi forum](http://www.orangepi.org/orangepibbsen/) is unfortunately no help, obviously it is not moderated. For the installation of GT you can proceed according to the Debian installation.

#### Orange Pi 5
[Orange Pi 5](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5.html) uses Rockchip RK3588S new generation 8-core 64-bit processor, quad-core A76+quad-core A55, with 8nm process design, up to 2.4GHz main frequency, integrated ARM Mali-G610 GPU, embedded high-performance 3D/2D image acceleration module, built-in NPU with 6Tops computing power, with 4GB/8GB/16GB/32GB (LPDDR4/4x), and up to 8K display processing capability.

##### Our configuration
There is no WiFi/Bluetooth integrated in the Orange Pi 5. For this reason, we used a USB dual-band WiFi Bluetooth adapter with the RTL8821CU chipset. Additionally, we installed OSCOO M.2 NVMe PCIe 3.0x4 SSD 512GB 2242. There is a good review at ExplainingComputers about the [Orange Pi 5](//www.youtube.com/watch?v=fHQ1GpYRHPo).

#### Orange Pi 5 Plus
[Orange Pi 5 Plus](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5-plus.html) uses Rockchip RK3588 8-core 64-bit processor, quad-core A76+quad-core A55, with 8nm process design, up to 2.4GHz main frequency. From GT's perspective, this is the most attractive SBC for us until mid-2023. We use the M.2 2280 slot for a WD 2TB Blue SN570. In addition, the two 2.5GHz network ports offer more options in terms of connectivity. With 16GB of memory and an NVMe, the SBC can be used for multiple tasks simultaneously.

#### Orange Pi 5 or Orange Pi 5 Plus
The Orange Pi 5 is probably cheaper than the Orange Pi 5 Plus. However, it has to be noted that a possible expansion with NVMe can cancel out this price difference. The offer of 2280 versus 2242 NVMe is much larger and thus also cheaper. Although there is probably no difference in terms of CPU performance, we recommend the 5 Plus version. 

### Raspberry Pi
Only Raspberry Pi 4B and B5 are suitable for GT. For better performance, the version with 8 GB RAM is recommended.

#### Raspberry Pi 4B
Buying a new Raspberry Pi 4B for Grafioschtrader no longer makes sense with the market launch of the Raspberry Pi 5B.

#### Raspberry Pi 5B
The performance has improved considerably with the Raspberry Pi 5B compared to the Raspberry Pi 4B.

### Rock Pi by radxa
Among the series of [Rock Pi 4](//wiki.radxa.com/Rock4) and [5](//wiki.radxa.com/Rock5) there is a selection of single board computers that can be used for GT. 

#### Rock Pi 4C+
Rock 4 Model C+ is based on the Rockchip RK3399T, compared to the RK3399 the clock frequencies are reduced. Attention. There is one model that can be purchased from [OKdo](//www.okdo.com/p/okdo-rock-4-model-c-4gb-single-board-computer-rockchip-rk3399-t-arm-cortex-a72/) and one that can be purchased from [Allnet](https://shop.allnetchina.cn/products/rock-pi-4-model-c). The model from Allnet has an M.2 (M) 2230 PCIe 2.0 x4 interface. For GT, the model with M.2 interface is preferable. In terms of CPU performance, despite the 6 cores, the [4C+](https://browser.geekbench.com/search?q=Radxa+ROCK+4C%2B) is slightly slower than the [Raspberry Pi 4B](https://browser.geekbench.com/search?utf8=%E2%9C%93&q=Raspberry+Pi+4+Model+B+Rev+1.4). 

#### Rock Pi 5B
We have a [Rock Pi 5B](//wiki.radxa.com/Rock5/hardware/5b) configuration of 16 GB of RAM with a WD Blue SN570 1TB and eMMC 5.1 32GB on test. Regarding GT, we installed the database of MariaDB on the NVMe. The system is booted from the eMMC. The speed in terms of GT compared to most other SBCs is amazing. For this comprehensive configuration under USD 300.-- a lot of performance is offered, moreover we are sure that much cheaper Rock Pi 5B configurations deliver similar performance. Besides the support for NVMe, the Rockchip RK3588 also has an outstanding performance compared to its cheaper rivals according to [Geekbench](//browser.geekbench.com/search?q=Radxa+ROCK+5B).
