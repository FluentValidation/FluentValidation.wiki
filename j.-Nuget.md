## NuGet Packages are available

### FluentValidation
The core FluentValidation assembly available either for .NET 4.0/4.5 or as a portable class library for Silverlight and Windows Phone 8.1 

```
Install-Package FluentValidation
```

### FluentValidation.AspNetCore
Integration for ASP.NET Core MVC. 

```
Install-Package FluentValidation.AspNetCore -pre
```


### FluentValidation.Mvc5
Integration for ASP.NET MVC 5

```
Install-Package FluentValidation.Mvc5
```

### FluentValidation.WebApi
Integration for ASP.NET Web API 2

```
Install-Package FluentValidation.WebApi
```

## Signed Packages 

Older versions of FluentValidation (prior to 6.4) are available as signed packages too. Note that these are considered legacy and will not be updated going forward:

* FluentValidation-Signed
* FluentValidation.Mvc5-signed

As an alternative to using the signed packages, please use the unsigned package in conjunction with the StrongNamer package: https://www.nuget.org/packages/StrongNamer/ ...which will automatically sign any unsigned nuget packages. 
