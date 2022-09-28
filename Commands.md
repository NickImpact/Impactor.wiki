Impactor provides a stream-lined method of creating and registering commands with the game. With [Brigadier](https://github.com/Mojang/brigadier), the one thing I've noticed is that the commands typically become large chains that can require a plentiful amount of lines to write, sometimes making the readability inconvenient. Additionally, if you want to register an alias for a command, you need a built command node that should only ever be created or accessible through the [Command Dispatcher](https://github.com/Mojang/brigadier/blob/master/src/main/java/com/mojang/brigadier/CommandDispatcher.java). 

With this API component, the goal is to create a simplistic way to generate your commands, without you needing to index a builder tree to a degree that eventually leads to confusion.

***

# Creating a Command
To create a Command with Impactor, you need to start by choosing an interface to implement. Via [ImpactorCommand](https://github.com/NickImpact/Impactor/blob/5.0.x/api/src/main/java/net/impactdev/impactor/api/commands/ImpactorCommand.java), you can choose either `ImpactorCommand` itself (which represents a literal node with Brigadier) or an Argument based command, which implements via `ImpactorCommand.Argument`. 

### Argument Commands
An argument command represents the `RequiredArgumentNode` via Brigadier, and applies an additional requirement on a command. This requirement enforces the given command line argument to be of the specified typing, so that it can safely and understandably be translated from a string to its target typing. These are created exactly like a literal `ImpactorCommand`, and don't require custom configuration outside of the required `ArgumentType` specification.

### Command Metadata
One thing you'd inevitably notice with this command API is, the interfaces themselves do not request metadata such as the actual name of the command node. So how does Impactor know how to name my command? Simply put, Impactor makes use of a set of annotations that are meant to describe its intended metadata.

The available annotations for command node metadata are:
| Annotation | Required | Description |
|:--------------------------:|:--------:|----------------------|
| Command Path | No | Specifies the parent tree path used to get to your command |
| Alias | Yes | Specifies the root name for your command, as well as any additional aliases |
| Permission | No | Specifies a permission imposed on the command |
| Restricted Executor | No | Specifies the sources capable of executing this command |

Detailed examples of these annotations in use can be found via the [Impactor Cookbook](https://github.com/NickImpact/Impactor/wiki/commands).

### Permissions
When it comes to permissions, Impactor makes use of providers where available. If a provider is not capable of being found (aka plugins like vault or the sponge permissions service), Impactor will default to a No-Op solution which simply returns true for all permissions checks.

Additionally, permissions can be checked two different ways with Impactor. One during the command requirement phase, or during the command execution phase. The main difference between these two phases is handled via Brigadier. During the lookup phase, if a player does not satisfy the requirement, the command basically does not exist to them, and the execution of said command will act as if it doesn't exist. If you choose to use the execution phase, this will show the command to the user if they try to execute it, but should they fail the permission check, be informed of the invalid permission requirement. By default, Impactor uses the lookup phase.

### Basic Example
Below, you can observe a basic command simulating these features:
```Java
@CommandPath("impactor")
@Alias(value = "example", redirects = {"e"})
@Permission("impactor.commands.example")
@RestrictedExecutor(system = false)
public class Example implements ImpactorCommand {

    @Override
    public CommandResult execute(Context context) {
        CommandContext<CommandSourceStack> ctx = context.require(COMMAND_CONTEXT);
        return CommandResult.successful();
    }

}
```

Overall, this looks quite simple, but achieves a set of aspects. Via `CommandPath` and `Alias`, we've generated a root command node named `impactor`, which is a generated literal command node which features no executor. Following, we have our base node we created here registered as `example`, featuring an alias redirect registered as `e`. So calling `impactor e` is the same as calling `impactor example`!

Additionally, we've imposed a restriction against the command, where the source of the command must have the given permission `impactor.commands.example`. And lastly, we've also told the executor of the command to only allow players to be capable of running this particular command node. Given this, the console in this case is unable to run this new command we generated.

Further examples can be found via the [Impactor Cookbook](https://github.com/NickImpact/Impactor/wiki/commands).

# Registering a Command
To register a command with Impactor, we must listen to the [`CommandRegistrationEvent`](https://github.com/NickImpact/Impactor/blob/5.0.x/api/src/main/java/net/impactdev/impactor/api/commands/CommandRegistrationEvent.java). This event is fired via Impactor's own event bus, and can be subscribed to using the following line: `Impactor.instance().events().subscribe(CommandRegistrationEvent.class, event -> {})`

This event then allows you to declare a variable amount of arguments you wish to create and register with the game itself, all you have to do is provide the instances. Using our basic example above, we can register our command with Impactor and Minecraft itself using the following:
```Java
Impactor.instance().events().subscribe(CommandRegistrationEvent.class, event -> event.register(new ExampleCommand()));
```

That's effectively all there is to it! Do note that per the game logic, this event could be called multiple times during a server's lifecycle. This is due to data packs being capable of being reloaded, which Minecraft then rebuilds the command tree as a result. This is expected behavior, and Impactor will rebuild your commands as necessary.