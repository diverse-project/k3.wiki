# Introduction
We are going to present how "_aspect programming_" should be used with k3<br>
1. Create a project containing an ecore file converted as a maven project<br>
2. Create a k3 project capable to manipulate logo model

# Create a project containing an ecore file converted as a maven project
## Create an ecore project
1. In your eclipse : Create a new project _**Eclipse Modeling Framework**_ empty
2. Give the name _logo.model_
3. In the folder model, paste file [ASMLogo.ecore] (exampleXtendSnapSHot/sample/logo/logo.metamodel/model/ASMLogo.ecore)
4. Create Genmodel associated 
    * Right click on folder model, new => other => EMF Generator Model
    * In field name : _"ASMLogo.genmodel"_ and click on Next button
    * Select _ecore model_ and click on Next button
    * Select file _"ASMLogo.ecore"_
    * Click on Next button then Finish button
5. A new file _"ASMLogo.genmodel"_ has just been created in the folder model
    * Double click on it
    * Right click on the first package and select _"Generate Model Code"_
6. Java code has just been generated corresponding of the ecore file

## Convert the ecore project on a maven project
1. Right click on the root of the project and select configure => Convert to Maven Project
2. Now the project xontains a file pom.xml at the root
3. pom.xml is not correct, copy the one of [fsm](exampleXtendSnapSHot/fsm.metamodel/pom.xml) project but preserve groupId, artifactId and version beacons
4. Right click on the final pom.xml and select run as => Maven Install

# Create a k3 project capable to manipulate logo model
## Create a new k3 project
1. To create a new k3 project follow this [tutorial](https://github.com/barais/k3/wiki/How-to-create-a-new-K3-project%3F)

## How to use _programming oriented aspect_ in k3?
1. Add dependency of the precedent project at the _pom.xml_
2. To have an aspect on a class : 
```xtend
package mypackage
import fr.inria.triskell.k3.Aspect
import fr.inria.triskell.k3.OverrideAspectMethod

import mypackage.OtherClass
import mypackage.MyClass

@Aspect(className=typeof(OtherClass))
class OtherClassAspect {

    def void OverrideOperation () 
    {...}
}

@Aspect(className=typeof(MyClass))
class MyClassAspect extends OtherClassAspect{
    def void newOperation () 
    {...}

    @OverrideAspectMethod
    def void OverrideOperation () 
    {...}
}
```

