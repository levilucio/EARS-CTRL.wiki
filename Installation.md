# Installation Procedure:

* Go to the [mbeddr download page](http://mbeddr.com/download.html) and install MPS, mbeddr and the prerequisites based on your platform. 

* Once done, clone EARS-CTRL project from this repository.

* Open the project in MPS and build the languages manually. 

* You need to fix the jar file paths for the GXW language in order to generate properly. To do so right-click on the org.iets3.ears.gxw language module, then Module Properties -> Java tab. The paths for the .jar files can be found at root -> solutions -> org.iets3.structuralcoder. 

* You can generate the controllers for each example by going to the top of each requirements, pressing [Alt + Enter] and selecting the option 'transform'.
