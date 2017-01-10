# ControllerActionException

### Summary
An exception thrown while handling a HTTP request routed to a 
action method.



### Constructors
* public **[[ControllerActionException|Ziks.WebServer.ControllerActionException.ControllerActionException.1]]**( [[HttpListenerRequest|System.Net.HttpListenerRequest]] request, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] handled, [[HttpStatusCode|System.Net.HttpStatusCode]] statusCode, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] message );
* public **[[ControllerActionException|Ziks.WebServer.ControllerActionException.ControllerActionException.2]]**( [[HttpListenerRequest|System.Net.HttpListenerRequest]] request, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] handled, [[HttpStatusCode|System.Net.HttpStatusCode]] statusCode, [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] message, [[Exception|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] inner );

### Properties
* public [[IDictionary|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Data|Ziks.WebServer.ControllerActionException.Data]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HelpLink|Ziks.WebServer.ControllerActionException.HelpLink]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HResult|Ziks.WebServer.ControllerActionException.HResult]]** { get; set; }
* public [[Exception|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[InnerException|Ziks.WebServer.ControllerActionException.InnerException]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Message|Ziks.WebServer.ControllerActionException.Message]]** { get; set; }
* public [[HttpListenerRequest|System.Net.HttpListenerRequest]] **[[Request|Ziks.WebServer.ControllerActionException.Request]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[RequestHandled|Ziks.WebServer.ControllerActionException.RequestHandled]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Source|Ziks.WebServer.ControllerActionException.Source]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[StackTrace|Ziks.WebServer.ControllerActionException.StackTrace]]** { get; set; }
* public [[HttpStatusCode|System.Net.HttpStatusCode]] **[[StatusCode|Ziks.WebServer.ControllerActionException.StatusCode]]** { get; set; }
* public [[MethodBase|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[TargetSite|Ziks.WebServer.ControllerActionException.TargetSite]]** { get; set; }
