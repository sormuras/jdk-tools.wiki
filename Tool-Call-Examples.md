# Interesting Tool Call Examples

A collection of cool and interesting JDK tool call examples.

## `jar`

- `jar --create --file PATH/TO/foo.jar` creates missing parent directories since JDK 19
- `jar --create --date 2022-09-20T12:34:56 --file foo.jar` uses an ISO-8601 timestamp for all JAR entries since JDK 19
- `jar --validate --file foo.jar` runs verifcation logic without updating contents since JDK 17

## `java`

- `java --list-modules` prints a list of all system module name and versions since JDK 9
- `java -XshowSettings -version` prints all system properties and other VM settings since JDK 7

## `javac`

- `javac --module foo,bar --module-source-path . -d out` compiles all Java source files of multiple modules since JDK 9

## `javap`

- `javap -sysinfo -constants java.lang.Byte` renders information gathered by disassembling a Java class since JDK 5

## `jlink`

- `jlink --add-modules java.base --output image` creates a minimal Java runtime image since JDK 9

## `jshell`

- `jshell PRINTING` defines short `print`-methods mapped to their `System.out.print`-methods since JDK 9
- `jshell JAVASE` star-imports types from many (all?) Java SE packages since JDK 9
