This util helps you create an input file of JOJS for convenience.  
Command: `java -cp jojs.jar tw.edu.ncku.csie.selab.jojs.util.InputCreator`
  
Assume the structure of your project is as following:
```
C:\Project
|- src
|  |- demo
|  |  |- Demo1.java
|- bin
|  |- demo
|  |  |- Demo1.class
```

To use the util, first put the jar file into your project directory (i.e. `C:\Project`) and run the command above. Or, you can directly run the command and choose the project directory location by clicking the first button.  
Then, click the second button to choose the ROOT directory containing the compiled class files (i.e. `C:\Project\bin`) and select the entry point (main class) of the project.  
Finally, click the CREATE button to create a zip file. A window will be prompted to ask you to choose a location to save the output file. Filename extension (.zip) will be automatically appended if you did not enter it.