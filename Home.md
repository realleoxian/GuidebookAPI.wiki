# Setup

<details>

<summary>Implementing with curseforge</summary>

First of all, we need to put the repository, in this case, cursemaven.

```gradle
repositories {
    maven {
        url "https://cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}
```

After this we need to get the file id from the selected file URL in the project for the implementation.

![image](https://github.com/JoulsMB/GuidebookAPI/assets/95694941/0a5ab0cd-813c-44b4-b4e6-70d59b77ca07)


Now in the dependencies of gradle we will put something like:

```gradle
dependencies {
    implementation "curse.maven:curse.maven:guidebookapi-949923:<fileid>"
}
```
</details>