# UrlMatcher

### Summary
Base class for types that test if a given  matches some condition. Used
for routing HTTP requests to action methods in  instances.



### Methods
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[CompareTo|Ziks.WebServer.UrlMatcher.CompareTo]]**( [[UrlMatcher|Ziks.WebServer.UrlMatcher]] other );
* public [[UrlSegmentCollection|Ziks.WebServer.UrlSegmentCollection]] **[[GetSegments|Ziks.WebServer.UrlMatcher.GetSegments]]**( [[Uri|System.Uri]] uri, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] startIndex );
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IsMatch|Ziks.WebServer.UrlMatcher.IsMatch]]**( [[Uri|System.Uri]] uri, [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] startIndex );
* public [[UrlMatcher|Ziks.WebServer.UrlMatcher]] **[[Parse|Ziks.WebServer.UrlMatcher.Parse]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] prefix );

### Properties
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[SegmentCount|Ziks.WebServer.UrlMatcher.SegmentCount]]** { get; set; }
