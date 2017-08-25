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

With ASP.NET MVC5 integration, the default way of associating validators with their underlying model types was using the `ValidatorAttribute`. This is still possible with the ASP.NET Core integration, but the default and recommended method is to use ASP.NET Core's built-in IoC container. 

You can use the AddFromAssemblyContaining method to automatically register all validators with the ServiceProvider.

```
services.AddMvc()
  .AddFluentValidation(fv => fv.RegisterValidatorsFromAssemblyContaining<MyValidator>());
```

...alternatively you can use the `RegisterValidatorsFromAssemblyContaining(type)` or `RegisterValidatorsFromAssembly(Assembly)` methods.

If you still want to use attributes (or another custom validator factory), you can use the `ValidatorFactory` property of the configuration:

```
services.AddMvc().AddFluentValidation(fv=> {
    fv.ValidatorFactoryType = typeof(AttributedValidatorFactory);
});
```

## Validator customization

The downside of using this automatic integration is that you don’t have access to the validator directly which means that you don’t have as much control over the validation processes compared to running the validator manually.

You can use the CustomizeValidatorAttribute to configure how the validator will be run. For example, if you want the validator to only run for a particular ruleset then you can specify that ruleset name by attributing the parameter that is going to be validated:

```csharp
public ActionResult Save([CustomizeValidator(RuleSet="MyRuleset")] Customer cust) {
  // ...
}
```

This is the equivalent of specifying the ruleset if you were to pass a ruleset name to a validator:

```csharp
var validator = new CustomerValidator();
var customer = new Customer();
var result = validator.Validate(customer, ruleSet: "MyRuleset");
```

The attribute can also be used to invoke validation for individual properties:

```csharp
public ActionResult Save([CustomizeValidator(Properties="Surname,Forename")] Customer cust) {
  // ...
}
```
…which would be the equivalent of specifying properties in the call to validator.Validate:

```csharp
var validator = new CustomerValidator();
var customer = new Customer();
var result = validator.Validate(customer, properties: new[] { "Surname", "Forename" });
```

## Validator Interceptors

You can further customize this process by using an interceptor. An interceptor has to implement the IValidatorInterceptor interface from the FluentValidation.Mvc namespace:

```csharp
public interface IValidatorInterceptor {
    ValidationContext BeforeMvcValidation(ControllerContext controllerContext, ValidationContext validationContext);
 
    ValidationResult AfterMvcValidation(ControllerContext controllerContext, ValidationContext validationContext, ValidationResult result);
}
```

This interface has two methods – BeforeMvcValidation and AfterMvcValidation. If you implement this interface in your validator classes then these methods will be called as appropriate during the MVC validation pipeline.

BeforeMvcValidation is invoked after the appropriate validator has been selected but before it is invoked. One of the arguments passed to this method is a ValidationContext that will eventually be passed to the validator. The context has several properties including a reference to the object being validated. If we want to change which rules are going to be invoked (for example, by using a custom ValidatorSelector) then we can create a new ValidationContext, set its Selector property, and return that from the BeforeMvcValidation method.

Likewise, AfterMvcValidation occurs after validation has occurs. This time, we also have a reference to the result of the validation. Here we can do some additional processing on the error messages before they’re added to modelstate.

As well as implementing this interface directly in a validator class, we can also implement it externally, and specify the interceptor by using a CustomizeValidatorAttribute on an action method parameter:

```csharp
public IActionResult Save([CustomizeValidator(Interceptor=typeof(MyCustomerInterceptor))] Customer cust) {
 //...
}
```

In this case, the interceptor has to be a class that implements IValidatorInterceptor and has a public, parameterless constructor. The advantage of this approach is that your validators don’t have to be in an assembly that directly references AspNetCore directly.

Note that this is considered to be an advanced scenario. Most of the time you probably won’t need to use an interceptor, but the option is there if you want it.

## Specifying a RuleSet for client-side messages

If you’re using rulesets alongside ASP.NET MVC, then you’ll notice that by default FluentValidation will only generate client-side error messages for rules not part of any ruleset. You can instead specify that FluentValidation should generate clientside rules from a particular ruleset by attributing your controller action with a RuleSetForClientSideMessagesAttribute:

```
[RuleSetForClientSideMessages("MyRuleset")]
public IActionResult Index() {
   return View(new PersonViewModel());
}
```