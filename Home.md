# The K3 Model-Based Language Workbench
## Introduction
**K3** is a model-based language workbench that eases the engineering of domain-specific languages. K3 features state-of-the-art facilities that increase modularity and reusability of software language artifacts to decrease their development costs.  Aspect-oriented and executable metamodeling are supported through the K3AL action language. K3SLE provides software language engineering facilities such as model polymorphism and language inheritance, supported by a model-oriented typing system.

## Key features
### K3AL
* __full java compatibility__ : K3 is built on top of Xtend that offers seamless java integration. ([https://github.com/diverse-project/k3/wiki/Java-compatibility](Learn more))
* __open class mechanism__ : K3 allows to re-open existing classes (or metaclasses) ([https://github.com/diverse-project/k3/wiki/Open-Class](Learn more))
### K3SLE
* __model-oriented type system__ : K3SLE's model polymorphism mechanism enables the definition of
generic model-manipulation tools defined over a model type. ([https://github.com/diverse-project/k3/wiki/Model-Type](Learn more))


## Download
K3 is distributed as Eclipse package, as Update site or as maven artifacts.
The easiest way is currently to download the [Gemoc Studio](http://gemoc.org/studio/) that contains the latest stable version of K3.
Other distributions links are available on this [download page](https://github.com/diverse-project/k3/wiki/Download).

## Documentation and Tutorials
* [Creating project](https://github.com/diverse-project/k3/wiki/Creating-a-Kermeta-3-project) Discover the various 
* [Defining aspects](https://github.com/diverse-project/k3/wiki/Defining-aspects-in-Kermeta-3)
* [Using design by contract](https://github.com/diverse-project/k3/wiki/Defining-aspects-in-Kermeta-3)
## Abilities of Kermeta
* [POA](http://en.wikipedia.org/wiki/Aspect-oriented_programming) : Programmation Oriented Aspect
* [Design by contract](http://en.wikipedia.org/wiki/Design_by_contract) : analysis invariants, pre and post conditions by means of note
* File _"project.kp"_ which manage kermeta project dependencies (in K3 it should manage automatically the **pom.xml** linked)

## Plus
* K3 should be based on Xtend ([Just-in-time compilation](http://en.wikipedia.org/wiki/Just-in-time_compilation))
* Use [Maven](http://maven.apache.org/what-is-maven.html) for compilation tools portability what allows to manipulate kermeta project on ohter IDE than eclipse
* Interaction with other language based on transformation to byte code should be easier

