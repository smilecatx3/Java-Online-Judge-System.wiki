An input for a judgement is a zip file with the following structure:
```
input.zip
|- src
|- META-INF
|  |- MANIFEST.MF
```
All the source files (i.e. \*.java) are put in the *src* folder.
MANIFEST.MF specifies the enrty point (i.e. main class) of the program.

The zip file name should be in the format `[A-Z][0-9]{8}`, i.e. NCKU student ID format.  
You can refer to [demo](https://drive.google.com/folderview?id=0B6go6tO3TUxuVi16bHdnUEJRSkU&usp=sharing) for an example.
  