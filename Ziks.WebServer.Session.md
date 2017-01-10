# Session

### Summary
Used to associate any requests from the same client within the same session. Contains
a  so that extra state can be associated with a session.



### Methods
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[MatchesRequest|Ziks.WebServer.Session.MatchesRequest]]**( [[HttpListenerRequest|System.Net.HttpListenerRequest]] request );

### Properties
* public [[ComponentCollection|Ziks.WebServer.ComponentCollection]] **[[Components|Ziks.WebServer.Session.Components]]** { get; set; }
* public [[Guid|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Guid|Ziks.WebServer.Session.Guid]]** { get; set; }
* public [[IPAddress|System.Net.IPAddress]] **[[RemoteAddress|Ziks.WebServer.Session.RemoteAddress]]** { get; set; }
