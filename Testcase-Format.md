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
}
```
  
For example, the following json file has two test cases. Each test case has 2 inputs and 1 output.  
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
}
```

Note that you should escape the special characters such as '"' or '\n'.