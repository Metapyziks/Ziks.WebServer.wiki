# ControllerMap

### Summary
Controls a mapping of s to  constructors.



### Methods
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.ControllerMap.Add]]**( [[Assembly|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] assembly );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.ControllerMap.Add]]**( [[UrlMatcher|Ziks.WebServer.UrlMatcher]] matcher, [[float|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] priority );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.ControllerMap.Add]]**( [[UrlMatcher|Ziks.WebServer.UrlMatcher]] matcher, [[float|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] priority, [[Func&lt;TController&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] ctor );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.ControllerMap.Add]]**( [[UrlMatcher|Ziks.WebServer.UrlMatcher]] matcher, [[Func&lt;TController&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] ctor );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.ControllerMap.Add]]**( [[UrlMatcher|Ziks.WebServer.UrlMatcher]] matcher, [[float|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] priority, [[Type|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] controllerType, [[Func&lt;Controller&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] ctor );
* public [[IEnumerable&lt;Controller&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[GetMatching|Ziks.WebServer.ControllerMap.GetMatching]]**( [[Session|Ziks.WebServer.Session]] session, [[HttpListenerRequest|System.Net.HttpListenerRequest]] request );
