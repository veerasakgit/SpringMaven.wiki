# Create Project
## On GitHub
* Login your GitHub account
* Click **Start Project**
* Type `SpringMaven` into `Repository name` and click **Create repository** then you have got URL _`https://github.com/[yourGitHubAccount]/SpringMaven.git`_, click **Setup in Desktop** then **GitHub Desktop** will open
## On PC
* GitHub Desktop
  * when **GitHub Desktop** is opened, popup **Clone a repository** is showing
  * At popup **Clone a repository**, type `Repository URL` = _`https://github.com/[yourGitHubAccount]/SpringMaven.git`_ and `Local path` = `D:\OxygenWS\SpringMaven` click **Clone**
  * At `D:\OxygenWS\SpringMaven` folder, cut `.git` and past at desktop
* Eclipse
  * Create new Project with **File** >> **New** >> **Maven Project**
    * **Select project name and location** is no need to change, click **Next >**
    * **Select Archetype** choose _maven-archetype-webapp_, click **Next >**
    * **Enter an artifact id**, type `Group Id: ` = `SpringMaven`, `Artifact Id` = `SpringMaven`, `Package: ` = `tutorial.springmaven` and click **Finish**, you have got empty project with necessary file
    * open _pom.xml_, edit like [pom.xml](SpringMaven/pom.xml)