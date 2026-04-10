We traditionally write a singleton class like this:

```java
class MySingleton implements Serializable, Cloneable{
    // 1. create a private static instance
    private static MySingleton instance;

    // 2. private constructor so nowhere in the codebase we can create an instance using new
    private MySingleton {

    }

    // 3. public static method to get an instance of the class
    public static MySingleton getInstance() {
        if (instance==null) {
            synchronized(MySingleton.class) {
                if (instance==null) {
                    instance = new MySingleton();
                }
            }
        }
        return instance;
    }

    public void getHasCode() {
        sout(this.hasCode());
    }
}
```

But we could breach the properties of this singleton class by using:
1. Reflection attack (execute the constructor code during runtime) 
2. Deserialization attack (a new instance is created when we deserialize a serialized object)
3. clone attack (execute the clone() method that will return a shallow copy of the singleton class. Once we have a reference of the copy, we can use that to modify singleton)

Manual way to tackle it:

```java
class MySingleton implements Serializable, Cloneable{
    private static MySingleton instance;

    private MySingleton {
        // 1. protection against reflection attack 
        if (instance!=null) {
            throw new IllegalStateException("instance already exists");
        }
    }

    public static MySingleton getInstance() {
        if (instance==null) {
            synchronized(MySingleton.class) {
                if (instance==null) {
                    instance = new MySingleton();
                }
            }
        }
    }

    // 2. protection again deserialization attack
    @Override 
    Object readResolve() {
        return instance;
    }

    // 3. protection against clone attack
    @Override
    Object clone() throws CloneNotSupportedException {
        throw new  CloneNotSupportedException("Singleton class cloning is not allowed");
    }

    public void getHasCode() {
        sout(this.hasCode());
    }
    
}
```

But we have a different (batter) way to prevent these attacks using the ENUM singleton approach

```java
enum MySingleton {
    INSTANCE

    public void getHasCode() {
        sout(this.hasCode());
    }
}
```

Now if we try to break the singleton properties using:
- reflection attack -> we get "cannot reflectively create enum object"
- deserialization attack -> we get same hash codes when we compare the original object and new instance created upon deserialization 
- clone attack -> we do not even have access to the clone() method