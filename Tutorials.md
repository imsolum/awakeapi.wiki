# Tutorials

## 1. Details about Custom AI Functions

One of the core utilities of the AwakeAPI is to allow in-game mobs to be able to affect the world around them. In order to do this, we need to first define an `AIFunction` that acts as both the function the AI will refer to, but also how it should behave once triggered.

There are two ways to several ways to register a function, each providing different levels of utility, but we'll look at the most basic / versatile one first:
#### > `AwakeApiFunctionReg::registerFunction`

Specifically we'll look at the first of this overloaded function that takes the parameters
> `Identifier id`
> `String name`
> `AIFunction function`
> `String description`
> `@Nullable Function<String, Object> extensionHandler`

Given an `Identifier` that represents the name of your function, such as `new Identifier(YourMod.MOD_ID, "your-function-name")`, a function name, an `AIFunction`, function description, and a function extension handler, you can set your `AIFunction` up with a lot of utility.

#### What is an AIFunction?

For starters, an `AIFunction` is an interface that has one single method. Namely, it provides the function you declare with `AIFunctionParams`. These parameters will be what are passed to your `AIFunction` and will contain the following data:

> `MobEntity currentMob` the mob that called this function

> `@Nullable Object extension` a nullable object that can be used to transform a possible function extension (more detail below) to an `Object` of your choice.

