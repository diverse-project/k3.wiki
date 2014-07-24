# Create K3 project with plugin support

This mode uses the Eclipse Plugin nature for defining the jar dependencies. It main advantage is that it ensure to use the same K3 and Xtend version as the one that is installed in your Eclipse.

In Eclipse, go to File> New > Project ...

Select K3 prokect.
[[/Documentation/Get-started/images/new_k3_project_screenshot.png]]

In the wizard, select Plugin, and uncheck EMF
[[/Documentation/Get-started/images/new_sample_k3_plugin_project_screenshot.png]]

:bulb: Don't worry if you've checked or unckecked EMF, this will mainly change the proposed sample, but a project can easily be modified later if you know how Eclipse Plugins work.

You obtain a base project with 2 sample classes to illustrate K3.
[[/Documentation/Get-started/images/sample_k3_plugin_project_explorer_view_screenshot.png]]

All the K3 and xTend jars are be referenced in the _manifest.mf_ of the project and can be browsed in the Plugin-in Dependencies section of the explorer.

The sample Xtend/K3 files are in the _src_ folder.

As explained in [Java compatibility](Java-compatibility), the generated java files are located in _xtend-gen_ folder.

The proposed sample  illustrates some basic Xtend/K3 constructs that might be useful for your project. It use a simple extension on top of _java.io.File_ to contribute containment and disk writing abilities.
* Aspect on a standard java class. In this case, _SampleXMLFileAspect.xtend_  extends _java.io.File_ in order to add a new operation and some new attributes.
* Calling aspect content from another class. In _SampleMain.xtend_,  the __import static extension__ is used to declare the use of the aspect. Then the File object can access the new attribute and behabior.
* Xtend string template. (see _SampleXMLFileAspect.xtend_). This Xtend construct is quite useful when producing String and can easliy be combined with a visitor strategy.

[[/Documentation/Get-started/images/sample_k3_plugin_project_SampleMain_screenshot.png]]
[[/Documentation/Get-started/images/sample_k3_plugin_project_SampleXMLFileAspect_screenshot.png]]