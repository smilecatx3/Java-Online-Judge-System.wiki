The test case creator is an util to help you create a test case in json format.  
Command: `java -cp jojs.jar tw.edu.ncku.csie.selab.jojs.util.TestcaseCreator`  

After executing the program, a window will be prompted to ask you to select an input text file,  
and then another window will be prompted for saving the output json file.

The format of the input text file is as following:  
```
$INPUT.BEGIN
$BEGIN
...
$END
$INPUT.END

$OUTPUT.BEGIN
...
$OUTPUT.END
```

For example, the following text file can be converted to the json test case shown in the [Test Case Format](https://github.com/smilecatx3/Java-Online-Judge-System/wiki/Test-Case-Format) page.  
```
$INPUT.BEGIN
$BEGIN
input_1-1
$END
$BEGIN
input_1-2
$END
$INPUT.END

$OUTPUT.BEGIN
output_1
$OUTPUT.END

$INPUT.BEGIN
$BEGIN
input_2-1
$END
$BEGIN
input_2-2
$END
$INPUT.END

$OUTPUT.BEGIN
output_2
$OUTPUT.END
```