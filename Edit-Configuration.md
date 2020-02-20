## Configuration Options  
  
This project used by default Azure SignalR Service, Cache Redis for Azure, Authentification  Azure Active Directory and Azure Key Vault. This configuration can be modify mostly by altering _Startup.cs_.  

* [Disable Redis](#disable-redis)
* [Disable the Authentication](#disable-the-authentication)  
* [Disable SignalR Service Azure](#disable-signalR-service-azure)  
* [Disable Cache Redis for Azure](#disable-cache-redis-for-azure)  
* [Disable Key Vault](#disable-key-vault)  

***

### Disable Redis  
  
In _Startup.cs_ :  
  
Go to the region **CacheManagement** and change the _RedisCache()_ to _LocalCache()_ :  
  
` services.AddSingleton(typeof(ICacheManagement), typeof(RedisCache)); ` 
  
***

### Disable the Authentication  
  
In _Startup.cs_ :  
  
Comment the region **Authentication with Azure Active Directory** in the method **ConfigureServices** :  
`

    //For AAD : get secret values from Key vault for the configuration in appsettings.json
    Configuration["AzureAd:TenantId"] = Configuration["AADTenantId"];
    Configuration["AzureAd:ClientId"] = Configuration["AADClientId"];

    services.AddAuthentication(AzureADDefaults.AuthenticationScheme)
        .AddAzureAD(options => Configuration.Bind("AzureAd", options));

    services.AddMvc(options =>
    {
        var policy = new AuthorizationPolicyBuilder()
            .RequireAuthenticatedUser()
            .Build();
        options.Filters.Add(new AuthorizeFilter(policy));
    }).SetCompatibilityVersion(CompatibilityVersion.Version_3_0);
             `
  
And comment the second region **Authentication** in the method **Configure** :  
  
`    app.UseAuthentication();`

***

### Disable SignalR Service Azure  

In _Startup.cs_ :  
  
Comment the line below in the region **Signalr** in the method **ConfigureServices** :  
  
`    services.AddSignalR().AddAzureSignalR(Configuration["signalr"]);`  
  
And uncomment the line below in the same region :  
  
`    services.AddSignalR();`
  
***
  
### Disable Cache Redis for Azure

There is only one alteration to make :  
* The connection string contained in Key Vault should by change from the connection string Cache Redis for Azure to the URL used by a local Redis server, such as _https://localhost:6379_.  
  
For more informations to set up a local Redis Server, see [Azure Services - Cache Redis](https://github.com/mathieumack/Orion.net/wiki/Azure-Services#cache-redis)  
  
To disable completely Redis and use a Local Cache, see [Disable Redis](#disable-redis)  
  
***  
  
### Disable Key Vault  
  
* Comment code between **//Key Vault //** in _Program.cs_ :  
  
    `
    .ConfigureAppConfiguration((ctx, builder) =>  
            {  
                var keyVaultEndpoint = "https://<KeyVaultName>.vault.azure.net/";  
                if (!string.IsNullOrEmpty(keyVaultEndpoint))  
                {  
                    var azureServiceTokenProvider = new AzureServiceTokenProvider();  
                    var keyVaultClient = new KeyVaultClient(  
                        new KeyVaultClient.AuthenticationCallback(  
                            azureServiceTokenProvider.KeyVaultTokenCallback));  
                    builder.AddAzureKeyVault(  
                        keyVaultEndpoint, keyVaultClient, new DefaultKeyVaultSecretManager());  
                }  
            })`  
  
* Put all the secrets hold by Key Vault in the solution or save them in a _secrets.json_ :  
  
    * In _appSettings.json_, change the values of _TenantId_ and _ClientId_ for the Authentification with Azure Active Directory:  
        `    "TenantId": "key",
    "ClientId": "key",`  
  
    * In _Startup.cs_, comment the two lines below in the region **Authentication with Azure Active Directory**:  
        `            
            Configuration["AzureAd:TenantId"] = Configuration["AADTenantId"];
            Configuration["AzureAd:ClientId"] = Configuration["AADClientId"];`  
  
    * In _Startup.cs_, replace _Configuration["signalr"]_ by the connection string of Azure SignalR Service in the region **SignalR** :  
        `services.AddSignalR().AddAzureSignalR(Configuration["signalr"]);`
    
    * In _BaseDataController.cs_, replace _configuration["redis"]_ by the connection string of the Redis server in the **Constructor** :  
        `return ConnectionMultiplexer.Connect(configuration["redis"]); `  
