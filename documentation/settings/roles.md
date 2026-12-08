# Permissions and roles

{% hint style="info" %}
Permissions menus are only visible and available for admin users of Rewst.
{% endhint %}

Navigate to **Settings** **>** **Permissions** to access the roles and permissions menu. The menu's functionality is divided into four tabs.

1. Roles - Here you can set roles and permissions.
2. Audit Log - This contains a historic record of all changes made to roles or permissions, by any Rewst user.
3. App Builder - This tab contains access settings for just your [App Builder](../app-builder/) apps.
4. Rewst Support - Toggle [write access for the Rewst support team](../../support-and-community/roc-support/rewst-support-allow-write-access.md) on or off.&#x20;

<figure><img src="../../.gitbook/assets/Screenshot 2026-11-19 at 9.56.52 AM.png" alt=""><figcaption><p>The Permissions menu screen, visible to the Admin role only</p></figcaption></figure>

## Roles

Rewst has several different role choices available when [adding a user](user-management.md#add-and-remove-users-from-rewst):

1. Admin
2. Member
3. Forms
4. Read only
5. Custom

Admin, Member, Forms, and Read only are all stock levels set by Rewst, and can't have their permissions changed. Custom roles can be created and set to fit a wide variety of needs. Click to expand and view definitions and information for each.

<details>

<summary>Admin role</summary>

The _admin_ role is for the super user who will have access permissions to everything in their organization. They can do the following at the top level organization:

* Add and remove users
* Add user roles
* View, edit, and build workflows
* Check results
* Add, edit, and configure forms
* Manage integrations and organization variables
* Enable or disable [support access](../../support-and-community/roc-support/rewst-support-allow-write-access.md#what-is-support-access)
* Create a test user that can create, read, update, and delete
  * This is similar to user impersonation without requiring a real user
* Create custom roles based on the following default permissions:
  * rewst.view
  * rewst.edit
  * rewst.admin\_access
  * rewst.form.view
  * rewst.app\_platform.view
  * Additional create, read, update, delete granular permissions

An admin will be able to see all of the customer organizations and manage information there. At the customer level, an admin will be able to access the same information for the customer organization.

</details>

<details>

<summary>Member role</summary>

The _member_ role can do the following in the member's organization:

* Add and remove users
* View, edit, and build workflows
* Check results
* Add, edit, and configure forms
* Manage integrations and organization variables

</details>

<details>

<summary>Forms role</summary>

The primary use case for this permission level is to provide customers or internal employees with a way to fill out forms. A user with the forms role will only have access to form URLs that are provided to them by an admin or member. This means they will not have access to the platform itself and only have the ability to view and fill out different forms for the organization or customer they're added to. Anyone added at a customer level will only have access to forms for that customer, while a user added at the parent organization level would have access to forms from any child organization and the parent organization itself.

</details>

<details>

<summary>Read only role</summary>

The _read only_ role's primary use case is to grant lower-level technicians access to Rewst, enabling them to view workflow results. Additionally, it serves as a mechanism to limit access to certain features and configurations. Users with the read only role can access Rewst and review data and information but are restricted from creating or updating anything within the platform.

</details>

<details>

<summary>Custom roles</summary>

The _custom roles_ feature lets you add and define additional roles however you wish. Steps for how to do this are listed in the tabs sections of this document below.

</details>

{% hint style="warning" %}
The custom roles feature is only available to Rewst users with admin or staff permissions.
{% endhint %}

### This org and child org roles

Click **New Role** to create a new role. You'll be given two options for the location of where you want the role to be applied: your current organization, or this org, and a child organization of your current organization, or child orgs. Note that depending on which option you choose, the tabs at the top of the role screen will change to display related menus.

<figure><img src="../../.gitbook/assets/org type .gif" alt=""><figcaption></figcaption></figure>

#### This org

**General tab**

1. Click **New Role** to add a new custom role to your roles list.
2. Select **This Org**.
3. Enter the name of your role into the **Name** field. Each role name should be unique and clearly explain what you want the role to achieve or have access to.&#x20;
4. Use the Color picker to assign unique colors to each of your roles.
5. Use the Icon picker to assign a visual to each of your roles.
6. Enter a Description that clarifies who the role is for and the purpose of its creation.\\
7. Remember to click **Save** when all information is entered and selected. This will update the role name and add it to your roles list.&#x20;

**Permissions tab**

The Permissions tab is used to set which permissions for Rewst use a role should encompass. Use the variety of toggles to indicate which permissions you would like your custom role to have. A short description of what each permission does is viewable under each toggle. Updating the toggle statuses to an existing role will automatically update the permission set for any user or org who previously held that role in addition to any new assignments, once the update is saved.

**Users tab**

The Users tab sets which users the role should apply to. The Search Users and Organization fields at the top of the list offer filtering options to narrow down your list results.&#x20;

1. Click **Add Users**.
2. Check off the box or boxes next to your user or users who should have the role assigned to them.
3. Click **Add**.
4. The user will now appear in the assignment list.
5. Click **Save**.

{% hint style="success" %}
You can't add a new user to Rewst from this menu. If you want to add a new user so that they show up in this list for assignment, navigate to the **Users** menu in the left side menu of Rewst and [add a user](user-management.md) there first.&#x20;
{% endhint %}

**Block list tab**

The Block List restricts what organizations this role can act on. Use this feature to block permissions to specific child orgs. The Search Organizations field at the top of the list offers filtering to narrow down your list results. Toggle **Show Child Orgs** on or off to add or remove additional orgs from your list.

1. Click **Block Organizations**.
2. Check off the box or boxes next to your org or orgs that should have the role blocked from them.
3. Click **Add**.
4. The org will now appear in the assignment list.
5. Click **Save**.

#### Child orgs

**General tab**

1. Click **New Role** to add a new custom role to your roles list.&#x20;
2. Select **Child Orgs**.
3. Enter the name of your role into the **Name** field. Each role name should be unique and clearly explain what you want the role to achieve or have access to.&#x20;
4. Use the Color picker to assign unique colors to each of your roles.
5. Use the Icon picker to assign a visual to each of your roles.
6. Enter a Description that clarifies who the role is for and the purpose of its creation.\\
7. Remember to click **Save** when all information is entered and selected. This will update the role name and add it to your roles list.&#x20;

**Users tab**

The Users tab sets which users the role should apply to. The Search Users and Child Organization fields at the top of the list offer filtering options to narrow down your list results.&#x20;

1. Click **Add Users**.
2. Check off the box or boxes next to your user or users who should have the role assigned to them.
3. Click **Add**.
4. The user will now appear in the assignment list.
5. Click **Save**.

{% hint style="success" %}
You can't add a new user to Rewst from this menu. If you want to add a new user so that they show up in this list for assignment, navigate to the **Users** menu in the left side menu of Rewst and [add a user](user-management.md) there first, to that child org.
{% endhint %}

**Organizations tab**

The Organizations tab is an alternative way of granting permissions instead of using the users tab. Add a child organization and all users in it are granted access to the forms the related role provides access to. The Search Organizations field at the top of the list offers filtering to narrow down your list results. Toggle **Show Child Orgs** on or off to add or remove additional orgs from your list.

1. Click **Add Organizations**.
2. Check off the box or boxes next to your org or orgs that should have the role assigned to them.
3. Click **Add**.
4. The org will now appear in the assignment list.
5. Click **Save**.

{% hint style="success" %}
You can't add a new organization to Rewst from this menu. If you want to add a new org so that they show up in this list for assignment, navigate to the **Organizations** menu in the left side menu of Rewst and [add an org](organizations.md) there first.&#x20;
{% endhint %}

**Forms tab**

The Forms tab controls which forms from the parent organization are accessible to users in child organizations. Define which parent-level forms child org users are permitted to open and submit via their form links. By default, a user created at the child org level only sees forms scoped to that child org. The Forms tab is how you explicitly extend access to parent-level forms down to those child org users.

1. Toggle **Give all users associated with this role access to all forms** on or off to match your desired form access.&#x20;
   1. If on, all forms are covered, including forms created after this setting is enabled.&#x20;
   2. External access also requires that the forms's trigger be activated for the organization. Granting access in this tab doesn't activate it.
2. Click **Save**.

{% hint style="info" %}
Granular forms permissions can be set from the [Form Builder](../automations/forms/).&#x20;
{% endhint %}

## Audit Log

The log shows a detailed record of all actions taken in the Permissions menu by any user in Rewst.&#x20;

* View the timestamp of the change, the user's name, their organization, the item edited or addressed, and the action taken on that item.&#x20;
* Use the filter fields at the top of the tab to narrow down your search results in the list.
* Click **Export** to export the results list to either a CSV or JSON file.
* Click on any record in the list to view its expanded details in the right side **Action Details** panel.

<figure><img src="../../.gitbook/assets/Screenshot 2026-09-11 at 11.34.15 AM.png" alt=""><figcaption></figcaption></figure>

## App Builder

This tab controls permissions just for your App Builder Apps. Read our App Builder documentation [here](../app-builder/general/permissions.md) to learn more. The Permissions menu contains the same options as exist in the App Builder permissions menu, replicated here for ease of access.

* Click on any of the headers to sort the list by that criteria.
* Click ![](<../../.gitbook/assets/Screenshot 2026-09-11 at 11.51.59 AM.png>) next to any app in the list to expand and view its pages and their permissions.
* Click into the **Role IDs** field to enter the role that should apply for the app or page. Click **X** next to an existing role to remove it.
* Click into the **Org IDs** field to enter the organization that should have access to the app or page. Click **X** next to an existing org ID to remove it.

## Rewst Support

This tab contains the toggle to enable or disable [Rewst support write access](../../support-and-community/roc-support/rewst-support-allow-write-access.md). &#x20;

## Legacy form trigger settings

Prior to <mark style="color:$danger;">DATE OF RELEASE HERE</mark>, Rewst Classic operated on an older, less granular roles and permission system. The documentation in this page covers our new system. If you set up a workflow with a form trigger before the release of the new system, you have two options for how to handle your form trigger permissions.

* If you do nothing, form triggers for workflows that you already set up will display a yellow Legacy label on their configuration menu. This label is designated by Rewst and denotes that it follows the old system; it's not a setting that you can turn on or off in the configuration form. Nothing will change with this trigger or the form's permissions.
* If you wish to sunset the old permission system and adopt the new more granular one, you'll need to update on a workflow-by-workflow basis. There's no way to mass swap for all workflows.\
  You may choose to update permissions for a single form trigger, several form triggers, or no form triggers. The choice is up to you.\
  To update a form to the new permission system, do the following:
  1. Go into each workflow where you wish to make changes.
  2. Click the form trigger to open its settings.&#x20;
  3. Click on the **Run For** tab.&#x20;
  4. Remove the organization listed as having access.
  5. Click **Save**.&#x20;
  6. Re-add the organization to the trigger.
  7. Click **Save** again. This will update the permission system and remove the Legacy label from your trigger.

{% hint style="warning" %}
Never delete and re-add the entire trigger instead of following the above steps. This would create new trigger IDs and change URLs.&#x20;
{% endhint %}
