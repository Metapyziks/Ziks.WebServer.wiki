# Server

### Summary
Wraps a  with a request routing system to methods in instances
of . Also keeps track of client sessions, so that 
instances are persistent over multiple requests by the same client.



### Constructors
* public **[[Server|Ziks.WebServer.Server.Server.1]]**(  );
* public **[[Server|Ziks.WebServer.Server.Server.2]]**( [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] port );

### Methods
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HandleRequest|Ziks.WebServer.Server.HandleRequest]]**(  );
* public [[Task&lt;bool&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[HandleRequestAsync|Ziks.WebServer.Server.HandleRequestAsync]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Run|Ziks.WebServer.Server.Run]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Start|Ziks.WebServer.Server.Start]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Stop|Ziks.WebServer.Server.Stop]]**(  );

### Properties
* public [[ComponentCollection|Ziks.WebServer.ComponentCollection]] **[[Components|Ziks.WebServer.Server.Components]]** { get; set; }
* public [[ControllerMap|Ziks.WebServer.ControllerMap]] **[[Controllers|Ziks.WebServer.Server.Controllers]]** { get; set; }
* public [[HttpListenerPrefixCollection|System.Net.HttpListenerPrefixCollection]] **[[Prefixes|Ziks.WebServer.Server.Prefixes]]** { get; set; }
