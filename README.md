# Publishing an ASP.NET Core Web App Behind Azure Front Door

## Objective

Build an ASP.NET Core web application, publish it to Azure App Service, and place it behind an Azure Front Door and CDN profile with an origin group, route, and Web Application Firewall policy.

## Resources Created

- App Service plan `mycdnwebapp-pla`, Windows, Basic B1, 1 instance, Central US
- Web app `demoappserviceosa`, ASP.NET Core on .NET 10.0, Windows
- Front Door and CDN profile `mycdndemoprofile`, Standard Azure Front Door
- Front Door endpoint `webappdemo` with hostname `webappdemo-dneuagexhnf6gset.z03.azurefd.net`
- Origin group `webappdemovs` targeting the web app over HTTPS port 443
- Web Application Firewall policy in Detection mode

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Test the web app locally

Ran the ASP.NET Core application locally over HTTPS on port 7162 and confirmed the Welcome page loaded before publishing.

![Local web app test](images/02-local-web-app-test.png)

### 2. Publish the web app from Visual Studio

Published the Release configuration for .NET 10 to the `demoappserviceosa` App Service. The publish output confirmed successful deployment, site extension installation, and web app restart.

![Publish web app](images/03-publish-web-app.png)

### 3. Verify the App Service web app

Reviewed `demoappserviceosa` in the Azure Portal and confirmed it was Running on the `mycdnwebapp-pla` Basic B1 Windows plan with its default domain.

![App Service overview](images/04-app-service-overview.png)

### 4. Configure Azure Front Door

Configured `mycdndemoprofile` with the `webappdemo` endpoint, origin group `webappdemovs` pointing to the App Service hostname, the default route, and the Web Application Firewall security policy.

![Front Door endpoint](images/05-front-door-endpoint.png)

## Validation

The Front Door overview showed the endpoint, origin group, route, and security policy provisioned successfully with the profile status Active, confirming the web app was published behind Azure Front Door.

## Key Learnings

- Publishing ASP.NET Core apps to App Service from Visual Studio
- Windows App Service plans and publish profiles
- Azure Front Door endpoints, origin groups, and routes
- Health probes for Front Door origins
- Web Application Firewall policies in Detection mode
