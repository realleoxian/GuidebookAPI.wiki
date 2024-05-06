import Tabs from '@theme/Tabs'
import TabItem from '@theme/TabItem'

# Setting Up

This guide is for learn how make a Guide with GuidebookAPI, this chapter is for setting up the implementation of the mod in a dev environment.

## Repositories

Because i don't have any maven repo for myself we are using the [Cursemaven][cursemaven] instead.

```gradle
// In build.gradle repositories block
repositories {
    maven {
        url 'https://cursemaven.com'
    }
    // other repositories of the project...
}
```

## Dependencies

Once you put the maven repository, in the `dependencies` block of `build.gradle` you put:

```gradles
dependencies {
    implementation 'curse.maven:guidebookapi-949923:<fileid> 
}
```

You can see how to get the `<fileid>` on [the Cursemaven page][cursemaven], below explains how to get it.

[cursemaven]: https://www.cursemaven.com/