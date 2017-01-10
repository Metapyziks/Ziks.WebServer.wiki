# HtmlDocumentHelper

### Summary
Helper static class containing types and methods that aid in HTML document creation.



### Methods
* public [[NamedHtmlElement|Ziks.WebServer.Html.NamedHtmlElement]] **[[doctype|Ziks.WebServer.Html.HtmlDocumentHelper.doctype]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] value );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Echo|Ziks.WebServer.Html.HtmlDocumentHelper.Echo]]**( [[HtmlElement[]|Ziks.WebServer.Html.HtmlElement]] htmlElements );
* public [[Action|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Foreach|Ziks.WebServer.Html.HtmlDocumentHelper.Foreach]]**( [[IEnumerable&lt;T&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] items, [[Func&lt;T, HtmlElement&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] selector );
* public [[Action|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Foreach|Ziks.WebServer.Html.HtmlDocumentHelper.Foreach]]**( [[IEnumerable&lt;T&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] items, [[Action&lt;T&gt;|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] action );
* public [[Action|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[If|Ziks.WebServer.Html.HtmlDocumentHelper.If]]**( [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] condition, [[HtmlElement|Ziks.WebServer.Html.HtmlElement]] htmlElement );

### Properties
* public [[NamedHtmlElement|Ziks.WebServer.Html.NamedHtmlElement]] **[[br|Ziks.WebServer.Html.HtmlDocumentHelper.br]]** { get; set; }
* public [[EntityHtmlElement|Ziks.WebServer.Html.EntityHtmlElement]] **[[nbsp|Ziks.WebServer.Html.HtmlDocumentHelper.nbsp]]** { get; set; }
