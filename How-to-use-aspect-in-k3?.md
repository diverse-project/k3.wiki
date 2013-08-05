# Introduction
We are going to present how "_aspect programming_" should be used with k3<br>
1. Create a project containing an ecore file converted as a maven project
2. Create a project capable to manipulate logo model

# Create a project containing an ecore file converted as a maven project
## Create an ecore project
1. In your eclipse : Create a new project _**Eclipse Modeling Framework**_ empty
2. Give the name _logo.model_
3. In the folder model, paste file [ASMLogo.ecore] (exampleXtendSnapSHot/sample/logo/logo.metamodel/model/ASMLogo.ecore)
4. Create Genmodel associated 
    * right click on folder model, new => other => EMF Generator Model
    * In field name : _"ASMLogo.genmodel"_ and click on next button
    * choose ecore model and click on next button
    * Select file _"ASMLogo.ecore"_
    * Click on Next button then Finish
5. A new file _"ASMLogo.genmodel"_ has just been created in the folder model
    * Double click on it
    * Right click on the package and select _"Generate Model Code"_
6. Java code has just been generated corresponding of the ecore file

## Convert the ecore project on a maven project
1. Right click on the root of the project and select configure => Convert to Maven Project
2. Now the project xontains a file pom.xml at the root
3. pom.xml is not correct, copy the one of [fsm](exampleXtendSnapSHot/fsm.metamodel/pom.xml) project but preserve groupId, artifactId and version beacons