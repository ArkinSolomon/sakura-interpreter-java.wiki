# CLI Tool

## General

Sakura will automatically print out the return value of the script, or nothing if the script does not return anything. It will also send print statements to `STDOUT` and error messages to `STDERR`. A customer error code thrown using `exit()` from within the script will cause the command to error with the provided error code. Note that the command requires a flag to execute.

## Running Code

The interpreter supports running a string of text using the `-e` or `--execute` flag.

```bash
$ ska-java -e "print(\"Hello\")"
Hello
$ echo $? 
0
$ ska-java -e "exit(5)"
[1:1] Script execution terminated (code 5): <unknown reason>
$ echo $? 
5
```

Note that you should be careful when using certain chars. For instance trying to declare a variable using `$` may error since most command lines will assume it to be a variable. If this occurs prefix it with a backslash.

## Running a File

To run a Sakura file using the CLI tool, use the `-f` or `--file` flag followed by the name. For instance:

```bash
$ ska-java -f myFile.ska
```

This outputs the same values as the CLI tool. 