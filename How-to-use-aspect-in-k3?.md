# Introduction
We are going to present how "_aspect programming_" should be used with k3<br>
1. Create a project containing an ecore file converted as a maven project<br>
2. Create a k3 project capable to manipulate logo model

# How to write an aspect on a class in k3?
1. Add **_import_** for annotations
2. Add _**import**_ for Class which are going to be aspected
4. Add annotation : _**Aspect**_
```xtend
package mypackage

import fr.inria.triskell.k3.Aspect

import mypackage.OtherClass

@Aspect(className=typeof(OtherClass))
class OtherClassAspect {

    def String display (){
         prinln("I am OtherClassAspect")
    }
}
```

# How to extends an aspect on a class and override function in k3?
1. Add same that before
4. Add annotation : _**Aspect**_ and _**OverrideAspectMethod**_
2. Add _**import static extension**_ for all class aspected which are used
```xtend
package mypackage

import fr.inria.triskell.k3.Aspect
import fr.inria.triskell.k3.OverrideAspectMethod

import mypackage.OtherClass
import mypackage.MyClass

import static extension mypackage.OtherClassAspect.*

@Aspect(className=typeof(OtherClass))
class OtherClassAspect {

    def String display (){
         prinln("I am OtherClassAspect")
    }
}

@Aspect(className=typeof(MyClass))
class MyClassAspect extends OtherClassAspect {

    @OverrideAspectMethod  // Annotation to flag that is overrided
    def String display (){
         _self.super_display  // call super operation of the aspect class
         prinln("I am MyClassAspect")
    }
}
```