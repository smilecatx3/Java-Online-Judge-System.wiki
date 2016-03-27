A judgement can contains multiple inputs and one output.  
The test cases for a judgement are written in a json file with the following format:  
```
{
    "inputs" : [
        [FIRST_TEST_CASE_INPUTS],
        [SECOND_TEST_CASE_INPUTS],
        ...
    ],

    "outputs" : [
        FIRST_TEST_CASE_OUTPUT,
        SECOND_TEST_CASE_OUTPUT,
        ...
    ],

    "timeout" : MILLISECONDS,

    "rules" : [
        {
            "class" : CLASS_NAME,
            "method" : [
                {"name" : METHOD_NAME, "return" : RETURN_TYPE, "params" : [PARAM_TYPES]},
                ...
            ]
        },
        ...
    ]
}
```

"timeout" and "rules" are optional.  
If you set the timeout attribute in the test case, the global timeout will be replaced by `timeout * #TESTCASE`.
  
For example, the following json file has two test cases. Each test case has 2 inputs and 1 output.  
The timeout for each test case is set to 1000 ms, and the global timeout (for a judgement) will be 2000 ms.

```
{
    "inputs" : [
        ["input_1-1", "input_1-2"],
        ["input_2-1", "input_2-2"]
    ],

    "outputs" : [
        "output_1",
        "output_2"
    ],

    "timeout" : 1000,

    "rules" : [
        {
            "class" : "Demo1",
            "method" : [
                {"name" : "demo", "return" : "void", "params" : []}
            ]
        },
        {
            "class" : "Demo2",
            "method" : [
                {"name" : "demoA", "return" : "java.lang.String", "params" : ["java.lang.String"]},
                {"name" : "demoB", "return" : "java.lang.Integer", "params" : ["java.lang.String", "java.lang.Object"]}
            ]
        }
    ]
}
```

For the above example, the submission program should contain at least the following classes and methods:
```
class Demo1 {
	void demo();
}
class Demo2 {
	java.lang.String demoA (java.lang.String);
	java.lang.Integer demoB (java.lang.String, java.lang.Object);
}
```
  
Note that you should escape the special characters such as '"' or '\n'.