## Configuration Options  
  
This project used by default Azure SignalR Service, Azure Active Directory, Cache Redis for Azure and Authentification. This configuration can be modify by altering _Startup.cs_.  

***

### Disable the Authentification  
  
Comment the region Authentification with Azure Active Directory in the method **ConfigureServices** :  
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
  
And comment the second region Authentification in the method **Configure** :  
                `app.UseAuthentication();`

***

### Disable SignalR Service Azure  
  
Comment the line below in the region Signalr in the method **ConfigureServices** :  
                `services.AddSignalR().AddAzureSignalR(Configuration["signalr"]);`  
  
And uncomment the line below in the same section :  
                `services.AddSignalR();`
  
***
  
### Disable Cache Redis for Azure

The only alteration to make is not in the code. The connection string contained in Key Vault should by change from the connection string Cache Redis for Azure to the url used by a local Redis server, such as https://localhost:6379 .  