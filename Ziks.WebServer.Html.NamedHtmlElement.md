# NamedHtmlElement

### Summary
Represents a HTML tag with a name and optionally a set of attributes.



### Constructors
* public **[[NamedHtmlElement|Ziks.WebServer.Html.NamedHtmlElement.NamedHtmlElement.1]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] name, [[Expression`1[]|System.Linq.Expressions.Expression`1[[Ziks.WebServer.Html.AttribFunc, Ziks.WebServer, Version=0.1.6219.21376, Culture=neutral, PublicKeyToken=null]]]] attribs );

### Methods
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Add|Ziks.WebServer.Html.NamedHtmlElement.Add]]**( [[HtmlAttribute|Ziks.WebServer.Html.HtmlAttribute]] attrib );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Serialize|Ziks.WebServer.Html.NamedHtmlElement.Serialize]]**( [[IHtmlSerializer|Ziks.WebServer.Html.IHtmlSerializer]] serializer );
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[ToString|Ziks.WebServer.Html.NamedHtmlElement.ToString]]**(  );

### Properties
* public [[IEnumerable&lt;HtmlAttribute&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Attributes|Ziks.WebServer.Html.NamedHtmlElement.Attributes]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[AttributeString|Ziks.WebServer.Html.NamedHtmlElement.AttributeString]]** { get; set; }
* public [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Name|Ziks.WebServer.Html.NamedHtmlElement.Name]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[TrailingSlash|Ziks.WebServer.Html.NamedHtmlElement.TrailingSlash]]** { get; set; }
