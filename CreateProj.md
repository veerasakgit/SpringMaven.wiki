# Create Project
## On GitHub
* Login your GitHub account
* Click **Start Project**
* Type `SpringMaven` into `Repository name` and click **Create repository** then you have got URL _`https://github.com/[yourGitHubAccount]/SpringMaven.git`_, click **Setup in Desktop** program **GitHub Desktop** will open
## On PC
* GitHub Desktop
  * When **GitHub Desktop** is opened, popup **Clone a repository** is showing
  * At popup **Clone a repository**, type `Repository URL` = _`https://github.com/[yourGitHubAccount]/SpringMaven.git`_ and `Local path` = `D:\OxygenWS\SpringMaven` click **Clone**
  * At `D:\OxygenWS\SpringMaven` folder, cut `.git` and past at desktop
* New Project for Eclipse
  * Create new Project with **File** >> **New** >> **Maven Project**
    * **Select project name and location** is no need to change, click **Next >**
    * **Select Archetype** choose _`maven-archetype-webapp`_, click **Next >**
    * **Enter an artifact id**, type `Group Id: ` = `SpringMaven`, `Artifact Id` = `SpringMaven`, `Package: ` = `tutorial.springmaven` and click **Finish**, you have got empty project with necessary file
  * Open _pom.xml_, copy from [master pom.xml](https://github.com/veerasakgit/SpringMaven/blob/master/pom.xml)
  * Cut `.git` from desktop and paste it back into `D:\OxygenWS\SpringMaven`
* Load lib with Maven
  * Open command promp and go to `D:\OxygenWS\SpringMaven`
  * Type command `mvn install`
* Right now, your already have a Project to develope!!!