> `ServerPlayerEntity serverPlayerEntity` the player that triggered the function call (i.e. who's in a conversation with the mob)

> `boolean group` a flag that denotes whether this function is intended to act on a group of mobs, though the decision can be deferred / ignored.

More specifically, the AIFunction is the method that will be called by AwakeAPI in the event that a mob calls the function you've registered to it.

#### Okay... but what is this "extensionHandler"?

The `@Nullable Function<String, Object> extensionHandler` is an optional argument to denote that if you expect your function to require specific context (more detail below), you can write a function to transform the extension into an `Object` of any type.


## 2. Registering a Custom AI Function

### Example 1

A Custom AI Function can be easily registered via the following syntax:

```java
try {
    AwakeApiFunctionReg.registerFunction(
    new Identifier(MyMod.MOD_ID, "attack"),
    "ATTACK",
    MyCustomFunctions::attack,
    "Attack a specified mob. Usage: ATTACK_{MOB_NAME}",
    MyMobMaps::getMobClass);
} catch (Exception e) {
    // Log error
}
```

The above function would register a function "ATTACK", that expects an extension. In this instance, it expects the AI to run the function with a mob's name in mind. For example, the AI might call "ATTACK_ZOMBIE". The `MyMobMaps::getMobClass` would be a static function that transforms the extension `ZOMBIE` into a `Object` of your choice.

In this example, the method `MyMobMaps::getMobClass` might look like this:

```java
public class MyMobMaps {
    private static final Map<String, Class<? extends MobEntity>> passiveMobs = new HashMap<>();
    private static final Map<String, Class<? extends MobEntity>> neutralMobs = new HashMap<>();
    private static final Map<String, Class<? extends MobEntity>> hostileMobs = new HashMap<>();

    static {
        // passive mobs
        passiveMobs.put("allay", AllayEntity.class);
        // ...

        // neutral mobs
        neutralMobs.put("bee", BeeEntity.class);
        // ...

        // hostile mobs
        hostileMobs.put("blaze", BlazeEntity.class);
        // ...
    }

    public static Class<? extends MobEntity> getMobClass(String mobName) {
        mobName = mobName.toLowerCase().replace("_", "").replace(" ", "");
        // Check passive mobs
        if (passiveMobs.containsKey(mobName)) {
            return passiveMobs.get(mobName);
        }

        // Check neutral mobs
        if (neutralMobs.containsKey(mobName)) {
            return neutralMobs.get(mobName);
        }

        // Check hostile mobs
        if (hostileMobs.containsKey(mobName)) {
            return hostileMobs.get(mobName);
        }

        // Return null if mob not found
        return null;
    }
}
```

From the above, we can see that `getMobClass` attempts to return `Class<? extends MobEntity>`.

Returning back to the function we're trying to register, the most important bit is the `AIFunction` => `MyCustomFunctions::attack`. This method will take in an `AIFunctionParams` that will contain the detail defined earlier. In the context of our function, we can get it to attack a mob by using Minecraft's `MobEntity::setTarget`. The `MyCustomFunctions::attack` might look like this:

```java
private static void attack(AIFunctionParams params) {
        ServerPlayerEntity player = params.serverPlayerEntity();
        MobEntity currentMob = params.currentMob();

        if (player != null && currentMob != null) {
            if (params.extension() instanceof Class<?> clazz) {
                if (MobEntity.class.isAssignableFrom(clazz)) {
                    Class<? extends MobEntity> mobClass = clazz.asSubclass(MobEntity.class);

                    double radius = 20;
                    ServerWorld world = player.getServerWorld();

                    // Find all mobs within the given radius
                    List<? extends MobEntity> mobsInRange = world.getEntitiesByClass(mobClass, player.getBoundingBox().expand(radius), Entity::isAttackable);

                    MobEntity nearestMob = null;
                    double nearestDistance = Double.MAX_VALUE;

                    // Filter mobs that are reachable by the player, exclude friendly mobs, and find the nearest one
                    for (MobEntity mob : mobsInRange) {

                        if (mob.equals(currentMob)) {
                            continue;
                        }

                        if (isReachable(player, mob)) { // Helper method to safely check if navigable path exists
                            double distance = player.distanceTo(mob);
                            if (distance < nearestDistance) {
                                nearestDistance = distance;
                                nearestMob = mob;
                            }
                        }
                    }

                    if (nearestMob != null) {
                        if (currentMob instanceof WolfEntity wolf) {
                            wolf.setSitting(false);
                        }

                        AwakeApiMobQuery.makeBusy(currentMob, nearestMob, player);
                        currentMob.setTarget(nearestMob);
                    }
                }
            }
        }
    }
```

Here's a breakdown of what this method is doing
1. We start by getting the `ServerPlayerEntity` (for the sake of looking for mobs around them)
2. We also get the `MobEntity` that triggered the function
3. We do some safe type conversion to validate that the extension we attempted to convert to `getMobClass` is indeed the expected type.
4. Check the area surrounding the player for a mob of type `mobClass`.
5. Once a mob has been identified, set the `currentMob` to target it.

_Note: The `AwakeApiMobQuery::makeBusy` is a method that allows a mob to be marked as `busy` with another mob. By default, its main purpose is to ensure that it doesn't stick to the player during the period it is busy. Additionally, `AwakeApiMobQuery::freeBusy` will be called automatically if a mob that is killed, was killed by a mob that was marked as busy (i.e. specifically targeting it). As a result, in this example, we don't need to worry about freeing `currentMob`._


From the perspective of the LLM, it'll merely be given the description you defined (in this case, `"Attack a specified mob. Usage: ATTACK_{MOB_NAME}"`). What's **extremely important** is that the description is not only concise, but explicitly denotes if an extension is required (i.e. via `_{extension}`. The extension is not just limited to mob names, and a further example is given below. Additionally, it is **highly recommended** that you include some sort of usage description, as a standard convention will make following instructions significantly easier for the AI (especially if multiple mods create their own functions).

### Example 2

```java
AwakeApiFunctionReg.registerFunction(
    new Identifier(MyMod.MOD_ID, "locate"),
    "LOCATE",
    MyCustomFunctions::locate,
    "Locate a structure. Usage: LOCATE_{STRUCTURE_NAME}",
    String::toLowerCase
);
```

Where my `MyCustomFunctions::locate` method might look like this:

```java
private static void locate(AIFunctionParams params) {
        if (params.extension() instanceof String structure) {
            String structureName = "minecraft:" + structure;
            int range = 100;
            ServerPlayerEntity player = params.serverPlayerEntity();
            BlockPos playerPos = player.getBlockPos();
            MinecraftServer server = player.server;

            if (server != null) {
                Registry<Structure> registry = server.getRegistryManager().get(RegistryKeys.STRUCTURE);

                // Retrieve the structure entry from the registry
                RegistryEntry<Structure> structureEntry = registry.getEntry(RegistryKey.of(RegistryKeys.STRUCTURE, new Identifier(structureName))).orElse(null);

                if (structureEntry != null) {
                    // Create a RegistryEntryList containing the structure entry
                    RegistryEntryList<Structure> structureList = RegistryEntryList.of(structureEntry);

                    ChunkGenerator generator = player.getServerWorld().getChunkManager().getChunkGenerator();
                    ServerWorld world = player.getServerWorld();

                    // Locate the nearest structure
                    Pair<BlockPos, RegistryEntry<Structure>> result = generator.locateStructure(world, structureList, playerPos, range, false);

                    if (result != null) {
                        BlockPos structurePos = result.getFirst();
                        String direction = getDirection(playerPos, structurePos);
                        double distance = getDistance(playerPos, structurePos);

                        String msg = "Nearest " + structure + " is approximately " + distance +
                                " blocks away to the " + direction +
                                ". You can share this information to the player if you wish. Note: your next response must call the function NONE.";

                        AwakeApiImpl.getResponse(player, msg, false);
                    }
                }
            }
        }
    }

    private static double getDistance(BlockPos from, BlockPos to) {
        return Math.sqrt(from.getSquaredDistance(to.getX(), to.getY(), to.getZ()));
    }

    private static String getDirection(BlockPos from, BlockPos to) {
        final String[] DIRECTIONS = {
                "north", "north-east", "east", "south-east", "south", "south-west", "west", "north-west"
        };

        double angle = Math.atan2(to.getZ() - from.getZ(), to.getX() - from.getX());
        angle = Math.toDegrees(angle);
        if (angle < 0) {
            angle += 360;
        }

        int directionIndex = MathHelper.floor(angle / 45.0) % 8;
        return DIRECTIONS[directionIndex];
    }
```

Aside from the implementation logic, the important difference is that in this example, there is no "event" to mark the function as complete. Instead, we can immediately announce completion to the AI and the player by calling `AwakeApiImpl::getResponse` on a custom system message we pass. The AI's reply will then get saved, but not your system message. The following is an image of what the conversation history looked like after I tried to ask a Creeper about where the nearest ruined portal is:

![image](https://github.com/user-attachments/assets/9e27aa95-3c6c-4915-8bda-7331bf8346a7)

As you can see from the image, the creeper... needed a little convincing. In the end, the conversation history correctly annotated two consecutive messages from the AI, a result of us manually calling `AwakeApiImpl::getResponse`.

There are an innumerable amount of functions that can be registered. Thanks to the utility of `AIFunctionParams`, it's incredibly easy to interact with the game world.

Over time, I will add more documentation as required.
---