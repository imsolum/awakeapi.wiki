# Welcome to the Awake API wiki!

### I am to provide a lot of documentation for this API throughout this wiki, but if there is anything you don't understand, you can get into contact with me via [Discord](https://discord.gg/j9UXQsCqCD)

## Installing the mod
For developers and / or mod makers looking to use this library, you can add it to your build.gradle using Modrinth Maven as so:

```
// Top level repositories
repositories {
	exclusiveContent {
		forRepository {
			maven {
				name = "Modrinth"
				url = "https://api.modrinth.com/maven"
			}
		}
		filter {
			includeGroup "maven.modrinth"
		}
	}
}

//...

dependencies {
        // ...
	modImplementation "maven.modrinth:awakeapi:{VERSION}"
}
```

A list of `{VERSION}`'s can be found on [Modrinth](https://modrinth.com/mod/awakeapi/versions)