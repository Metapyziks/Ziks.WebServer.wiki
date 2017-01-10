# StaticFileController

### Summary
Basic  that can serve resources from the filesystem.



### Constructors
* public **[[StaticFileController|Ziks.WebServer.StaticFileController.StaticFileController.1]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] rootPath, [[String[]|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] extensionWhitelist );

### Methods
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Get|Ziks.WebServer.StaticFileController.Get]]**(  );
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ToString|Ziks.WebServer.StaticFileController.ToString]]**(  );

### Properties
* public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[ActionMatcher|Ziks.WebServer.StaticFileController.ActionMatcher]]** { get; set; }
* public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[ControllerMatcher|Ziks.WebServer.StaticFileController.ControllerMatcher]]** { get; set; }
* public [[List&lt;string&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ExtensionWhitelist|Ziks.WebServer.StaticFileController.ExtensionWhitelist]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HasEntityBody|Ziks.WebServer.StaticFileController.HasEntityBody]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HasFormData|Ziks.WebServer.StaticFileController.HasFormData]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsAlive|Ziks.WebServer.StaticFileController.IsAlive]]** { get; set; }
* public [[DateTime|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[LastRequestTime|Ziks.WebServer.StaticFileController.LastRequestTime]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[RootPath|Ziks.WebServer.StaticFileController.RootPath]]** { get; set; }
* public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[UrlMatcher|Ziks.WebServer.StaticFileController.UrlMatcher]]** { get; set; }
* public [[UrlSegmentCollection|Ziks.WebServer.UrlSegmentCollection]] **[[UrlSegments|Ziks.WebServer.StaticFileController.UrlSegments]]** { get; set; }

### Fields
* public [[float|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[DefaultPriority|Ziks.WebServer.StaticFileController.DefaultPriority]]**;
