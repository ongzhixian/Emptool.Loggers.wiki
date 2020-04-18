# Overview

Some loggers use with Emptools projects or unit tests.
This was previously developed under the name Csi.Loggers but
decide to rename this to avoid confusion with other people's packages
in nuget.org repository

1. Emptool.Loggers.LinearConsoleLoggerProvider

Prints log output in a single line with no line breaks.
In contrast to the default .NET Console which prints in with line breaks like the below:

```Sample output
dbug: Emptool.ExtensionsConsole.Program[0]
      LogLevel Debug         (dbug) test.
```

2. Emptool.Loggers.TraceLoggerProvider

Log to Trace. Use for unit testing log messages.