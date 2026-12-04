# Users

## What is a Rewst user?

A _user_ in Rewst is an individual. That individual will be allowed to interact with Rewst in some way, as dictated by their [role](roles.md). Users should not be confused with [organizations](../integrations/organization-variables.md).

## View users in Rewst

To access users in Rewst, navigate to **Settings > Users** in the left side menu of your Rewst platform.

<figure><img src="../../.gitbook/assets/Screenshot 2026-03-05 at 4.19.56 PM.png" alt="Screenshot of the Users page in Rewst Settings, showing a dark-themed interface with a left navigation menu, a top search bar, and a table listing users with email addresses, status, roles, creation details, test user indicators, and action icons."><figcaption><p>The organizations list page, viewed by a Member role</p></figcaption></figure>

Filter your list of users by any of the column header criteria. Click ![](<../../.gitbook/assets/Screenshot 2025-03-25 at 3.43.51 PM.png>) at the top right of the user management screen to open a submenu with options to **Add or remove columns** via checkbox selection.

Click the ![](<../../.gitbook/assets/Screenshot 2025-03-25 at 3.45.17 PM.png>)in the **Actions** column for any user to open up editing capabilities for that user. If you have permissions which allow you to make roll changes, adjust their role using the **Roles** drop-down selector.

<figure><img src="../../.gitbook/assets/Screenshot 2025-03-25 at 3.47.26 PM.png" alt=""><figcaption></figcaption></figure>

## Add and remove users from Rewst

{% hint style="warning" %}
Admin Rewst permissions are required to add or delete a user. If you don't have the correct permissions, certain buttons and editing functionality won't appear as an option for you in Rewst.
{% endhint %}

<figure><img src="../../.gitbook/assets/user invite image.png" alt=""><figcaption></figcaption></figure>

Adding users into Rewst allows them access to build workflows, view forms, or update configuration items, like integrations or organization variables. When adding a user, there are 4 different roles, each with their own clearly defined permission options:

1. [Admins](roles.md#admin)
2. [Members](roles.md#member)
3. [Forms](roles.md#forms)
4. [Read Only](roles.md#read-only)

Adding a user to Rewst won’t send out an invite to the user, but whitelists them and gives a specified level of access. Once added, they can access Rewst via the main link, or via form links that you provide, depending on their permissions.

Currently, each user can only be associated with one Rewst organization. When adding a user to your organization, they'll have access to all of your top-level and customer organizations. Adding a customer will only give them access to their company information.

### Admin approval for admin user invites

Admin approval keeps a person in control of who becomes an admin in your organization. When an invite would give someone the Admin role, and it wasn't sent by an admin, an existing admin of your organization approves it before the invitation email goes out. Invites for any other role, such as Member or a custom role, never need approval.

##### When an invite needs approval

| Who creates the invite                                        | Invite with the Admin role                       | Invite with any other role |
| ------------------------------------------------------------- | ------------------------------------------------ | -------------------------- |
| An admin of your organization                                 | Sent right away. Creating it counts as approval. | Sent right away            |
| A user who isn't an admin                                     | Waits for approval                               | Sent right away            |
| A workflow (for example, the **Invite User to Rewst** action) | Waits for approval                               | Sent right away            |

If your organization doesn't have any admin users yet, an admin invite from a workflow is sent right away, so a new organization can get its first admin.

##### What happens while an invite waits for approval

* The invite appears on **Settings > Users** with the status **Approval Pending**, listed above other invites and users.
* The invitation email isn't sent yet, and **(Re)send invitation email** isn't available for that invite.
* Every admin in the organization gets an email titled `Admin User Invite Requires Approval`, with the invited email address and a Manage Approval Request button that opens **Settings > Users**.
* Admins see an Admin Approval Required banner in Rewst with a **Review Now** button.

##### Approve or reject an invite

**Who can approve:** admins of the organization. Approval always comes from a person, so a workflow can't approve an invite, including one it created.

**To approve:**

1. Navigate to **Settings > Users**, or click **Review Now** on the banner, or **Manage Approval Request** in the email.
2. Find the invite with the status of Approval Pending.
3. Click **Approve User**.

The invitation email is sent at that moment, and the invite's status changes to `Invite Pending` until the user accepts it.

**To reject:**&#x20;

Click **Delete** on the invite. The invited user doesn't receive an email.

##### Invite users from workflows

Use the built-in [Rewst ](../automations/actions-in-rewst/#rewst-actions)actions to manage invites in workflows:

* Invite User to Rewst
* List User Invites to Rewst
* Delete User Invite

Invites for non-Admin roles are sent right away. Invites with the Admin role wait for an admin to approve them, as described above, so plan for that step in onboarding workflows that create admins.

## Add a user to a parent organization

To give a user at your organization access, first double check that the selected organization in the org selector is set to your organization.

From there, you can follow these steps:

1. Navigate to **Settings > Users**.
2. Click **Invite User** to add the user.
3. Enter the **Email** of the user.
4. Select their role from the list in the **Roles** drop down the menu.
5. Check the **Send Email** checkbox on or off, to suit your needs.
6. **Submit**.\
   \
   ![](<../../.gitbook/assets/Screenshot 2025-02-11 at 5.14.15 PM.png>)

## Add a customer

Make sure you have the correct organization selected for your customer before following the same steps as for adding a user to a parent organization.

Change the organization by clicking the selector arrow in the drop down organization menu at the top left of your screen. Type in the search bar to find the specific organization to narrow down your search.\
\
![](<../../.gitbook/assets/Screenshot 2025-02-11 at 5.16.33 PM.png>)

## Remove a user or customer

{% hint style="warning" %}
If needed, re-add a removed user by inviting them again. Removing a user won’t remove any workflows they’ve built or delete any activity in the platform, such as results of workflows or edits they made to forms.
{% endhint %}

1. Navigate to **Settings > Users**.
2. Click the **trashcan** to the far right of the user's record to remove the user.
3.  Confirm that you want to **Delete** in the confirmation dialog that appears.\
    <br>

    <figure><img src="../../.gitbook/assets/Screenshot 2026-03-06 at 9.58.17 AM.png" alt=""><figcaption></figcaption></figure>

## Add a large batch of users

If you have many users to add from your organization or one of your customers, set up the Add Users To Rewst Via Group Crate for your environment. Search for it in Crate Marketplace.

![](<../../.gitbook/assets/Screenshot 2025-09-19 at 3.02.11 PM.png>)<br>
