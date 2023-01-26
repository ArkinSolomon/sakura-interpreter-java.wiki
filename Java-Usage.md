## Running Simple Scripts

You can simply run scripts by importing the [`SakuraInterpreter`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/SakuraInterpreter.html) class from `net.arkinsolomon.sakurainterpreter`. Calling the `executeText()` or `executeFile()` method. Every instance of the interpreter shares the same options and the same temporary directory, however to change the options you need to create a new instance of `SakuraInterpreter`. It's strongly recommended that you create a new instance of `SakuraInterpreter` every time you run new code. It is also not a good idea to run multiple instances at the same time, as modifying the filesystem while a script is running can cause unexpected issues.

```java
SakuraInterpreter interpreter = new SakuraInterpreter();
interpreter.executeFile(new File("myFile.ska"));
```

## Return Values 

Executing text or a file through the interpreter returns a [`Value`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/execution/Value.html). Which contains both the type and value. If the script returns nothing it will return a `Value` of type `DataType.NULL`. Values returned will need to be cast as follows:

- BOOLEAN: `boolean`
- FUNCTION: `net.arkinsolomon.sakurainterpreter.functions.Function`
- ITERABLE: `net.arkinsolomon.sakurainterpreter.execution.Iterable`
- NULL: \<do not cast>
- NUMBER: `double`
- PATH: `java.io.File`
- STRING: `java.lang.String`

For instance:

```java
SakuraInterpreter interpreter = new SakuraInterpreter();
Value retVal = interpreter.executeText("return 5");
if (retVal.type() == DataType.NUMBER){
    double val = retVal.value();
    System.out.println(val);
}
```

## Configuration