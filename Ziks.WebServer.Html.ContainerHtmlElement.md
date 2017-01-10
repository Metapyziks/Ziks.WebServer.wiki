# ContainerHtmlElement

### Summary
Represents a named HTML tag that can contain nested elements.



### Constructors
* public **[[ContainerHtmlElement|Ziks.WebServer.Html.ContainerHtmlElement.ContainerHtmlElement.1]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] name, [[Expression`1[]|System.Linq.Expressions.Expression`1[[Ziks.WebServer.Html.AttribFunc, Ziks.WebServer, Version=0.1.6219.21376, Culture=neutral, PublicKeyToken=null]]]] attribs );

### Methods
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.Html.ContainerHtmlElement.Add]]**( [[HtmlElement|Ziks.WebServer.Html.HtmlElement]] htmlElement );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.Html.ContainerHtmlElement.Add]]**( [[Action|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] action );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Serialize|Ziks.WebServer.Html.ContainerHtmlElement.Serialize]]**( [[IHtmlSerializer|Ziks.WebServer.Html.IHtmlSerializer]] serializer );
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ToString|Ziks.WebServer.Html.ContainerHtmlElement.ToString]]**(  );

### Properties
* public [[IEnumerable&lt;HtmlAttribute&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Attributes|Ziks.WebServer.Html.ContainerHtmlElement.Attributes]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[AttributeString|Ziks.WebServer.Html.ContainerHtmlElement.AttributeString]]** { get; set; }
* public [[IEnumerable&lt;HtmlElement&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Children|Ziks.WebServer.Html.ContainerHtmlElement.Children]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Name|Ziks.WebServer.Html.ContainerHtmlElement.Name]]** { get; set; }
* public [[IEnumerable&lt;NamedHtmlElement&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[NamedChildren|Ziks.WebServer.Html.ContainerHtmlElement.NamedChildren]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[TrailingSlash|Ziks.WebServer.Html.ContainerHtmlElement.TrailingSlash]]** { get; set; }
