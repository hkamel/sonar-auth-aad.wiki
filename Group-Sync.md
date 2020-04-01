# Syncing Groups with Active Directory

As an advanced configuration option, you can sync group membership in the Azure Active Directory with SonarQube. This feature was introduced in version 1.1 RC1 of the plugin.

This feature works by matching the names of the Active Directory groups to which the logged in user belongs with those in SonarQube and adjusting the membership on login.


## Limitations

The plugin doesn't work with indirect group membership, such as when a group is a member of another group.


## Setup Group Sync

### Configuring Azure Active Directory

**Note**: While the below steps were current when written, the Azure Portal changes frequently. If things look different to you, you can reference the [official documentation](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-configure-app-access-web-apis#add-permissions-to-access-web-apis).

1. To begin, sign into the [Azure Management Portal](https://portal.azure.com/). (If you are using one of the "national cloud" Azure instances, log in using the correct portal URL for your country.)

2. Open the Azure Active Directory blade from the shortcut on the left, or if the shortcut is missing, search from the top of the page.

3. On the sidebar, under the Manage category, choose `App registrations` and then select the application you registered for SonarQube.

4. From the sidebar, click on `API permissions` and then select the `Add a permission` button.

5. From the flyout, select "Microsoft Graph" and then choose "Delegated permissions". Select the checkbox for "Directory.AccessAsUser.All". You can use the search box to filter the permissions to make it easier to find. Once checked, select `Add permissions` to add the permission.

5. Once back in the "Configured permissions" list, click on `Grant admin consent` button to allow the permission to be used. This will grant the permissions that you selected and allow the plugin to read the user's groups. This step _must_ be done or group sync will not work.

### Configuring the Plugin

1. Log into your SonarQube install with an account that has administrative permission.

2. Click on the `Administration` header at the top, then select the `Azure Active Directory` tab from the general settings area.

3. Toggle the setting labeled `Enable Groups Synchronization` to on/enabled to activate the plugin.


## Using Group Sync

This is a very easy process. All you need to do is create a security group in SonarQube with the same name as one in your Active Directory. The name must match exactly or the sync will not work. Once a user logs into your SonarQube install that's a member of that group, they will be added to that group in SonarQube. If they are removed from that group in AD, then they will be removed from the group in SonarQube once they log back in.
