# Register the Guide

The mod registers guides differently depending on which mod loader is being used ([NeoForge][neoforge] or [Fabric][fabric]), so below are the ways to register the guide depending on the mod loader.


*** 
## Register In [NeoForge][neoforge]

In NeoForge is really ease register books ( this doesn't means that in fabric is difficult register the guides ), it just require of use `@GuidebookAPI` annotation in the guide class.

Here a little example:

```java
@GuidebookAPI
public class ExampleGuide implements IGuidebook {
    public IBookBuilder build () {
        return // Your BookBuilder.
    }

    // All the content or logic of the guide...
}
```

And that's all, if you want to see the BookProperties you can see [here all the properties of the book][bookproperties]

***
## Register In Fabric

In Fabric the way of register guides on GuidebookAPI is a little different, in difference with NeoForge, it doesn't require the `@GuidebookAPI` annotation on the class. In case of Fabric, the way of register a Guide is with an entrypoint on the `fabric.mod.json` file.

There's a little example of this entrypoint:

```json
// On the entrypoints block
"entrypoints": {
    // mod entries...
    "guidebookapi": [
        "com.example.guide.ExampleGuide"
    ]
    // all your other entrypoints
}
```

And that's all, if you want to see the BookProperties you can see [here all the properties of the book][bookproperties]

[neoforge]: https://neoforged.net/
[fabric]: https://fabricmc.net/
[bookproperties]: https://github.com/wonejomb/GuidebookAPI/wiki/BookProperties