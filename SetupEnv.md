# Setup Environment
## Basic Require
* Window 7 Home Premium 64bit
* GitHub account
* JDK 1.9 Installed
* Tomcat 9.0 Installed
* MySQL Server 5.7 Installed
* Eclipse Oxygen Installed
  * Lombok for Eclipse (optional)
  * JDComplier for Eclipse (optional)

## GitHup Desktop
* Download [GitHub Destop](https://desktop.github.com/) and install.

## Setup Maven
* Download .zip for [apache-maven-3.5.3](https://maven.apache.org/docs/3.5.3/release-notes.html)
* Extract into `C:\Program Files\Apache Software Foundation`, you've got folder `apache-maven-3.5.3`
* Set Environment Variable for your PC
  * Right click at **My Computer** then click at **Properties**, popup **Control Panel\System and Security\System**
  * click **Advanced system setting**, popup **System Properties** is coming up
  * At **Advanced** tab, click **Environment Variables...** then popup **Environment Variables** is coming up
  * click **New..** at **System Variable** box, set `Variable name: ` = `M2_HOME` and `Variable value: ` = `C:\Program Files\Apache Software Foundation\apache-maven-3.5.3`, click **OK**
  * choose `Path` in **System Variable** box then click **Edit**, add **%M2_HOME%\bin;** at the end of `Variable value: ` and click **OK**
  * At popup **Environment Variables** click **OK**, at popup **System Properties** click **OK**, close **Control Panel\System and Security\System**