
## Configuring Angular Environments (Standalone Angular SPA)

During local development, you can build and run Angular with any of the _environment.{debug|test|release|..etc}.ts_ found in your Angular app's environment settings.


To avoid creating unnecessary build definitions in VSTS, we make use of environment transforms via token replacement when deploying to VSTS.

### Configure Token Replacement in your Angular App:
  1. Create a new environment file, **environment.deploy.ts** with the following contents: 
      ```
      // The file contents for the current environment will overwrite these during build.
      // The build system defaults to the dev environment which uses `environment.ts`
      // This "deploy" environment is used when building and releasing in VSTS.
      // Tokens in this file will be replaced by the environment variables in the VSTS release definition.
      // Use double quotes around the token identifiers
      export const environment = {
      	production                    : "##{production}##",
      	appInsightsInstrumentationKey : "##{appInsightsInstrumentationKey}##",
      	environment                   : "##{environment}##",
      	tenantName                    : "##{tenantName}##",
      	base_redirect_uri             : "##{base_redirect_uri}##",
      	redirectURI                   : "##{redirectURI}##"
      };
      ```
  2. After adding new _environment.*.ts_ files, remember to also reference them in the _angular-cli.json_ manifest. Newer versions of angular-cli should handle this for you.
      > Note: Creating _environment.Release.ts_ and _environment.Debug.ts_ is common
  3. In package.json, create npm scripts that will be called during your VSTS build. 
     This script will cause Angular to be built for Debug|Release environments, and use the tokenized version of the environments.
     Add the following to your package.json->scripts section:
      ```
      "scripts":{
      ..other npm scripts...
      ..
      ..
      "deployDebug": "ng build --target=development --env=deploy --sourcemap=true --aot=true",
      "deployRelease": "ng build --target=production --env=deploy --sourcemap=false --aot=true"
      }
      ```
      > Note: The scripts can be named/behave however you like, as long as it gives the VSTS build definition a way to build for the 'deploy' environment.


### Configure Token Replacement in CI/CD :
_things_

## Configuring Server Side Routing (Standalone Angular SPA)
For a standalone SPA, the App Service running in Azure needs to know how to handle the Server style routing.
Easiest way to configure this is to create a Web.config file at the root of your Application:
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
<system.webServer>
    <rewrite>
      <rules>
       <clear />
       <rule name="Redirect to https" stopProcessing="true">
         <match url="(.*)" />
         <conditions>
             <add input="{HTTPS}" pattern="off" ignoreCase="true" />
         </conditions>
         <action type="Redirect" url="https://{HTTP_HOST}{REQUEST_URI}" redirectType="Permanent" appendQueryString="false" />
        </rule>
        <rule name="Angular Routes" stopProcessing="true">
          <match url=".*" />
          <conditions logicalGrouping="MatchAll">
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
            <add input="{REQUEST_FILENAME}" matchType="IsDirectory" negate="true" />
          </conditions>
          <action type="Rewrite" url="/" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
  </configuration>
```