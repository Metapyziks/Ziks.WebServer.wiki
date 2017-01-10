# Controller

### Summary
Base class for types that contain methods for handling HTTP requests, grouped by a
common URL prefix. Controller instances will persist for each user's session.



### Methods
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[GetEntityBodyString|Ziks.WebServer.Controller.GetEntityBodyString]]**(  );
* public [[NameValueCollection|System.Collections.Specialized.NameValueCollection]] **[[GetFormData|Ziks.WebServer.Controller.GetFormData]]**(  );

### Properties
* public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[ActionMatcher|Ziks.WebServer.Controller.ActionMatcher]]** { get; set; }
* public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[ControllerMatcher|Ziks.WebServer.Controller.ControllerMatcher]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HasEntityBody|Ziks.WebServer.Controller.HasEntityBody]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HasFormData|Ziks.WebServer.Controller.HasFormData]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsAlive|Ziks.WebServer.Controller.IsAlive]]** { get; set; }
* public [[DateTime|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[LastRequestTime|Ziks.WebServer.Controller.LastRequestTime]]** { get; set; }
* public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[UrlMatcher|Ziks.WebServer.Controller.UrlMatcher]]** { get; set; }
* public [[UrlSegmentCollection|Ziks.WebServer.UrlSegmentCollection]] **[[UrlSegments|Ziks.WebServer.Controller.UrlSegments]]** { get; set; }
