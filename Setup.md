# Setting Up the Plugin

**Note**: For security, it is highly recommended that your SonarQube installation be using HTTPS in conjunction with this plugin.

You will first need to install the plugin to your SonarQube environment. You can do this from the Marketplace inside SonarQube, or download the plugin jar file directly from the [releases page](https://github.com/hkamel/sonar-auth-aad/releases) and place inside the `extensions/plugins` directory in your SonarQube installation.

After installing the plugin, you will need to register the SonarQube application in your Azure Active Directory and copy some values to the plugin settings for everything to work.


## Multi or Single Tenant

One important thing to decide is if you're going to be authenticating in a single tenant or a multiple tenant style.

A single tenant setup restricts login via Azure Active Directory to only those users that have accounts in your Azure environment. This is the most common configuration and is the default for the plugin.

A multi-tenant setup allows users in different Azure Active Directories to authenticate and login to your SonarQube installation. This can be useful if, for example, you have contractors or customers that have their own Azure setup and want to login with these accounts.

### Single Tenant Config

1. Sign into the [Azure Management Portal](https://portal.azure.com/). (If you are using one of the "national cloud" Azure instances, log in using the correct portal URL for your country.)

2. Open the Azure Active Directory blade from either the shortcut on the left sidebar or search in the search box at the top.

3. Inside the blade, select `Properties` from the Manage category and copy down the "Directory ID". This is the "**Tenant ID**" you will enter in the plugin settings.

### Multi-Tenant Config

**Note*:* In a multi-tenant configuration, anyone with an Azure login can authenticate, so you will need to take additional measures inside SonarQube to secure information there.

In the plugin settings, just toggle the setting `Multi-tenant Azure Application` to enable it.


## Creating the SonarQube Application in Azure

1. To begin, sign into the [Azure Management Portal](https://portal.azure.com/). (If you are using one of the "national cloud" Azure instances, log in using the correct portal URL for your country.)

2. Open the Azure Active Directory blade from the shortcut on the left, or if the shortcut is missing, search from the top of the page.

3. On the sidebar, under the Manage category, choose `App registrations` and then select `New application registration` from the top bar.

4. Fill in the form that appears and click the "Create" button once done.

    a. `Name` should be the name of your application. It may be shown to users in some cases, so pick something like "SonarQube" or "MyCompany SonarQube".

    b. `Application type` should be set to "Web app / API".
    
    c. `Sign-on URL` should be the the main URL to your SonarQube server, for example "https://sonarqube.example.com/".

5. Once the application is created, you should be taken to a screen with information on the new application. Copy down the "Application ID", it's used as the "**Client ID**" in the plugin settings.

6. Click on the `Settings` button at the top of the screen and then select `Reply URLs`. You'll need to add your main SonarQube URL and append "/oauth2/callback/aad". For example, if your main URL is "https://sonarqube.example.com/", you would enter "https://sonarqube.example.com/oauth2/callback/aad". If you like, you can delete the main URL that was already added. Make sure to select `Save` to update the Reply URLs.

7. Click on `Keys` and type something in the "Key Description" field, and select a 1 year expiry. (You may select a longer duration, but this lowers security.) Once you click `Save`, the new key value will be shown. Copy down this value, it's used as the "**Client Secret**" in the plugin settings.

8. Cick on `Required permissions` and then select "Windows Azure Active Directory" from the list that appears. Make sure that both "Sign in and read user profile" and "Read all users' basic profiles" under the "Delegated Permissions" section are selected. Make sure to select `Save` to update the permissions.
