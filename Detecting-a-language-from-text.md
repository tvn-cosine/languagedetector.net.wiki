## How to extract a language
1. ### Example 1 

```c#
ILanguageDetector languageDetector = new LanguageDetector();
languageDetector.LoadProfile(@"~/profiles/");
var language = languageDetector.Detect("This is a test to test the language."); 
```