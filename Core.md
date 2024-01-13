# Description
The Core package encompasses all primary classes and objects for the JDAvanced project.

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
```java
// Constructor
CommandAction(String name, String description, Consumer<String> consumer);

// Getter
String getName();
String getDescription();
Consumer<String> getConsumer();
```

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
|LOGGER|static _Logger_|Log4J logger, for intern use|
|JDA|_JDA_|Bot Object from the JDA project|
|handler|_EventHandler_|Handles incoming events and hand them off|
|connectionPool|_ConnectionPool_|Manages Database connections|
|onExit|_Consumer(String)_|Task which will be executed on exit|
|commandActions|_List(CommandAction)_|Available Commands|

### Methods
```java
// Getter
JDA getJDA();
EventHandler getHandler();
ConnectionPool getConnectionPool();
```

### Use
The JDAUtil class cant be instantiated directly. It needs to be built using the UtilBuilder. It serves as the central class of the project, holding the necessary objects.

## UtilBuilder
The UtilBuilder class is a Java class that provides a way to create and configure a JDAUtil object, which can be used to interact with a Discord bot.

### Fields
|Name|type|Description|
|-|-|-|
|LOGGER|static _Logger_|Log4J logger, for intern use|
|INIT|_boolean_|Flag that indicates whether the Config has been initialized|
|JDAUtil|_JDAUtil_|Holds the JDAUtil Objects, which gets build|

### Methods
```java
// Essential (once before everything)
static void init(); // Loads the config.properties and initialize the AssetPool and the LocalData Object

// Building
static UtilBuilder createDefault();
static UtilBuilder create(JDABuilder builder, EventHandler handler);
UtilBuilder addOnExit(Consumer<String> task); // Adds an task which will be executed on application exit
UtilBuilder addDatabase(); // Adds Database with given credentials as specified in "config.properties"
UtilBuilder setCommandLineAction(CommenadAction...); // Adds one or more CommandAction to the Util Object
JDAUtil build(); // Finish building and starts Commandline Interface
```

### Use
The UtilBuilder class is essential for creating the JDAUtil object, which is required for further operations in the project.

```java
// Initialize the UtilBuilder
UtilBuilder.init();

// Create a JDABuilder object to build the DiscordBot
JDABuilder builder = JDABuilder.createDefault(Config.getConfig("access_token"));

// Create an EventHandler Object to handle the JDA events
EventHandler handler = EventHandler.createDefault();

// Use the UtilBuilder to create a JDAUtil object for the Discord bot
JDAUtil util = UtilBuilder.create(builder, handler)
    // Add a database connection to the JDAUtil object
    .addDatabase()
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
> **HINT:** Check out the Default Listener from the #Listener Package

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
```java
// Building
static EventHandler createDefault();
static EventHandler create(String prefix, boolean ignoreBotRequest);
EventHandler registerEvent(InteractionSet... sets); // Register the created EventWorker with active functions
EventHandler registerEvent(List<InteractionSet> sets); // Register the created EventWorker with active functions
void registerEventSubRoutine(InteractionSet os); // Private Helper Method

// on..Events
void onButtonEvent(String identifier, ButtonInteractionEvent event);

void onModalEvent(String identifier, ModalInteractionEvent event);

void onGlobalSlashEvent(String identifier, SlashCommandInteractionEvent event);
void onGuildSlashEvent(String identifier, SlashCommandInteractionEvent event);

void onPublicChannelEvent(String identifier, MessageReceivedEvent event);
void onPrivateChannelEvent(String identifier, MessageReceivedEvent event);

void onPublicReactionEvent(String identifier, MessageReactionAddEvent event);
void onPrivateReactionEvent(String identifier, MessageReactionAddEvent event);

void onStringSelectionMenuEvent(String identifier, StringSelectionInteractionEvent event);
void onEntitySelectionMenuEvent(String identifier, EntitySelectionInteractionEvent event);

void onGlobalUserContextEvent(String identifier, UserContextInteractionEvent event);
void onGuildUserContextEvent(String identifier, UserContextInteractionEvent event);

void onGlobalMessageContextEvent(String identifier, MessageContextInteractionEvent event);
void onGuildMessageContextEvent(String identifier, MessageContextInteractionEvent event);

// Getter
Map<String, Long> getLastCallGlobal();
Map<String, Map<String, Long>> getLastCallUser();
static String getPREFIX();

