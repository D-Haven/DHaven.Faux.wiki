One of the most common ways of using DHaven.Faux will be in your microservices that also make use of Dependency Injection.  It's pretty easy to do since we provide what's necessary to work with the standard setup.  For DHaven.Faux, you'll need the following:

````
public void ConfigureServices(IServiceCollection services)
{
    // register all your other services like....
    services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);
    // register DHaven.Faux
    services.AddFaux(Configuration);
}
````

Then for Hystrix and Discovery support (i.e. to register your microservice) you'll need the following in your `IApplicationBuilder` set up:

````
public void Configure(IApplicationBuilder app, IHostingEnvironment env)
{
    // Register all your other services and app builder like MVC, etc.
    // Needed for services being registered
    app.UseDiscoveryClient();
    app.UseHystrixRequestContext();
}
````

All you need to do to use your services at this point declare the dependency like you normally would, for example:

````
public MyController(IFortuneService fortunes)
{
    this.fortunes = fortunes;
}
````