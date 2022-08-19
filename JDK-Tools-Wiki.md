# Interesting Tool Call Examples

A collection of cool and interesting JDK tool call examples.

## `jar`

- `jar --create --file PATH/TO/foo.jar` creates missing parent directories since JDK 19
- `jar --create --date 2022-09-20T12:34:56 --file foo.jar` uses an ISO-8601 timestamp for all JAR entries since JDK 19
- `jar --validate --file foo.jar` runs verifcation logic without updating contents since JDK 17

## `javac`

- `javac --module foo,bar --module-source-path . -d out` compiles all Java source files of multiple modules since JDK 9
