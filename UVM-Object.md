UVM Object is basically a class in which functions to print, copy and compare objects of the same class are defined.  
So, it is important to import _uvm_object_ class and also extend from this class to use these methods in our test bench configuration.  

![UVM Object (1)](https://user-images.githubusercontent.com/113417505/197861832-1da8110a-8896-4f65-998c-ba13c40be0ee.png)  

## UVM Object Print

### print()  

This function prints the content i.e., name, size, datatype and value of the variable in table format by default. 

Here is a basic example to know how **_print_** function of **_uvm_object_** works.  

**Code Snippet**  

```
class example extends uvm_object;
  int a[3];
  string b;
  bit [2:0]c;

  `uvm_object_utils_begin(example)
    `uvm_field_sarray_int(a, UVM_DEFAULT)
    `uvm_field_string(b, UVM_DEFAULT)
    `uvm_field_int(c, UVM_DEFAULT)
  `uvm_object_utils_end

  function new(string name="example");
    super.new(name);
    this.a={1,2,3};
    this.b="HELLO";
    this.c=4;

  endfunction
endclass

```

                   Fig 1 . Creating a class which extends _uvm_object_  


```
class test extends uvm_test;
  `uvm_component_utils(test)

  function new(string name="test", uvm_component parent=null);
    super.new(name,parent);
  endfunction

  function void build;
    example Ex = example::type_id::create("Ex");
    Ex.print();
  endfunction
endclass

module uvm_object_print_tb;
initial begin
  run_test("test");
end
endmodule

```  

                 Fig 2 . Creating a test class to print contents of above class   

**Output**

![Screenshot (463)](https://user-images.githubusercontent.com/113417505/197953233-b58ca5fb-8855-4466-9e9e-c92ab1164d92.png)

**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_tb.sv    
  

### do_print()   

Instead of using macros in the print() function we can explicitly write a do_print() function in which we use the object of uvm_printer to print the required contents of the class.

**Code Snippet**  

Here, a new function do_print() is added to the code which overwrites the parent class function. 

```  
function void do_print(uvm_printer printer);
  super.do_print(printer);
  printer.print_string("b",b);
  printer.print_int("c",c,$bits(c));
endfunction
```

                 Fig 3 . do_print() 

And the test bench class remains same as the previous one(used for print() function).  

> do_print() function is by default called by print() function.

   
**Output**

![Screenshot (465)](https://user-images.githubusercontent.com/113417505/197954148-cd761b5b-4db0-479d-a41f-e0d623a522f3.png)


**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_do_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_do_tb.sv  


### sprint()  

It returns the formatted content in string format. And this function is called inside a macro in the test bench class.

**Code Snippet**  

Here, the test bench class remains same as the previous one(used for print() function) and instead of print() a macro is used in which sprint() is called.

```  
 `uvm_info(get_type_name(),$sformatf("Contents:%s",Ex.sprint()),UVM_LOW);
```
                  Fig 4 . sprint() 

**Output**

![Screenshot (467)](https://user-images.githubusercontent.com/113417505/197962590-9eb8955a-0ba9-4827-a841-1f59f31279fb.png)


**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_sprint_tb.sv  

### convert2string()  

This function returns a string instead of printing the contents in a predefined format. And we can print the contents in a single line.

**Code Snippet**  

```  
 function string convert2string();
    string s=" ";
    $sformat(s,"%s b = %s",s,b);
    $sformat(s,"%s c = %0h",s,c);
    return s;
  endfunction
```
                Fig 5 . sprint()   

> Similar to sprint() function convert2string() is also called inside the test bench class.

**Output**




**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_conv2str.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_conv2str_tb.sv  
















