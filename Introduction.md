# AwakeAPI Documentation

## Introduction

### Overview

AwakeAPI is a powerful Fabric mod designed to enhance Minecraft by integrating AI-powered interactions with mobs. Targeted primarily towards developers, it aims to provide a robust API that allows players to communicate with mobs using natural language, powered by a Large Language Model (LLM). This mod opens up new possibilities for dynamic interactions and complex behaviours in Minecraft.

### Key Features

- **AI-Powered Conversations**: Players can engage in conversations with mobs using natural language.
- **LLM API Internally Handled**: AwakeAPI comes with an in-game command to allow users to choose their own LLM API (OpenAI, Custom OAI-Like, and even support for locally running models such as Oobabooga), simplifying the workflow for developers.
- **Custom Commands**: Developers can define custom commands that mobs can execute, enabling AI interactions to affect the game world.
- **Flexible API**: A robust API for registering custom AI functions, managing conversations, and handling AI responses.
- **Server-Side Integration**: Utility functions for managing player data and AI interactions, optimised for server-side use.

### Installation

To install AwakeAPI, follow these steps:

1. Find the version you want to install on [Modrinth](https://modrinth.com/mod/awakeapi/versions).
2. Add Modrinth Maven (or the following) to the top level repositories section of your build.gradle:
```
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
```
3. Add the version of AwakeAPI you chose from Modrinth to the `dependencies` section of your build.gradle:
```
modImplementation "maven.modrinth:awakeapi:{VERSION}"
```

---