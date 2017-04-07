## Integration with ASP.NET Core

As of version 6.4, FluentValidation provides integration with ASP.NET Core. 

ASP.NET Core integration is very similar to the [[MVC 5 integration|h. ASP.NET MVC 5 integration]], with a few differences. Firstly, you need to reference the `FluentValidation.AspNetCore` dll (available via nuget) rather than FluentValidation.MVC. 

Configuration of FluentValidation for .NET core can be done in the application startup routine by calling the `AddFluentValidation` extension method, which is available off the `AddMvc` configuration method (requires the FluentValidation.AspNetCore namespace to be imported):

```
public void ConfigureServices(IServiceCollection services)
{
    services.AddMvc(setup => {
      //...mvc setup...
    }).AddFluentValidation();
}
```

With ASP.NET MVC5 integration, the default way of associating validators with their underlying model types was using the `ValidatorAttribute`. This is still possible with the ASP.NET Core integration, but the default and recommended method is to use ASP.NET Core's built-in IoC container. To automatically register all validators with the container, you can use the AddFromAssemblyContaining method to point the registrar at the assembly containing your validator classes:

```
services.AddMvc().AddFluentValidation(fv => fv.RegisterValidatorsFromAssemblyContaining<MyValidator>());
```

...alternatively you can use the `RegisterValidatorsFromAssemblyContaining(type)` or `RegisterValidatorsFromAssembly(Assembly)` methods.

If you still want to use attributes (or another custom validator factory), you can use the `ValidatorFactory` property of the configuration:

```
services.AddMvc().AddFluentValidation(fv=> {
    fv.ValidatorFactoryType = typeof(AttributedValidatorFactory);
});
```

TODO: Clientside config