# Overview
Commandframework is lightweight java library to execute operations (commands) in a fluent and friendly way for the developer. In the commandframework api, there are several key concepts. They are the following:

* **Command** : It is the unit of execution.
* **Command repository** : It stores all available commands and also it orchestrates the way to access them.

Commandframework has implemented by default some useful commands and some command repositories. On the other hand, commandframework has been designed to be extensible, and for this reason you can use its decorator support (for commands or command repositories) to implement (decorating) your own commands and command repositories.

# Let's to see code

First of all, we are going to see some of the core commands provided by commandframework.

### Command sequence

In the first step you has to implement your own command using the Command interface.

```java
public class HelloWorldCommand implements Command {
   public void execute(CommandParams commandParams) throws ExecutionCommandException {
      System.out.println(String.format("Hello world %s", commandParams.getParam("planet", String.class)));
   }
}
```

After that, check out how you can use the CommandSequence class.

```java
CommandSequence commandSequence = CommandSequenceBuilder.newBuilder()
                                            .addCommand(new HelloWorldCommand())
                                            .addCommand(new HelloWorldCommand())
                                            .addCommand(new HelloWorldCommand())
                                            .build();

commandSequence.execute(HashCommandParamsBuilder.newBuilder().addParam("planet", "Earth").build());
```

As you can see, the command sequence is composed by three instances of HelloWorldCommand. They are invoked on sequential order. If any error occurs in the first invocation, the other invocations are discarded and the exception is propagated.

### Parallel command

```java
ParallelCommand parallelCommand = ParallelCommandBuilder.newBuilder()
                                            .addCommand(new HelloWorldCommand())
                                            .addCommand(new HelloWorldCommand())
                                            .addCommand(new HelloWorldCommand())
                                            .build();
parallelCommand.execute(HashCommandParamsBuilder.newBuilder().addParam("planet", "Earth").build());
```

Now, the commands are invoked in parallel.

### Recoverable command

```java
RecoverableCommand recoverableCommand = RecoverableCommandBuilder.newBuilder()
                                                .setCommand(new HelloWorldCommand())
                                                .setRetries(3)
                                                .setErrorHandler(ErrorHandlingMappingBuilder.newBuilder()
                                                                .addErrorHandler(null)
                                                                .build()
                                                ).build();
```

### Putting all together