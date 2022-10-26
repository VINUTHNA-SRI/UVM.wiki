UVM Object is basically a class in which functions to print, copy and compare objects of the same class are defined.  
So, it is important to import _uvm_object_ class and also extend from this class to use these methods in our test bench configuration.  

![UVM Object (1)](https://user-images.githubusercontent.com/113417505/197861832-1da8110a-8896-4f65-998c-ba13c40be0ee.png)  

## UVM Object Print

### print()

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

``                Fig 1 . Creating a class which extends _uvm_object_  ``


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

`                Fig 2 . Creating a test class to print contents of above class`   

**Output**

![Screenshot (463)](https://user-images.githubusercontent.com/113417505/197953233-b58ca5fb-8855-4466-9e9e-c92ab1164d92.png)

**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_tb.sv    
**GitHub Output Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_log.log  

### do_print()   

**Code Snippet**  

Here, a new function do_print() is added to the code which overwrites the parent class function. 

```  
function void do_print(uvm_printer printer);
  super.do_print(printer);
  printer.print_string("b",b);
  printer.print_int("c",c,$bits(c));
endfunction
```

``                Fig 3 . function do_print() ``

And the test bench class remains same as the previous one(used for print() function).
   

**Output**

![Screenshot (465)](https://user-images.githubusercontent.com/113417505/197954148-cd761b5b-4db0-479d-a41f-e0d623a522f3.png)


**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_do_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_do_tb.sv  
**GitHub Output Link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_do_print_log.log  

### sprint()

**Code Snippet**  

Here, the test bench class remains same as the previous one(used for print() function) and instead of print() a macro is used in which sprint() is called.

```  
 `uvm_info(get_type_name(),$sformatf("Contents:%s",Ex.sprint()),UVM_LOW);

```

``                Fig 4 . sprint() ``

**Output**

![Screenshot (467)](https://user-images.githubusercontent.com/113417505/197962590-9eb8955a-0ba9-4827-a841-1f59f31279fb.png)


**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_sprint_tb.sv  

### convert2string()  

**Code Snippet**  

Here, 

```  
 function string convert2string();
    string s=" ";
    $sformat(s,"b = %s",b);
    $sformat(s,"c = %0h",c);
    return s;
 endfunction

```

``                Fig 5 . sprint() ``

**Output**




**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_conv2str.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_conv2str_tb.sv  
















