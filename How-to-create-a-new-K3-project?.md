# Introduction
K3 use maven to generate a new project.
This presentation is going to divide in two parts :
* Create a new K3 project with eclipse
* Create a new K3 project with maven

# Creation of a new K3 project with eclipse
### Prerequisite
* [Own Xtend on eclipse IDE](http://www.eclipse.org/xtend/download.html)
    * It is recommended to download the full eclipse edition (kepler) which includes automatically [Xtend](http://www.eclipse.org/xtend/index.html)
* Work on JDK, not on JRE
    * Default installation of eclipse is automatically featured on a JRE
    * To modify :Window -> Preferences -> Java -> Installed JREs
* Have [m2e](http://eclipse.org/m2e/) plugin installed on IDE eclispe 

### Generate a new K3 project
* Go to : File -> New -> Project...
* A wizard opened called _New Project_ : Select Folder Maven -> Maven Project -> Click on Next button
![New Project](//github.com/barais/k3/raw/master/exampleXtendSnapSHot/k3.doc/Img/CreationNewK3Project/New_Maven_Project.png)