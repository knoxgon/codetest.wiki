Welcome to the codetest wiki!

```go
/*
   Retrieves the iso2 representation of countries with
   its IBAN length. Each country has a fixed length of an IBAN
   The return value is a map[string]int
*/
func getIbanCodes() map[string]int
```

```go
/*
   The functions performs a basic check for the first 4 digits;
   (iso2 and check digit numbers) and the minimum length of the given IBAN.
   The return value of a boolean (bool)
*/
func controlIso2AndLength(iban string) bool
```


```go
/*
   Converts given rune (char) to a base36 representation.
   Only valid for A-Z and 0-9
   The return value is int64
*/
func charToIso7064(char rune) int64
```

```go
/*
   Converts and returns whether or not the given IBAN is valid.
   Return type is a boolean (bool)
*/
func ControlIban(iban string) bool
```