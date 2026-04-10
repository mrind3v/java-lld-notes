Static keyword in java is primarily used for memory management. It can be applied to methods,
variable, nested classes.

Main concept is that, in whichever method or variable you use static with inside a class, that starts belonging to the class itself rather than instances of that class. Normal variables and methods inside a class belong to the instances of the class and not the class itself.

All instances of the class will share the same static variables and methods.

psvm is a static method because jvm directly calls it without creating any class.

One important error - _Non-static field cannot be accessed from static reference_, this happens when you have a static method and try to access a non-static field inside it. This is expected because you will later call the method as `Class_name.static_method({contains a non-static field/method})`, but the non-static field/method belongs to an instance! So the question is which instance's field/method is that? 

Similar this and super keyword also cannot be used inside static methods, because these keywords are also related to instances of a class