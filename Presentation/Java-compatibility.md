**Integrating Kermeta and java code has never been that easy !**

K3 action language is built as an extension to Xtend that in turn is able to fully reuse existing java bytecode. **Java code can be used from Xtend/K3 and vice versa**.

:mag: Actually, Xtend generates java code for its classes, so once compiled and deployed you may not even known that it was written in Xtend/K3. If you are curious, you can have a look to the _xtend-gen_ folder to see these generated java classes.


:mag: Technically K3AL is a set of [active annotations](http://www.eclipse.org/xtend/documentation.html#activeAnnotations) for Xtend. These annotations will support the K3 specific concepts (@Aspect, @Singleton, ...) and generate the appropriate java code. 

:bulb: Despite that Kermeta was first intended to model manipulation, this java integration means that K3AL can be used for any kind of program.


