# Module Information
Group ID: `net.impactdev.impactor.api`

Artifact ID: `text`

# Placeholder Management
When it comes to placeholders for text based objects, Impactor provides a text module which manages different levels of raw text deserialization and placeholder resolution. A placeholder is an object which is identified by a specific Key, and from there, is capable of injecting text directly at the location of the placeholder key. For instance, given the raw string `<red>Hello World, the server is running at <yellow><impactor:tps> TPS!` would result in a resulting Component which has everything up to <yellow> in red coloring, followed by <impactor:tps> replaced with the actual server TPS value and the literal TPS in yellow.

# How do I Create Placeholders?
To create a placeholder, you'll want to access the [PlaceholderService](https://github.com/NickImpact/ImpactorAPI/blob/main/text/src/main/java/net/impactdev/impactor/api/text/placeholders/PlaceholderService.java). To do so, you'll want to request the service using `Impactor.instance().services().provide(PlaceholderService.class)`. Additionally, you can subscribe to the RegisterPlaceholdersEvent which fires as soon as placeholders are immediately able to be registered. From there, placeholders are created using a [PlaceholderParser](https://github.com/NickImpact/ImpactorAPI/blob/main/text/src/main/java/net/impactdev/impactor/api/text/placeholders/PlaceholderParser.java), which is simply a functional interface which takes in a nullable viewer (for contextual placeholder resolution) and additional binding context which might aid in placeholder resolution. All you need to do is implement `parse` such that given the viewer and context, you can create a Component of any kind.

# Placeholder Resolution
When it comes to placeholder resolution, this is where you'll want to make use of a [TextProcessor](https://github.com/NickImpact/ImpactorAPI/blob/main/text/src/main/java/net/impactdev/impactor/api/text/TextProcessor.java). By default, Impactor provides two kinds of text processors. One which focuses on legacy character formats, such as color codes defined with `&` and `§`, and another which processes text in the [MiniMessage Format](https://docs.advntr.dev/minimessage/index.html). Using these processors, or using your own implementation, you can then start parsing raw strings or lists of strings into actual Components, with placeholders registered to Impactor additionally resolved as capable. It should be noted that you are also responsible for creating and supplying context as necessary for expected placeholders to resolve, so any necessary context should be built just before calling any parse request.

# Default Placeholders
Impactor provides a small set of default placeholders should their need become required. Their keys and descriptions are available below...

## Core Module
