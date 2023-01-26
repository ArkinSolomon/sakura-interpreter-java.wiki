# CLI Tool

## General

Sakura will automatically print out the return value of the script, or nothing if the script does not return anything. It will also send print statements to `STDOUT` and errors to `STDERR`. A customer error code thrown using `exit()` from within the script will cause the command to error with the provided error code.

## Running Code

The interpreter supports running a string of text using the `-e` or `--execute` flag. 

```bash
$ ska-java -e "print(\"Hello\")"
Hello
$ echo $? 
0
```