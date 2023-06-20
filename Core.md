# Core
he Core package encompasses all primary classes and objects for the JDAvanced project.

## CommandAction
The CommandAction class is a simple Java class that represents an
action that can be performed by a command-line interface.

### Fields

|Name|type|Description|
|-|-|-|
|name|_String_|A string representing the name of the action. This is the name that will be used to invoke the action from the command-line interface|
|description|_String_|A string providing a description of the action. This description can be displayed to the user to help them understand what the action does|
|consumer|_Consumer(String)_|Object representing the action to be performed when the command is invoked. This object should take a single string argument representing any additional arguments that are passed to the command, and it should perform the desired action|

### Methods

|signature|description|
|-|-|
|_void_ CommandAction(_String_ name, _String_ description, _Consumer(String)_ cunsumer)|Constructor|
|_String_ getName()|Returns the "name" field|
|_String_ getDescription()|Returns the "description" field|
|_Consumer(String)_ getConsumer()|Returns the "consumer" function field|

### Use
The CommandAction class can be registered during the creation of the UtilBuilder by using the "setCommandLineAction(...)" method, or it can be registered dynamically using the JDAUtil's "addAction" method.

```java
CommandAction action = new CommandAction(
    "hello-world",
    "Prints 'Hello, World!' to the console",
    (String args) -> System.log.println("Hello, World!")
);

// Register on building
builder.setCommandAction(
    action,
    ...
);

// Or with the Util Object
util.addAction(action);
```

## JDAUtil
The JDAUtil class is a Java class that allows interaction with a Discord bot and provides a command-line interface functionality.

### Fields

|Name|type|Description|
|-|-|-|
|LOGGER|_Logger_|Log4J logger, for intern use|
|JDA|_JDA_|Bot Object from the JDA project|
|handler|_EventHandler_|Handles incoming events and hand them off|
|connectionPool|_ConnectionPool_|Manages Database connections|
|onExit|_Consumer(String)_|Task which will be executed on exit|
|commandActions|_List(CommandAction)_|Available Commands|

### Methods
|signature|description|
|-|-|
|_JDA_ getJDA()|Returns the "JDA" static field|
|_EventHandler_ getHandler()|EventHandler|Returns the "handler" field|
|_ConnectionPool_ getConnectionPool()|Returns the "connectionPool" field|

### Use
The JDAUtil class cant be instantiated directly. It needs to be built using the UtilBuilder. It serves as the central class of the project, holding the necessary objects.

## UtilBuilder
The UtilBuilder class is a Java class that provides a way to create and configure a JDAUtil object, which can be used to interact with a Discord bot.

### Fields
|Name|type|Description|
|-|-|-|
|LOGGER|_Logger_|Log4J logger, for intern use|
|INIT|_boolean_|Flag that indicates whether the Config has been initialized|
|JDAUtil|_JDAUtil_|Holds the JDAUtil Objects, which gets build|

### Methods
|signature|description|
|-|-|
|_void_ init()|Loads the config.properties and initialize the AssetPool and the LocalData Object|
|_UtilBuilder_ create()|Constructor|
|_UtilBuilder_ addOnExit(_Consumer(String)_ task)|Adds an task which will be executed on application exit|
|_UtilBuilder_ addDatabase()|Adds a database connection to the JDAUtil object that is being built by this UtilBuilder. It uses the configuration properties in "config.properties" to connect to the database and creates a ConnectionPool object to manage the connections|
|_UtilBuilder_ setCommandLineAction(_CommenadAction..._)|Adds one or more CommandAction to the Util Object|
|_JDAUtil_ build()|Builds and returns the JDAUtil object. This also starts the Commandline interface|

### Use
The UtilBuilder class is essential for creating the JDAUtil object, which is required for further operations in the project.

```java
// Initialize the UtilBuilder
UtilBuilder.init();

// Create a JDABuilder object to build the DiscordBot
JDABuilder builder = JDABuilder.createDefault(Config.getConfig("access_token"));

// Create an EventHandler Object to handle the JDA events
EventHandler handler = EventHandler.create();

// Use the UtilBuilder to create a JDAUtil object for the Discord bot
JDAUtil util = UtilBuilder.create(builder, handler)
    // Add a database connection to the JDAUtil object
    .addDataBase()
    // Add some command-line actions to the JDAUtil object
    .setCommandLineAction(
        new CommandAction("say-hello", "Says 'Hello, World!'", (String args) -> System.out.println("Hello, World!")),
        new CommandAction("say-goodbye", "Says 'Goodbye, World!'", (String args) -> System.out.println("Goodbye, World!"))
    )
    // Build and return the JDAUtil object
    .build();
```

