# Get started

K3 workbench comes with several wizard and template facilities to help you start your projects.

This can be either by reproducing one of the featured examples or by using the wizards.

We describe here some of the most frequent possibilities. However, as K3 is [java compatible](Java-compatibility), many other structures are possible. 
(For example there is no wizard for less frequent situation like a mix between plugin an standalone mode, where some dependencies are embedded as jar libraries in the plugin rather than relying on the plugin dependency resolution system.)

Depending on the program you want to build you'll have to select some options. These options appears clearly in the project creation wizard.

First you need to know how you want to deal with jar dependencies. Using simple java management, Eclipse plugin dependency management or maven management. (If you're new to kermeta, we recommand to use Plugin dependency management)
Second, you'll have some other options regarding the use of models. Using EMF (we plan to also support KMF in the wizard), using Model type support (SLE), ...

## Create K3 eclipse plugin project

K3 workbench has wizards to quicly create plugins for eclipse using K3.

* [Eclipse plugin](Create-plugin-project) : Create a simple project with Eclipse plugin dependency management.
* [Eclipse plugin with Ecore/EMF](Create-ecore-project) : Create a project with Eclipse plugin dependency management and EMF model support.

## Create K3 project as standalone java

K3 has wizards to quicly create standalone java programs (ie. being able to run without eclipse)

In a nutshell:
* [standard java project](Create-simple-java-project): Create a simple project with embedded libraries. (compilation is done by Eclipse) (project can be EMF or non EMF)
* [maven java project](Create-maven-based-java-project): Create a simple maven project. (Libraries are managed by maven) (project can be EMF or non EMF)

## Featured examples

K3 workbench comes with a set of examples that you can mimic.

Retreive them from Eclipse: File > New > Example... > K3 



