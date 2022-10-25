UVM Object is basically a class in which functions to print, copy and compare objects of the same class are defined.  
So, it is important to import _uvm_object_ class when we want to use these methods in our test bench configuration.  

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

![Screenshot (460)](https://user-images.githubusercontent.com/113417505/197892574-8b456a2e-1acd-40d6-98da-796e34cf89db.png)

**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_tb.sv    
**GitHub Output Link: **  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_log.log  

### do_print()   

**Code Snippet**  

```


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

![Screenshot (460)](https://user-images.githubusercontent.com/113417505/197892574-8b456a2e-1acd-40d6-98da-796e34cf89db.png)

**GitHub Code Link:**  https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print.sv  
**GitHub Test Bench code link:** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_tb.sv  
**GitHub Output Link: ** https://github.com/VINUTHNA-SRI/UVM/blob/main/uvm_object_print_log.log 










