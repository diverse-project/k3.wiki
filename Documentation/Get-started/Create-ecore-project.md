# Create K3 project with Ecore / EMF support

This mode uses the Eclipse Plugin nature for defining the jar dependencies. It main advantage is that it ensure to use the same K3 and Xtend version as the one that is installed in your Eclipse.

In Eclipse, go to File> New > Project ...

Select K3 prokect.
[[/Documentation/Get-started/images/new_k3_project_screenshot.png]]

In the wizard, select Plugin, and uncheck EMF
[[/Documentation/Get-started/images/new_sample_k3_EMF_plugin_project_screenshot.png]]


You obtain a base project with 2 sample classes to illustrate some basic K3's model manipulation capabilities .
[[/Documentation/Get-started/images/sample_k3_EMF_plugin_project_explorer_view_screenshot.png]]

All the jars from K3, xTend and EMF are be referenced in the _manifest.mf_ of the project and can be browsed in the Plugin-in Dependencies section of the explorer.

The sample Xtend/K3 files are in the _src_ folder.

As explained in [Java compatibility](Java-compatibility), the generated java files are located in _xtend-gen_ folder.

The proposed sample  illustrates some basic Xtend/K3 constructs that might be useful for your project. It use a simple extension on top of _Ecore.ecore_ to contribute some simple transformation. This transformation load an ecore model and for each of its EClass, it adds an annotation that list all superclasse of the class.
* Aspect on classes from an EMF model. In this case, _SampleEcoreAspect.xtend_  extends _Ecore.ecore_ classes in order to add a new operations. IT adds an _annotate_ method to traverse the model and a _flat_ method to build a String.
* Load and save of model. The _SampleEcoreMain.xtend_ shows how to use classic EMF load/save method.
* Calling aspect content. In both _SampleEcoreMain.xtend_ and _SampleEcoreAspect.xtend_,  the __import static extension__ is used to declare the availablity of the aspects. 
* Xtend string template. (see _flat()_ method in  _SampleEcoreAspect.xtend_). This Xtend construct is quite useful when producing String and usually improve the readability (compared to the use of traditionnal StringBuffer/StringBuilder if we wish correct String manipulation performance).

[[/Documentation/Get-started/images/sample_k3_EMF_plugin_project_SampleMain_screenshot.png]]
[[/Documentation/Get-started/images/sample_k3_EMF_plugin_project_SampleEcoreAspect_screenshot.png]]