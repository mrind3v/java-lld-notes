1. **Shallow copy**: Only makes copies of the primitive values of the original object and not the object references inside. So if you make changes to the primitive values, the values inside the original object doesn't change, but if you make changes to the fields inside the object references, it will indeed change the same field values in the original object as well as both the clone and original point to the same memory address 

Implementation:
```java
class MyClass implements Cloneable {
    int data = 10;
    int[] array = {1, 2, 3};

    public Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}
```
You must implement the Cloneable interface to avoid a CloneNotSupportedException.
The array field in the copy will point to the same memory address as the original. Changing copy.array[0] changes original.array[0].


2. **Deep copy:**: creates a new object and also creates new copies of all objects referenced by the original. The original and the copy are entirely independent.

Implementation:

```java
class MyClass {
    int data;
    int[] array;

    // Standard Constructor
    MyClass(int data, int[] array) {
        this.data = data;
        this.array = array;
    }
    // Copy Constructor for Deep Copy
    MyClass(MyClass original) {
        this.data = original.data;
        this.array = new int[original.array.length];
        for (int i=0; i<array.length; i++) {
            this.array[i] = original.array[i];
        }
    }
 }
```