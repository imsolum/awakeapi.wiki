## Getting Started

### Basic Example

Here's a simple example to get you started with AwakeAPI. This example demonstrates how to query the AI for information using a custom system message.

```java
ServerPlayerEntity player = ...;
String systemMessage = "Explain the significance of quantum computing.";
boolean isImage = false;

queryAI(player, systemMessage, isImage, response -> {
System.out.println("AI Response: " + response);
// Perform further processing with the response
});
```

Another more useful implementation might revolve around asking the AI to generate data that you can transform. For example:

```java
ServerMessageEvents.CHAT_MESSAGE.register(((message, sender, params) -> {
			String header = "You are a quest generator for a Minecraft mod. Generate a quest in JSON format with the following...";
			String example = "The following is an example valid JSON: {\n" +
					"    \"name\": \"Magic Stone\",\n...}";

			List<String> prompts = new ArrayList<>();
			prompts.add(header);
			prompts.add(example);

			AwakeApiImpl.queryAI(sender, prompts, Quest::createOrInvalidate);
		}));
```

In the above example, we're (lazily), reading a server message event (for the sake of getting a `ServerPlayerEntity` and to only trigger the function when we need to), before instructing the AI to generate a JSON with some expected fields. In your implementation, the `header` and `example` could be any arbitrary instruction / example. Additionally, the `createOrInvalidate` method would, given a String object, attempt to convert the AI's response into a new Quest object (or whatever you want to create). Of course, some moderate validation would be required. A more detailed example of this implementation can be found further in the documentation.

### Installation

To install the mod as part of a modImplementation / dependency, see the [Installation Steps](https://github.com/imsolum/awakeapi/wiki/Introduction#installation)

### Configuration

To configure AwakeAPI, you can use the provided in-game commands to select and set up your preferred LLM API. This includes options like OpenAI, custom OAI-like APIs, and locally running models such as Oobabooga. Follow these steps:

1. Open the game and join your a single or multiplayer game.
2. Use the command `/setAI <API_TYPE>` to choose your AI provider.
3. Provide any necessary API keys or configuration details as prompted.

For example, for an OpenAI model, you could simply use `/setAI <key> <model>`, for OAI-Like (such as TogetherAI), you would the following format `/setAI <key> <model> <endpoint>` i.e. `/setAI <key> meta-llama/Llama-3-70b-chat-hf https://api.together.xyz/v1/chat/completions` or `/setAI <key> model https://api.together.xyz/v1/chat/completions` to get a list of available models at that endpoint. Lastly, for local models (also OAI-Like), ensure no key is set for the endpoint and run the command `/setAI <endpoint>`.

### Tutorials / Examples

You can find a number of tutorials [here](https://github.com/imsolum/awakeapi/wiki/Tutorials)

---