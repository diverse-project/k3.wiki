# Creating an aspect on a class
1. Add the annotation _**Aspect**_ on the class corresponding to the aspect
2. Specify the class to augment using the annotation parameter **className**
3. Update the imported packages using **ctrl+shift+o**
```xtend
package mypackage

import fr.inria.triskell.k3.Aspect

import mypackage.OtherClass

@Aspect(className=typeof(OtherClass))
class OtherClassAspect {
    def void display (){
         prinln("I am OtherClassAspect")
    }
}
```

# Extending an aspect
1. Follow the previous point
2. Add annotation : _**Aspect**_ and _**OverrideAspectMethod**_
3. Add _**import static extension**_ for all class aspected which are used
```xtend
package mypackage

import fr.inria.triskell.k3.Aspect
import fr.inria.triskell.k3.OverrideAspectMethod

import mypackage.OtherClass
import mypackage.MyClass

import static extension mypackage.OtherClassAspect.*

@Aspect(className=typeof(OtherClass))
class OtherClassAspect {
    def void display(){
         prinln("I am OtherClassAspect")
    }
}

@Aspect(className=typeof(MyClass))
class MyClassAspect extends OtherClassAspect {
    // Annotation to tag the operation as an operation 
    // overloading a super operation
    @OverrideAspectMethod
    def void display(){
      println("I am MyClassAspect")
    }
}
```

# Calling a super operation
A call to a super operation can be done by writing **super_** followed by the name of the operation. Do not forget to use **_self** to handle elements of the class or aspect.
```xtend
...

@Aspect(className=typeof(MyClass))
class MyClassAspect extends OtherClassAspect {
    @OverrideAspectMethod
    def void display(){
        _self.super_display()
         prinln("I am MyClassAspect")
    }
}
```