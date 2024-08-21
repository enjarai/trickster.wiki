Start with the typical Fabric mod setup for the version of Minecraft that Trickster depends on. 
Once you have the project open in your IDE, add the following snippet to your `build.gradle` in the `dependencies` block:
```groovy
annotationProcessor modImplementation("io.wispforest:owo-lib:${property('deps.owo-lib')}")
modImplementation "io.wispforest:lavender:${property('deps.lavender')}"
include modLocalRuntime("io.wispforest.lavender-md:owo-ui:0.1.2+1.21")

modImplementation("nl.enjarai:cicada-lib:${property('deps.cicada')}") {
	exclude group: "net.fabricmc.fabric-api"
}

include modImplementation("org.ladysnake.cardinal-components-api:cardinal-components-base:${property('deps.cardinal-components-api')}")
include modImplementation("org.ladysnake.cardinal-components-api:cardinal-components-chunk:${property('deps.cardinal-components-api')}")
include modImplementation("org.ladysnake.cardinal-components-api:cardinal-components-world:${property('deps.cardinal-components-api')}")
include modImplementation("org.ladysnake.cardinal-components-api:cardinal-components-entity:${property('deps.cardinal-components-api')}")

modImplementation "maven.modrinth:trickster:${property('deps.trickster')}"

modImplementation "com.terraformersmc:modmenu:${property('deps.modmenu')}"
modImplementation("io.wispforest:accessories-fabric:${property('deps.accessories')}")
modImplementation "maven.modrinth:transmog:${property('deps.transmog')}"
modClientCompileOnly "maven.modrinth:sodium:${property('deps.sodium')}"
```
For the above entries to resolve, you'll also need to add the following snippet to the `repositories` block:
```groovy
maven {
    name = "Modrinth"
    url = "https://api.modrinth.com/maven"
    content {
        includeGroup "maven.modrinth"
    }
}

maven {
    url 'https://maven.wispforest.io'
}

maven {
    url "https://maven.enjarai.dev/releases"
}

maven {
    url "https://maven.enjarai.dev/mirrors"
}

maven {
    name = "Ladysnake Mods"
    url = 'https://maven.ladysnake.org/releases'
}

maven {
    name "Terraformers Maven"
    url 'https://maven.terraformersmc.com'
}

maven {
    url 'https://maven.shedaniel.me/'
}
```
And finally, you need to declare the values for all the `deps.*` referenced in the first snippet. You can do so in the `gradle.properties` file:
```properties
deps.trickster=2.0.0-alpha.23

deps.owo-lib=0.12.10+1.21
deps.lavender=0.1.11+1.21
deps.cicada=0.8.3+1.21-and-above
deps.cardinal-components-api=6.1.1
deps.accessories=1.0.0-beta.11+1.21
deps.modmenu=11.0.1

deps.sodium=mc1.21-0.5.11
deps.transmog=fabric-1.4.1+1.21
```
Now if you rebuild Gradle, all the necessary dependencies should be loaded, and you can move on to [making your first trick](https://github.com/enjarai/trickster/wiki/Making-Tricks.md)!