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

# Extending an aspect on a class and overriding operations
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
    def void display (){
         prinln("I am OtherClassAspect")
    }
}

@Aspect(className=typeof(MyClass))
class MyClassAspect extends OtherClassAspect {
    // Annotation to tag the operation as an operation 
    // overloading a super operation
    @OverrideAspectMethod
    def void display (){
      println("I am MyClassAspect")
    }
}
```

# Calling the super operation
1. Add same that before
2. Use the keyword **"_self"** to manipulate element of the aspect (it is the same behavior that keyword **"this"** but reserved for aspect)
3. For the super calling, the parent operation shall be specified preceded to keyword **"_super_"**
```xtend
...

@Aspect(className=typeof(MyClass))
class MyClassAspect extends OtherClassAspect {

    @OverrideAspectMethod  // Annotation to flag that is overrided
    def String display (){
        _self.super_display() // call super operation of the aspect class
         prinln("I am MyClassAspect")
    }
}
```