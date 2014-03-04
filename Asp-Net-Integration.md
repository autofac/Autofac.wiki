The ASP.NET stack has grown a lot since the original web forms days. 

Autofac has integration for:
- [[Web Forms|Web-Forms-Integration]]
- [[MVC|Mvc-Integration]]
- [[WebAPI|Web-Api-Integration]]

Each of those respective pages explains how to integrate with that application type.

The integration is designed so it should allow multiple application types to coexist, just like ASP.NET. If you have a mixed web forms/MVC app, you can use Autofac using both integration types if you follow the instructions found in both pages.

[There are example applications in the Autofac source tree](https://github.com/autofac/Autofac/tree/master/Examples) showing how things work. While each integration page includes code snippets to get you on your way, [if you'd like to see a working example, take a moment to browse the example source.](https://github.com/autofac/Autofac/tree/master/Examples)