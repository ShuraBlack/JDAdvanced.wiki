# Description
Enhance and tailor your user-specific experience by managing the localization of your response texts using this localization package.

## Language

### Fields
|Name|type|descritpion|
|-|-|-|
|LANGUAGES|static _Map(String, Properties)_|Map of all languages|
|DEFAULT_LANGUAGE|static _String_|The default language|

### Methods
```java
// Essential
static boolean setDefaultLanguage(String language);
static boolean loadLanguageFile(String path);

// Getter
static Properties get(String language);
static String get(String language, String code);
static Set<String> getLanguages();
```

### Use
```java
// Load the language files
Language.loadLanguageFile("path/to/language/en.properties");
Language.loadLanguageFile("path/to/another/language/de.properties");

// Set the default language
Language.setDefaultLanguage("en");

// Get the language properties
Properties properties = Language.get("en");

// Gets the text String for the specified language and code
String text = Language.get("en", "code");
```