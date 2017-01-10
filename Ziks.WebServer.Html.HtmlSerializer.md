# HtmlSerializer

### Summary
Default basic implementation of a .



### Constructors
* public **[[HtmlSerializer|Ziks.WebServer.Html.HtmlSerializer.HtmlSerializer.1]]**( [[TextWriter|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] writer, [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] ownsWriter );

### Methods
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[BeginBlock|Ziks.WebServer.Html.HtmlSerializer.BeginBlock]]**( [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] allowIndentation );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Close|Ziks.WebServer.Html.HtmlSerializer.Close]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[EndBlock|Ziks.WebServer.Html.HtmlSerializer.EndBlock]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[SuggestNewline|Ziks.WebServer.Html.HtmlSerializer.SuggestNewline]]**(  );
* public [[void|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[Write|Ziks.WebServer.Html.HtmlSerializer.Write]]**( [[string|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] value );

### Properties
* public [[TextWriter|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[BaseWriter|Ziks.WebServer.Html.HtmlSerializer.BaseWriter]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[IndentationWidth|Ziks.WebServer.Html.HtmlSerializer.IndentationWidth]]** { get; set; }
* public [[int|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[MaxLineWidth|Ziks.WebServer.Html.HtmlSerializer.MaxLineWidth]]** { get; set; }
* public [[bool|https://msdn.microsoft.com/en-us/library/ya5y69ds.aspx]] **[[OwnsWriter|Ziks.WebServer.Html.HtmlSerializer.OwnsWriter]]** { get; set; }
