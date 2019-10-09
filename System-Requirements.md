# System Requirements

TODO: Systems Description  
TODO: Link(s) one for each component?  

Requirements:
* Read an input file 
* Provide an output
* Detect Integers and Floating Point Numbers
* Error Detection:
  * Invalid Characters (Letters, symbols)
  * Incorrect Number format (Two decimal points)

The system will consist of four components: a tokenizer, infix to postfix converter, code generator, and a virtual machine or interpreter.

* Tokenizer: This will allow the calculator to determine what and how many tokens are present. It will also allow for the tokens to be distinguished.
* Infix2Postfix Converter: This conversion will allow for smoother and faster calculations due to the fact that parentheses would not be required while calculating an equation. https://gist.github.com/AnthonyDiGirolamo/1179218/2faf71295ee853facac6dd4f2984672bd9dcb9ad 
* Code Generator: This allows for the converted equation to be correctly generated so that it can be read by the virtual machine.
* Virtual Machine/Interpreter: The virtual machine reads and interprets the generated code.
