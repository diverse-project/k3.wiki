# What is K3 ?
**K3** is a new version of Kermeta language.<br>
It is the state of analysis and development according to prototype cycle.<br>
K3 should conserve all abilities that the current version of kermeta language owns. But it delegates the action language to [Xtend](http://www.eclipse.org/xtend/).

## Abilities of Kermeta
* [POA](http://en.wikipedia.org/wiki/Aspect-oriented_programming) : Programmation Oriented Aspect
* [Design by contract](http://en.wikipedia.org/wiki/Design_by_contract) : analysis invariants, pre and post conditions by means of note
* File _"project.kp"_ which manage kermeta project dependencies (in K3 it should manage automatically the **pom.xml** linked)

## Plus
* K3 should be based on Xtend ([Just-in-time compilation](http://en.wikipedia.org/wiki/Just-in-time_compilation))
* Use [Maven](http://maven.apache.org/what-is-maven.html) for compilation tools portability what allows to manipulate kermeta project on ohter IDE than eclipse
* Interaction with other language based on transformation to byte code should be easier

## Minus
* It does not exist a release version yet