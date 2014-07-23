# Downloading K3
## Eclipse packages
Retreive K3 from a ready to use Eclipse package, simply unzip the version adapted for your OS.
* [Gemoc Studio](http://gemoc.org/studio/)
* DiverSE Studio _(coming soon)_.
* Nightly versions are available from [https://ci.inria.fr/gemoc/job/org.gemoc.gemoc_studio.root/](Gemoc Studio nightly build) and [https://ci.inria.fr/diverse-commons/job/diverse-studio/](DiverSE Studio nightly build).

## Update sites
You can add K3 to an existing Eclipse using its [update manager](http://help.eclipse.org/indigo/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-34.htm). Go to Help > install new software and add one of the following sites:
* __[http://kermeta.org/k3/update](http://kermeta.org/k3/update)__ : _Recommanded_ latest stable version.
* [http://kermeta.org/k3/update_yyyy-mm-dd](http://kermeta.org/k3/update_yyyy-mm-dd) : previous stable versions (see this [page](http://kermeta.org/k3/) for a list of available versions).
* [https://ci.inria.fr/k3al/job/k3.eclipse/lastSuccessfulBuild/artifact/k3.eclipse/fr.inria.diverse.k3.p2updatesite/target/site/](https://ci.inria.fr/k3al/job/k3.eclipse/lastSuccessfulBuild/artifact/k3.eclipse/fr.inria.diverse.k3.p2updatesite/target/site/) Nightly build version.

## Market place
_coming soon_

## Maven artefacts
The core of K3AL is compiled as a standard maven project in order to be used in standalone java projects.

It is available from maven when adding the following maven repositories to your settings.xml or pom.xml:
* [http://maven.inria.fr/artifactory/public-release/](http://maven.inria.fr/artifactory/public-release/))
* [http://maven.inria.fr/artifactory/public-snapshot/](http://maven.inria.fr/artifactory/public-snapshot/)

