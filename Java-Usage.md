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

Using the [`InterpreterOptions`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/InterpreterOptions.html) class, you can configure user permissions. An instance of the options object can be passed in when creating an instance of the interpreter.

```java
InterpreterOptions options = new InterpreterOptions();
SakuraInterpreter interpreter = new SakuraInterpreter(options);
```

### Setting the Executor

The most basic configuration you can do is set the executor. You can do this by simply passing a string to the constructor.

```java
InterpreterOptions options = new InterpreterOptions("my.executor");
```

If you prefer you can also call `setExecutor()` on an instance of `InterpreterOptions`.

```java
InterpreterOptions options = new InterpreterOptions();
options.setExecutor("my.executor");
```

The interpreter will use the latest set option. If the executor is not set, it will have a value of "unknown".

### Allowing/Disallowing Read or Write Access

By default, full access is granted to Sakura scripts. In order to restrict access to certain files or directories, you can do so using the `allowRead()`, `disallowRead()`, `allowWrite()`, or `disallowWrite()` methods. Ensure that you consult the [file restriction](https://github.com/ArkinSolomon/sakura-interpreter-java/wiki/File-Restrictions) page for information regarding how files are restricted. 

### Setting the File Root

The root is by default set to the current directory (typically from where the script is run). You can overwrite this with the setRoot() command and pass a file in for the root. 

```java
InterpreterOptions options = new InterpreterOptions("my.executor");
File root = new File("/some/root/dir");
options.setRoot(options);
```

### Setting Other Environment Variables

Other environment variables can be set using the `defineEnvVar()` method. The first parameter of this method is the identifier of the variable with the '@' symbol omitted'. The second parameter determines the type of the variable. Refer to the ["Return Values"](#return-values) section above for datatype information.

```java
InterpreterOptions options = new InterpreterOptions("my.executor");
options.defineEnvVar("myEnvVar", "myStr"); // Creates a STRING with the value "myStr" accessible through Sakura with @myEnvVar
```

### Creating Functions

Functions can be created by extending the [`CustomFunction` class](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/functions/CustomFunction.html). The `execute()` method of the function is called when the function is called. The `args` parameter is a list of all of the values of the parameters passed to the function call, which should be decoded as specified above in the ["Return Values"](#return-values) section. Ensure that you follow the [conventions](https://sakura-docs.arkinsolomon.net/#/conventions) specified in the language documentation, and clearly communicate function parameters and uses to your users.

Note that throwing an exception within the function terminates script execution in error with an exit code of 1. However, this can be avoided by throwing an [`ExitException`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/exceptions/ExitException.html) with code zero. Any non-zero code passed terminates in error (remember that termination in error rolls back all changes performed). 

You should return a [`Value`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/execution/Value.html) from your function, or [`Value.NULL`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/execution/Value.html) if your function does not return anything. Ensure that you use the appropriate [`DataType`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/execution/DataType.html) for the value that you return, in accordance with the ["Return Values"](#return-values) section above. If you do not, execution may produce undefined results.

### Creating Iterables

In some cases you may want to create a custom iterable to return to your users as a result of your function. In this case implement the [`Iterable`](https://javadoc.io/doc/net.arkinsolomon/sakurainterpreter/latest/net/arkinsolomon/sakurainterpreter/execution/Iterable.html) interface. The `next()` method is called whenever the next iteration of the iterable is called next is to return `null` when the iterable completes. The `copy()` method is called whenever the iterable is assigned. This should reset the state of the iterable so that when looped over again, the iterable starts from the beginning. Remember that when you return your iterable it should be returned with the [iterable datatype](https://javadoc.io/static/net.arkinsolomon/sakurainterpreter/1.0.2/net/arkinsolomon/sakurainterpreter/execution/DataType.html#ITERABLE).