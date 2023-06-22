# Description
Everything about managing Database Connections, writting SQL and making SQLRequests.

## ConnectionPool
The ConnectionPool class is a pool of Connection objects that can be used to connect to a database. It provides a way to manage a group of connections to a database and ensure that connections are always available for use. This is especially useful when there are multiple threads or processes that need to access the database simultaneously.
> **HINT:** For UtilBuilder, the credentials need to be set in the config.properties (db_url, db_username, db_password, db_poolsize)

### Fields
|Name|type|description|
|-|-|-|
|LOGGER|static _Logger_|Log4J Logger, for intern use|
|databaseUrl|_String_|URL of the database to connect to|
|username|_String_|Username to use when connecting to the database|
|password|_String_|Password to use when connecting to the database|
|maxPoolSize|_int_|Maximum number of connections that can be stored in the pool|
|connNum|_int_|Number of connections currently in the pool|
|SQL_VERIFYCONN|static _String_|Verif a valid connection - "SELECT 1"|
|freePool|_Deque(Connection)_|Currently unused Connections|
|occupiedPool|_Set<Connection>_|Currently used Connections|
|DRIVER_MYSQL|static _String_|Driver name for MySQL Database|

### Methods
```java
// Essential (once)
static void registerDriver(String driver);

// Constructor
ConnectionPool(String databaseUrl, String username, String password, int MaxSize);

// Access
synchronized Connection getConnection();
synchronized void returnConnection(Connection conn);
```

### Use
> A ConnectionPool will be automatically created for the JDAUtil, with the call of UtilBuilder.addDatabase();
```java
// Register Driver
ConnectionPool.registerDriver(ConnectionPool.DRIVER_MYSQL);

// Creation
ConnectionPool pool = new ConnectionPool("url","username","password",3);

// Get and return Connection
Connection conn = pool.getConnection();
    // do work ...
pool.returnConnection(conn);
```
> **HINT:** Dont forget to return your connection, after finishing the request

## SQLRequest
The SQLRequest class is a utility class for executing SQL queries and commands on a database. It relies on the Apache Commons DbUtils library for handling database connections and executing SQL statements. The class is initiated with a ConnectionPool object, which it uses to obtain database connections for executing SQL statements. The user need to request a connection and return it as well with the SQLRequest#close() funtion.

### Fields
|Name|type|description|
|-|-|-|
|LOGGER|static _Logger_|Log4J Logger, for intern use|
|POOL|static _ConnectionPool_|The Database ConnectionPool|
|conn|_Connection_|The currently used connection|

### Methods
```java
// Essential (once)
static void init(ConnectionPool pool);

// Request (T defines the result class)
static SQLRequest create();
SQLRequest connect();
SQLRequest execute(String sql);
<T> SQLRequest result(String sql, Class<T> cls, List<T> retval);
<T> SQLRequest result(String sql, Class<T> cls, Result<T> retval);
void close();

// One-Liner (T defines the result class)
static <T> List<T> runList(String sql, Class<T> cls);
static <T> Result<T> runSingle(String sql, Class<T> cls);
static <T> Result<T> runScalar(String sql, Class<T> cls);
static void run(String sql);
```
> **HINT:** When using custom classes, it is important to write the field names exactly as they appear in the corresponding database table you are accessing. Additionally, make sure to provide a default constructor for your custom class.

### Use
```java
// Directly
SQLRequest request = new SQLRequest();
request.connect();
List<String> retval = new ArrayList<>(); // Result
request.result("SELECT * FROM table", String.class, retval);
request.close();

// Convenience (same)
List<String> retval = SQLRequest.runList("SELECT * FROM table", String.class); // Result
```

## FluentSqlBuilder
The FluentSqlBuilder class is a utility for building SQL queries in a fluent and readable manner. It allows you to easily construct complex SQL queries by chaining together method calls that correspond to different clauses in the query.

The class defines several static constants that can be used to specify common values in SQL queries, such as comparison operators, sorting directions, and the NULL value.

### Fields
|Name|type|description|
|-|-|-|
|serialVersionUID|static _long_|Serializable ID|
|EQUAL|static _String_|Variable for equal (example 1 EQUAL 1)|
|GREATER|static _String_|Variable for greater (example 2 GREATER 1)|
|LESSER|static _String_|Variable for less (example 1 LESSER 2)|
|GREATER_EQUAL|static _String_|Variable for equal or greater than (example 1 >= 1)|
|LESSER_EQUAL|static _String_|Variable for equal or less than (example  2 <= 2)|
|ASC|static _String_|Variable for ascented order|
|DESC|static _String_|Variable for decented order|
|NULL|static _String_|Variable for NULL object|
|DISTINCT|static _String_|Variable for distinct values|
|LEFT_JOIN|static _String_|Variable for left joined tables|
|RIGHT_JOIN|static _String_|Variable for right joined tables|
|INNER_JOIN|static _String_|Variable for inner joined tables|
|CROSSJOIN|static _String_|Variable for cross joined tables|
|sql|_StringBuilder_|The currently building sql string|

### Methods
```java
// Constructor
static FluentSqlBuilder create();

// Convinience
FluentSqlBuilder UPDATE_CHAIN(String table, List<String> columns, List<String> values);

// Starter
FluentSqlBuilder SELECT(String... columns);
FluentSqlBuilder SELECT_DISTINCT(String column);
FluentSqlBuilder UPDATE(String... tables);
FluentSqlBuilder DELETE(String... tables);
FluentSqlBuilder INSERT(String table, String... values);

// Middle
FluentSqlBuilder FROM(String... tables);
FluentSqlBuilder CALL(String function);
FluentSqlBuilder SET(String... changes);
FluentSqlBuilder ORDER(String order);
FluentSqlBuilder ORDER(String order, String sort);
FluentSqlBuilder ORDER(String function, String sort, String... functionArgs);
FluentSqlBuilder LIMIT(int limit);
FluentSqlBuilder WHERE(String... conditions);
FluentSqlBuilder AND();
FluentSqlBuilder OR();
FluentSqlBuilder NOT();
FluentSqlBuilder APPEND(); // Add custom sql

// Extra
String VALUE(String... value);
String COUNT(String column, String extra);
String TABLE_COLUMNS(String table, String... columns);
String CONDITION(String column, String operator, String value);
String FUNCTION(String function, String... args);
String JOIN(String table_1, String join, String table_2);
String JOIN(String table_1, String join, String table_2, String column_1, String operator, String column_2);
String AND(String column, String operator);
String AND(String column, String operator, String value);
String OR(String column, String operator);
String OR(String column, String operator, String value);
String STR(String value);
String AS(String table, String name);
String asSubQuery();

// End
String toString();
```

### Use
```java
// Create a new FluentSqlBuilder instance
FluentSqlBuilder builder = FluentSqlBuilder
    .create()
    .INSERT("users", FluentSqlBuilder.VALUE("John Doe", 25, "john.doe@gmail.com"))
    .APPEND("ON DUPLICATE KEY UPDATE name = name");

String sql = builder.toString();
```