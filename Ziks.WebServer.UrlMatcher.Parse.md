# Parse
## Method
public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[Parse|Ziks.WebServer.UrlMatcher.Parse]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] prefix );

### Summary
Parses a URL prefix to a URL prefix matcher. Path segments can be either plain strings or
named capture groups (see examples).


### Example
```csharp
Simple prefix matching URLs starting with "/foo/bar":

var matcher = UrlMatcher.Parse("/foo/bar");
```

