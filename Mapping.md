# Description
The utility classes provided in this package aim to simplify the management of multi-key identifiers and command handling.

## CommandMapper
The CommandMapper class is a utility for parsing a string input into a primary command and a list of sub-commands.<br><br>It provides methods for checking the presence of a primary and sub-command, getting the primary and sub-commands, and getting the sizes of the sub-command list and the entire input string.

### Fields
|Name|type|description|
|-|-|-|
|primary|_String_|Primary Commands String|
|sub|_List(String)_|List of sub commands|

### Methods
```java
// Constructor
CommandMapper(String input);

// Checks
boolean isPresent(); // Primary
boolean isSubPresent(); // Subs

// Getter
String getPrimary();
String getSub(int index);

// Size
int totalSize();
int subSize();
```

### Use
```java
// Original Event ("/slash sub1 sub2 sub3")
SlashCommandInteractionEvent event;

// Creation (Check JDA Documentation for the event)
CommandMapper slashCommad = new CommandMapper(event.getName());

// Check if valid
boolean valid = slashCommand.isPresent();

// Get Commands
String primary = slashCommand.getPrimary();
String sub = slashCommand.getSub(2); // "sub3"
```

## MultiKeyMap
The MultiKeyMap class is a generic implementation of a map that allows multiple keys to be associated with a single value. It extends the Map interface and provides methods for adding, removing, and accessing elements in the map.
> **HINT:** Generic Class (K, V)

### Fields
|Name|type|description|
|-|-|-|
|map|_Map(K, V)_|The underlying map implementation used by the MultiKeyMap class|
|reverseMap|_Map(V, List(K))_|A reverse mapping from values to lists of keys|

### Methods
```java
// Contstructor
MultiKeyMap();

// Check
size();
isEmpty();
containsKey();
containsValue();

// Access
V get(Object key);
V put(K key, V value);
V remove(Object key);
void putAll(Map<? extends K, ? extends V> m);

// Getter
Set<K> keySet();
Collection<V> values();
Set<Entry<K, V>> entrySet();
List<K> getKeys(V value);

// Extra
void clear();
```

### Use
```java
// Creation
MultiKeyMap<String, String> map = new MultiKeyMap<>();

// Fill
map.put("player","<pause:...>");
map.put("player","<play:...>");
map.put("player","<stop:...>");
map.put("player","<skip:...>");

// Get
String result = map.get("<stop:...>");
```