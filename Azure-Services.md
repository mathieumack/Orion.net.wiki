## Azure Services  

This page will help you to create and adjust the different Azure Services used in Orion.net :  
* [Publish the Application](#publish-the-application)  
* [Cache Redis](#cache-redis)  
* [Azure Cache for Redis](#azure-for-redis)  
* [Authentication with Azure Active Directory](#authentication-with-azure-active-directory)  
* [Azure Key Vault](#azure-key-vault)  
    
If you want to disable one or more Azure Services, you will need to modify the [[Edit Configuration|Edit Configuration]].  

***
  
### Publish the Application  
  
Settings to configure on your **App Service** in **Azure Portal**.  
  
1. Environmental Parameter :  
  
    In **Settings** -> **Configuration** : Add a **New Application Setting** : "ASPNETCORE_ENVIRONMENT" : "Development"  
    This environmental parameter is locally present in _lauchSettings.json_, but the file will be ignored at the publication. So you need to add it manually.  
  
2. Activate the Identity of the application :  
  
    In **Settings** -> **Identity** : Activate **Status** to **On**. 
   
    Once the system assigned managed identity is enabled, this resource will be registered with Azure Active Directory. After being registered, you can control its access to other services like storage accounts. [For more details](http://go.microsoft.com/fwlink/?LinkId=854449)  
  
***  

### Cache Redis
  
For a local solution, you don't need to use Azure Cache for Redis.  
  
Install a server Redis : [link to Release](https://github.com/MicrosoftArchive/redis/releases).  
In this case, the connection string in the Key Vault will be Redis Server's URL. (See [Azure Key Vault](#azure-key-vault) for more details)  
  
You don't have to use Redis at all, see [Disable Redis](https://github.com/mathieumack/Orion.net/wiki/Edit-Configuration#disable-redis)
  
***  

### Azure Cache for Redis

In **Portal Azure** :  
  
1. Create a **New Ressource** -> Select **Azure Cache for Redis**  
  
    Name it and put it in the same Ressource Group as your other Azure services.

2. The connection string is in **Settings** -> **Access Keys**  
  
    This connection string will be put in a secret in the Key Vault. (See [Azure Key Vault](#azure-key-vault) for more details)  
  
***  
  
### Authentication with Azure Active Directory
  
In **Portal Azure**, go to your **Active Directory**.  
  
1. In **Manage** -> **App Registrations** -> Add a **New Registration**  
  
    * Enter your application name  
    * Select the account types authorized for the Authentication  
    * Add a Redirect URL : the URI of your application ending with _/Home/Index_  
          
        Be careful, the URI of your application should be exactly the same as the Redirect URL from the first _https_ to the last _/_.  
        For example if the app's URI is _https://localhost:1234_, then the CallBack URI will be _https://localhost:1234/Home/Index_.  
_http://localhost:1234/Home/Index_ and _https://localhost:1234/Home/Index/_ will not work unless you change the **CallBackPath** in _appSettings.json_ to match it.  
  
2. Still in **App Registrations** -> Select your own app  
  
    In **Overview**, you will have access to your _ClientId_ and _TenantId_. You will need to add them in your secrets in Key Vault. (See [Azure Key Vault](#azure-key-vault) for more details)  
  
3. In **Manage** -> **Authentication**  
  
    You will find your **Redirect URI** and the **Supported Account Types**.  
    In **Implicite Grant**, check **ID tokens**.  
  
***  
  
### Azure Key Vault  
  
1. **Create an Azure Key Vault** :  [Link to documentation azure to create a Key Vault](https://docs.microsoft.com/fr-fr/azure/key-vault/quick-create-portal)  
  
2. **Add the secrets needed** by Orion.net :  
  
    * For Azure SignalR Service :  
        "signalr" = "Endpoint=https://AppName.service.signalr.net;AccessKey=Key;Version=1.0;"  
    * For Redis :  
        "redis" = "CacheName.redis.cache.windows.net:6380,password=Key,ssl=True,abortConnect=False"  
        (Cache Redis for Azure **or** Local Redis server's URL (_example : https://localhost:6379_))  
    * For Authentification with Azure Active Directory :  
        "AADTenantId" = "tenantId"  
        "AADClientId" = "clientId"  
  
3. **Garant access** for the application :  
  
    In **Azure Portal**, on the Key Vault page you just created, click on **Access Policies** in the Section **Settings**.  

    Click on **Add a new Policy** :  In **Select Principal** search for your application. If you can't find it, please see 
    [Publish the Application](#publish-the-application) to enable the application identity.  
    Give your application at least the possibility to get secrets from the Key Vault.  
  
4. In _Program.cs_, put the **DNS Name** of your Key Vault in the variable _keyVaultEndpoint_ located in the region _Key Vault_ :  
  
    `var keyVaultEndpoint = "https://<name>.vault.azure.net/";`  


***  