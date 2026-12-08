Sometimes the default version of Maven of the target Linux distribution is too old. In such a case, the latest version of Maven should be installed. In this section, we’ll provide a step by step instructions about how to install the latest Apache Maven version on Debian or Ubuntu.
## Download Apache Maven
At the time of writing or modifying this article, the latest version of Apache Maven is `3.9.9`. Before continuing with the next step, check the [Maven download page](https://maven.apache.org/download.cgi) to see if a newer version is available.

Use wget to download the Apache Maven archive in the `/tmp` directory:
```
wget https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.tar.gz -P /tmp
```
Once the download is completed, extract the archive in the `/opt` directory:
```
sudo tar xf /tmp/apache-maven-*.tar.gz -C /opt
```

To have more control over Maven versions and updates, we will create a symbolic link maven that will point to the Maven installation directory:
```
sudo ln -s /opt/apache-maven-3.9.9 /opt/maven
```

## Setup environment variables
Next, we’ll need to set up the environment variables. To do so, open your text editor and create a new file named maven.sh in the `/etc/profile.d/` directory.
```
sudo nano /etc/profile.d/maven.sh
```
It will contain the following content:
```
export M2_HOME=/opt/maven
export MAVEN_HOME=/opt/maven
export PATH=${M2_HOME}/bin:${PATH}
```
Save and close the file. This script will be sourced at shell startup.

Make the script executable with `chmod`:
```
sudo chmod +x /etc/profile.d/maven.sh
```
Finally, load the environment variables using the source command:
```
source /etc/profile.d/maven.sh
```
Now we check the version of Maven and Java.
```
mvn -version
```
The version of Java could be other than 25, but it will be correct if the user `grafioschtrader` is configured correctly and completely. 