## EventHandler
The EventHandler class is a utility class used to handle events that occur in a Discord bot.
To bind it to a Listener from JDA, hold a reference to it and call the wanted onXXX function.
> Check out the Default Listener from the #Listener Package

### Fields
|Name|type|Description|
|-|-|-|
|LOGGER|_Logger_|Log4J logger, for intern use|
|DEFAULT_PREFIX|_String_|static, default prefix with "!"|
|PREFIX|_String_|static, used prefix|
|ignoreBotRequest|_boolean_|Indicating whether requests from other bots should be ignored|
|events|_ConcurrentHashMap(Type, Map(String,Event))_|Map with Type to Map of Identifier and there events|
|lastCallGlobal|_Map(String, Long)_|Map of Identifier to Nanosec|
|lastCallUser|_Map(String, Map(String, Long))_|Map userID to Map with Identifier and Nanosec|

### Methods
|signature|description|
|-|-|
|_EventHandler_ create()|Creates a new EventHandler object|
|_EventHandler_ set(_String_ prefix, _boolean_ ignoreBotRequest)|Sets the given fields. Define prefix for regular messages and may ignore bot requests|
|_EventHandler_ registerEvent(_InteractionSet..._ set)|Register Events, which contains EventWorker and InteractionSets|
|_void_ onButtonEvent(_String_ identifier, _ButtonInteractionEvent_ event)|Handles the button event|
|_void_ onGlobalSlashEvent(_String_ identifier, _SlashCommandInteractionEvent_ event)|Handles the global slash event|
|_void_ onGuildSlashEvent(_String_ identifier, _SlashCommandInteractionEvent_ event)|Handles the guild slash event|
|_void_ onModalEvent(_String_ identifier, _ModalInteractionEvent_ event)|Handles the modal event|
|_void_ onPrivateChannelEvent(_String_ identifier, _MessageReceivedEvent_ event)|Handles the private message received event|
|_void_ onPublicChannelEvent(_String_ identifier, _MessageReceivedEvent_ event)|Handles the guild message received event|
|_void_ onPrivateReactionEvent(_String_ identifier, _MessageReactionAddEvent_ event)|Handles the private reaction add event|
|_void_ onPublicReactionEvent(_String_ identifier, _MessageReactionAddEvent_ event)|Handles the guild reaction add event|
|_void_ onStringSelectionMenuEvent(_String_ identifier, _StringSelectionInteractionEvent_ event)|Handles the string selection menu event|
|_void_ onEntitySelectionMenuEvent(_String_ identifier, _EntitySelectionInteractionEvent_ event)|Handles the entity selection menu event|
|_void_ onGuildUserContextEvent(_String_ identifier, _UserContextInteractionEvent_ event)|Handles the guild user context event|
|_void_ onGlobalUserContextEvent(_String_ identifier, _UserContextInteractionEvent_ event)|Handles the user context event|
|_void_ onGuildMessageContextEvent(_String_ identifier, _MessageContextInteractionEvent_ event)|Handles the guild message context event|
|_void_ onGlobalMessageContextEvent(_String_ identifier, _MessageContextInteractionEvent_ event)|Handles the message context event|
|_Map(String, Long)_ getLastCallGlobal()|Returns the "lastCallGlobal" field|
|_Map(String,Map(String,Long)) getLastCallUser()|Return the "lastCallUser" field|
|_void_ clearCooldowns()|Clears all existing cooldowns|

All "onXXX" functions will dispatch the given events with the _scheduling.Dispatcher_. Make sure your EventWorker are capable of multithreading and consistency.

### Use

```java
EventHandler handler = EventHandler
    .create()
    .set("&",true)
    .registerEvent(
        new InteractionSet().create(
            new EventWorkerA(),
            Interaction.create(GLOBAL_SLASH, "identifier").setGlobalCD(30),
            Interaction.create(GUILD_SLASH, "identifier")
        )
    )
```

```java
public class DefaultInteractionReceiver extends ListenerAdapter {

    private final EventHandler handler;

    public DefaultInteractionReceiver(EventHandler handler) {
        this.handler = handler;
    }

    @Override
    public void onModalInteraction(@NotNull ModalInteractionEvent event) {
        handler.onModalEvent(event.getModalId(), event);
    }
}
```
