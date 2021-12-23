# How to install and setup Let's Encrypt for custom domains on Azure Functions.

This document is an extension of [How to install Let's Encrypt on Azure Web Apps](https://github.com/sjkp/letsencrypt-siteextension/wiki/How-to-install) by Simon J.K. Pederson.

I made a couple of modifications on his steps to get it to work with azure functions.
* [Azure Function Setup](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/wiki/_new#azure-function-setup)
* [Add Custom Domains to your Function App](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/wiki/_new#add-custom-domain-to-your-function-app)
* [Create Service Principal](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/wiki/_new#create-service-principal)
* [Install Let's Encrypt Site Extensions](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/wiki/_new#install-lets-encrypt-site-extensions)
* [Configure the Site Extension](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/wiki/_new#azure-function-setup)

## Azure Function Setup
To avoid repeating information that's already out there please follow [this documentation](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-function-app-portal) By Microsoft for a step by step guide to setup a function app on azure portal. Be sure to select JavaScript runtime for purpose of this demo, though you can work with any language of your choice.

Now the site extension which we'll add later on in this document Adds some static files to your function app for domain validation. These files need to be served somehow by your function so as to be discovered by Let's Encrypt. To achieve this I Added 2 items
* [A JS Function to serve the static files](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/wiki/_new#creating-a-javascript-function)
* [A Proxy to route traffic to the function](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/wiki/_new#creating-the-proxy)

### Creating a JavaScript Function
Open the function app you just created and click on Functions and click on Create.
![create function](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/upload/main/Lets-encrypt-create-function.JPG)
under development environment choose Develope in Portal for now.
for the template select HTTP trigger and click Create.
once the function is created (Default name HttpTrigger1), Click on it and on the left side menu select Code + Test. This will open a code editor window with an index.js file open.
Type the code below;

    const fs = require('fs');
    const path = require('path');
    const util = require('util');
    const readFileAsync = util.promisify(fs.readFile);
    module.exports = async function (context, req) {    
        var thePath = path.resolve(__dirname,'..//.well-known//acme-challenge//',req.query.name);
        context.log(thePath);
        let textContent;

        try{
            textContent = await readFileAsync(thePath);//,function (err,textContent){
        }
        catch(err)
        {
            context.log.error(err);
            context.done();
        }

        context.log(`${textContent}`);
        var res = {
            body: "",
            headers: {
                "Content-Type": "text/plain"
            }
        };
    
        res.body= textContent;
        context.res=res;
        context.done();
    }

The above code simply picks the file name from the get query-string and locates it in the .well-known/acme-challenge/ where it was created by the Let's Encrypt extension. It the returns the content of the file as a plain text response to the get request.
Since this endpoint is served as **base_url/api/httptrigger1**. the next step will be to create a proxy to redirect requests made to **base_url/.well-known/acme-challenge** to the our function.

Save the function and click on Get Function URL to get the url we wil be consuming in our proxy
### Creating the Proxy
Now that our function is up and running, go to proxies on the function Apps left menu and click Add.
![create proxy](https://github.com/SteveOmondi/AzureFunctionWithLetsEncrypt/upload/main/Lets-encrypt-create-proxy.JPG)
In the window that opens,
1. Enter the Name of the proxy
2. Under _Route template_ type **/.well-known/acme-challenge/{*restOfPath}**
3. Under _Allowed Http methods_, select GET and any other incase you need them
4. Under _Backend Url_ pase the url that we copied in the above step. ensure to include the code and append an extra query-string called name receiving **restOfPath** as its value. i.e.
   https://[function-app-name].azurewebsites.net/api/HttpTrigger1?code=[provided-function-code]&name={restOfPath}
Be sure to replace [function-app-name] and [provided-function-code] with the correction values from your function app.

Click Save and that's it. our function app is now ready to serve static files used by Let's Encrypt to validate our domains.

## Add Custom Domains to your Function App
Use the [tutorial here](https://docs.microsoft.com/en-us/azure/dns/dns-custom-domain) by Microsoft, to configure custom domain mapping to your function app. You can use a DNS provider of choice in-case you don't want AzureDNS.

## Create Service Principal
I'll avoid repetition here as well as Simon J.K. Pederson already described this step [here](https://github.com/sjkp/letsencrypt-siteextension/wiki/How-to-install#create-a-service-principal). follow the [next step](https://github.com/sjkp/letsencrypt-siteextension/wiki/How-to-install#grant-permissions-to-the-service-principal) as well to grant necessary permissions to your service principal

## Install Let's Encrypt Site Extensions
Simon also did a very clear explanation of the steps to [create](https://github.com/sjkp/letsencrypt-siteextension/wiki/How-to-install#install-the-lets-encrypt-site-extension) and [configure](https://github.com/sjkp/letsencrypt-siteextension/wiki/How-to-install#configure-the-site-extension) Let's Encrypt Extensions so am going to reference the same here.

It was really exciting getting this to work and hence I created this extension document for Dev's with a similar challenge.
Feel free to reach out to me incase of any challenges and I'll be glad to assist.

Special Thanks to Simon J.K. Pederson for the work done on the initial document and hope you don't mind this revision to it.