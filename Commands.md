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
| Annotation | Description |
|:--------------------------:|----------------------|
| Command Path | Specifies the parent tree path used to get to your command |
| Alias | Specifies the root name for your command, as well as any additional aliases |
| Permission | Specifies a permission imposed on the command |
| Restricted Executor | Specifies the sources capable of executing this command |

Detailed examples of these annotations in use can be found via the [Impactor Cookbook](https://github.com/NickImpact/Impactor/wiki/commands).

### Basic Example
Below, you can observe a basic command simulating these features:
```Java
@CommandPath("impactor")
@Alias(value = "example", redirects = {"e"})
@Permission("impactor.commands.example")
@RestrictedExecutor(system = false)
public class Example implements ImpactorCommand {

    @Override
    public CommandExecutor executor() {
        return context -> CommandResult.successful();
    }

}
```

Overall, this looks quite simple, but achieves a set of aspects. Via `CommandPath` and `Alias`, we've generated a root command node named `impactor`, which is a generated literal command node which features no executor. Following, we have our base node we created here registered as `example`, featuring an alias redirect registered as `e`. So calling `impactor e` is the same as calling `impactor example`!

Additionally, we've imposed a restriction against the command, where the source of the command must have the given permission `impactor.commands.example`. And lastly, we've also told the executor of the command to only allow players to be capable of running this particular command node. Given this, the console in this case is unable to run this new command we generated.

Further examples can be found via the [Impactor Cookbook](https://github.com/NickImpact/Impactor/wiki/commands).

# Registering a Command