// Extra
void clearCooldowns(); // Clears all existing cooldowns
```

All "onXXX" functions will dispatch the given events with the _scheduling.Dispatcher_. Make sure your EventWorker are capable of multithreading and consistency.

### Use

```java
EventHandler handler = EventHandler
    .create()
    .set("&",true)
    .registerEvent(
        new InteractionSet().create(
            new EventWorkerA(),
            Interaction.create(Type.GLOBAL_SLASH, "identifier").setGlobalCD(30),
            Interaction.create(Type.GUILD_SLASH, "identifier")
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

## EventWorker
The EventWorker cant be instantiated directly and should be extended
by an event proccessing class. Alternative you can extend the EventWorker to add other optional functions, which arent supported (This is also needed if you extend the EventHandler).<br><br>
Override the desired event process function and register your worker with the EventHandler#registerEvent(_InteractionSet..._).<br>
> **HINT:** This class will throw a ImplementationException if the methid gets called, but isnt implemented probably or stil calls the super() function.

### Fields
|Name|type|Description|
|-|-|-|
|MSG|_String_|static, Error message if you do not implement an activ function correctly|

### Methods
```java
// Button
void processButtonEvent(Member member, MessageChannelUnion channel, String compID, ButtonInteractionEvent event)

// Modal
void processModalEvent(Member member, MessageChannelUnion channel, String compID, ModalInteractionEvent event)

// Slash
void processGlobalSlashEvent(User user, PrivateChannel channel, String name, SlashCommandInteractionEvent event)
void processGuildSlashEvent(Member member, MessageChannelUnion channel, String name, SlashCommandInteractionEvent event)

// Regular Message
void processPublicChannelEvent(Member member, MessageChannelUnion channel, String message, MessageReceivedEvent event)
void processPrivateChannelEvent(User user, PrivateChannel channel, String message, MessageReceivedEvent event)

// Reaction Add
void processPublicReactionEvent(Member member, MessageChannelUnion channel, String name, MessageReactionAddEvent event)
void processPrivateReactionEvent(User user, PrivateChannel channel, String name, MessageReactionAddEvent event)

// Select Menu
void processStringSelectEvent(Member member, MessageChannelUnion channel, String compID, StringSelectInteractionEvent event)
void processEntitySelectEvent(Member member, MessageChannelUnion channel, String compID, EntitySelectInteractionEvent event)

// User Context
void processGlobalUserContextEvent(User source, User target, String compID, UserContextInteractionEvent event)
void processGuildUserContextEvent(Member source, Member target, String compID, UserContextInteractionEvent event)

// Message context
void processGlobalMessageContexEvent(User user, MessageChannelUnion channel, String compID, MessageContextInteractionEvent event)
void processGuildMessageContextEvent(Member member, MessageChannelUnion channel, String compID, MessageContextInteractionEvent event)
```

### Use
Simply override the EventWorker and use it in a InteractionSet to register its features.

```java
public Worker extends EventWorker {
    @Override
    public void processButtonEvent(...) {
        // Your processing
    }
}
```
```java
EventHandler handler = EventHandler
    .create()
    .registerEvent(
        InteractionSet().create(
            new Worker(),
            Interaction.create(Type.BUTTON, "identifier")
        )
    )
```

## Type
Defines available types of events, which can be handled by the EventHandler.

Currently supported are:<br>
```
BUTTON,
GLOBAL_SLASH,
GUILD_SLASH,
GLOBAL_USER_CONTEXT,
GUILD_USER_CONTEXT,
GLOBAL_MSG_CONTEXT,
GUILD_MSG_CONTEXT,
MODAL,
PRIVATE_CHANNEL,
PUBLIC_CHANNEL,
PRIVATE_REACTION,
PUBLIC_REACTION,
ENTITY_SELECTION,
STRING_SELECTION
```

## Interaction
The Interaction class is a utility class that allows you to define interactions for a given EventWorker.

### Fields
|Name|type|Description|
|-|-|-|
|NO_COOLDOWN|static _int_|Represents disabled cooldown|
|type|_Type_|Specifies the Type of the Event|
|identifier|_String_|Identify the interaction and is prefixed with the type of the interaction|
|channelRestriction|_List(String)_|List of channelIDs where the interaction is allowed to be used, Empty List means any Channel|
|globalCooldown|long|The global cooldown for the interaction (sec)|
|userCooldown|long|The user cooldown for the interaction (sec)|

### Methods
```java
// Building
static Interaction create(Type type, String identifier); // Auto adds Prefix on Regular messages

// Options
Interaction setGlobalCD(long globalCooldownSec);
Interaction setUserCD(long userCooldownSec);
Interaction setChannelRestriction(List<String> channelIDs);

// Getter
Type getType();
String getIdentifier();
List<String> getChannelRestriction();
long getGlobalCooldown();
long getUserCooldown();
```

### Use
```java
Interaction interaction = Interaction.create(Type.MODAL, "identifier")
    .setGlobalCD(30)
    .setUserCD(60)
    // List.of() is available with Java 11
    .setChannelRestriction(List.of("975523939650510868","975523995497660466"))
```

## InteractionSet
The InteractionSet class is a utility class that stores a list of Interaction objects and an associated EventWorker object.

### Fields
|Name|type|Description|
|-|-|-|
|worker|EventWorker|The EventWorker Object associated with all Interactions|
|interactions|List(Interaction)|The List of Interaction Objects stored|

### Methods
```java
// building
static InteractionSet create(EventWorker worker, Interaction... interactions);
static List<InteractionSet> fromJson(String path);

// Getter
List<Interaction> getInteractions();
EventWorker getWorker();
```

### Use
```java
InteractionSet.create(
            new Worker(),
            Interaction.create(Type.BUTTON, "identifier")
        )
# or
List<InteractionSet> list = InteractionSet.fromJson("path/to/file.json");
```
The use of InteractionSets from a json file requires following structure:
```json
{"interactionSets": [{
    "worker": "de.shurablack.core.event.Test",
    "interactions": [
        {
            "identifier": "identifier",
            "globalCooldown": 1000,
            "userCooldown": 1000,
            "type": "BUTTON",
            "channelRestriction": [
                "channelID",
                "channelID"
            ]
        },
        {
            "identifier": "identifier",
            "globalCooldown": -1,
            "userCooldown": -1,
            "type": "MODAL",
            "channelRestriction": [
                "channelID",
                "channelID"
            ]
        }
    ]
}]}
```

## Dispatcher
The Dispatcher class handles scheduling and dispatching of tasks using a combination of a scheduler for time-based tasks and a service executor for asynchronous tasks.

### Fields
|Name|type|Description|
|-|-|-|
|LOGGER|static _Logger_|Log4J logger, for intern use|
|SCHEDULAR|static _Schedular_|For Time-based Tasks|
|SERVICE|static _ThreadPoolExecutor_|For asynchronous Tasks|
|TASKS|static _Map(String, String)_|Tracking scheduled Tasks|

### Methods
```java
// General
static void shutdownService(); // Clean closing of schedular and threads

// Tasks
static void dispatch(Runnable tasks);
static void scheduleCronTask(String timePattern, String name, Runnable task);
static void descheduleCronTask(String name);

// Getter
static Map<String, String> getTasks();
static ThreadPoolExecutor getThreadPool();
static ThreadFactory getThreadFactory();
```
> **HINT:** Check out [Cron4J](https://www.sauronsoftware.it/projects/cron4j/manual.php) for time pattern examples

### Use
```java
// Create Runnable or lambda to dispatch
Runnable task = new Runnable() {
    @Override
    public void run() {
    // ...
    }
};
Dispatcher.dispatch(task);

Dispatcher.dispatch(()-> {
    // ...
});

// Schedule CronJob (Run every day a week, at 1am)
Dispatcher.scheduleCronTask("0 1 * * 1-7", "Task", () -> {});

// Deschedule CronJob
Dispatcher.descheduleCronTask("Task");
```

## AssetPool
The AssetPool class is a utility class that provides a pool of assets, such as images/Paths/Links,
that can be accessed by their names.

### Fields
|Name|type|Description|
|-|-|-|
|LOGGER|static _Logger_|Log4J logger, for intern use|
|ASSETS|static _Map(String, String)_| Holds the Assets link or path|
|FILE_ASSETS|static _Map(String, File)_| Holds the Assets file|
|ASSETS_FILE|static _String_|Name of the assets file|

### Methods
```java
static void init(); // Will be called with UtilBuilder.init()

// Access
// Local files need to be specified with an "file" and paths or links with an "url"
static boolean add(String name, String source);
static boolean remove(String name);
static String get(String name);
static File getFile(String name);
```

### Use
```java
// Init
UtilBuilder.init();

String urlImg = AssetPool.get("url_some");

File img = AssetPool.getFile("file_some");
```

## Config
The Config class is a simple Java class that provides a way to read configuration properties from a file.
Config will automatically fetch an config.properties file on UtilBuilder.init() and will provide
properties for the project.

### Fields
|Name|type|Description|
|-|-|-|
|CONFIGS|_Properties_|A Properties object that stores the configuration properties that are loaded from the "config.properties" file|

### Methods
```java
// General
static void loadConfig();

// Access
static String getConfig(String name);
```

### Use
```java
// Load the configuration properties from the "config.properties" file
Config.loadConfig();

// Get the value of the "access_token" property
String accessToken = Config.getConfig("access_token");

// Use the access token to connect to a service
JDABuilder builder = JDABuilder.createDefault(accessToken);
```

## FileUtil
The FileUtil class is a utility class that provides helper methods for working with files.

### Fields
|Name|type|Description|
|-|-|-|
|LOGGER|static _Logger_|Log4J logger, for intern use|

### Methods
```java
static Properties loadProperties(String path);
static void saveProperties(String path, String header, Properties properties);
static JSONObject loadJson(String path);
static FileUpload toFileUpload(File file, String name);
static Image loadImage(String path);
```

### Use
```java
// Fetch Data
Properties properties = loadProperties("prop.properties");

properties.setProperty("some","prop");

saveProperties("prop.properties","Header Info",properties);

// Convert to uploadable file
FileUpload fileUpload = toFileUpload(AssetPool.getFile("file_some"), "some.png");
```

## LocalData
he LocalData class is a utility class that provides methods for getting and setting various Discord-related data such as category, channel, and message IDs, as well as webhook links and emoji IDs. This data is stored in properties files and loaded into memory when the LocalData class is initialized.

### Fields
|Name|type|Description|
|-|-|-|
|LOGGER|static _Logger_|Log4J Logger, for intern use|
|TEMPS|static _Properties_|Temporary properties|
|CATEGORYIDS|static _Properties_|Map for categoryID data|
|CHANNELIDS|static _Properties_|Map for channelID data|
|MESSAGEIDS|static _Properties_|Map for messageID data|
|WEBHOOKS|static _Properties_|Map for webhook URLs data|
|EMOJIIDS|static _Properties_|Map for emojiID data|
|ROLEIDS|static _Properties_|Map for roleID data|
|TEMP_FILE|static _String_|Name of the temp file|

### Methods
```java
// General
static void init(); // Will be called with UtilBuilder.init()

// Temp
saveTempValue(String key, String value);
deleteTempValue(String key);
getTmp(String key);

// Getter
getCategoryID(String name);
getChannelID(String name);
getMessageID(String name);
getWebHookLink(String name);
getEmojiID(String name);
getRoleID(String name);

// Fetch
fetchCategories(Guild guild);
fetchChannels(Guild guild);
fetchEmojis(Guild guild);
fetchRoles(Guild guild);

// Extra
static void getServerEmojis(Guild guild); // Prints all cached Emojis from guild
static void getServerRoles(Guild guild); // Prints all cached Roles from guild
```

### Use
```java

// Dynamic storing with tmp
saveTmpValue("very","important");

// If IDs needed
send.embedMessage(LocalData.getChannelID("someChannel"), msg).queue();

// Fetch and store locally
Guild guild = JDA.getGuildById(LocalData.getTmp("guild"));
fetchCategories(guild);
```

## ServerUtil
The ServerUtil class provides utility methods for working with Discord servers.

### Fields
|Name|type|Description|
|-|-|-|
|GLOBAL_LOGGER|Logger|Log4J, for global/general use|
|DEFAULT_COLOR|static _int_| Color as int rgb|
|GREEN|static _int_| Color as int rgb|
|RED|static _int_| Color as int rgb|
|BLUE|static _int_| Color as int rgb|
|GOLD|static _int_| Color as int rgb|
|BOOST|static _int_| Color as int rgb|

### Methods
```java
static boolean hasRole(Member member, String RoleID);
static void senWebHookMessage(String webHookLink, WebhookEmbedBuilder builder);
```

### Use
```java
// Styling
EmbedBuilder embedBuilder = new EmbedBuilder();
embedBuilder.setColor(ServerUtil.GREEN);

// Check
boolean check = hasRole(member, LocalData.getRoleID("someRole"));

// Webhook
WebhookBuilder ...;
sendWebHookMessage(LocalData.getWebhookLink("webhook"), builder);
```