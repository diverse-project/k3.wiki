As all other versions of Kermeta, K3 Action Language leverages the open-class mechanism. It
allows to “re-open” existing meta-classes of a metamodel to insert new features such as attributes, references, or operations. **Please note that return types of aspects methods cannot be inferred: they must be explicitly written!**

```xtend
package mypackage

import fr.inria.triskell.k3.Aspect

import mypackage.OtherClass
import static extension mypackage.OtherClassAspect.*

@Aspect(className=OtherClass)
class OtherClassAspect {
	var int foo = 1

    def void display (){
         prinln("I am OtherClassAspect")
         // The keyword _self must be used to refer to attributes and operations of the class and aspect.
         _self.foo = 2
         _self.callingOnOperationOfOtherClass()
    }
}
```

This mechanism serves as the basis for the definition of aspects on metamodels elements, enabling aspect-oriented modeling that helps to model complex software artifacts composed of
intertwined and cross-cutting concerns.

Typical use of such construct are the Visitor and Interpreter design patterns which are implemented in a more elegant and readable way with Aspect Oriented languages than with with classical Object Oriented languages.

| ![](https://raw.githubusercontent.com/wiki/diverse-project/k3/Presentation/images/OOVisitor-vs-AOVisitor.png) |
|:------:|
|Figure. Object Oriented visitor versus Aspect Oriented visitor | 


Learn more about K3 aspect in this tutorial : [Defining-aspects-in-Kermeta-3](Defining-aspects-in-Kermeta-3).