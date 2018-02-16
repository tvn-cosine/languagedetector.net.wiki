## How to extract a language
1. ### Example 1 

```c#
string profilesPath = @"~/profiles/";
ILanguageDetector languageDetector = new LanguageDetector();
languageDetector.LoadProfile(profilesPath);
var language = languageDetector.Detect("This is a test to test the language."); 
```


2. ### Example 2 

```c#
string profilesPath = @"~/profiles/";
ILanguageDetector languageDetector = new LanguageDetector(profilesPath); 
var language = languageDetector.Detect("This is a test to test the language."); 
```