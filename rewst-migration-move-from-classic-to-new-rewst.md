# Rewst migration: Move from Classic to new Rewst

{% hint style="info" %}
In late 2026, Rewst launched a new version of our product and renamed our original product to Rewst Classic. This guide covers the steps and requirements for users who want to move out of Rewst Classic and into the new Rewst platform.
{% endhint %}

<figure><img src=".gitbook/assets/Screenshot 2026-12-01 at 3.34.05 PM.png" alt=""><figcaption><p>The migration page in Rewst Classic, at the beginning of migration </p></figcaption></figure>

## What is Rewst migration?

_Migration_ is the process of taking information present in a Rewst Classic and copying it into an instance in new Rewst. Rewst will release individual pieces of our migration capability as we finish building them. You have several options for how you could migrate:

1. Wait until all migration capabilities are released by the Rewst team, and migrate everything from Classic into new Rewst at once. This option would have you wait the longest amount of time to get started in new Rewst.
2. Complete migration of your organizations now, then rebuild everything you previously had in Classic manually and with the help of the Rewst Agent in new Rewst: workflows, Crates, users, integrations, etc.
3. Complete migration of your organizations now. Then, wait for each of the individual migration capabilities to release, and migrate piecemeal as those releases happen.

Which schedule for migration that you choose is entirely up to you and your MSP. If you start migration manually, then want to use a migration capability newly released by Rewst to speed up your process, you can do so without creating duplicates of your migrated items. Rewst will check both platforms to ensure that migrated items are not created multiple times.

## What Rewst migration capabilities have been released so far?

Organization migration was released on December 2, 2026.

Organization variable migration was released on December 16, 2026.

Upcoming migration releases include:

* Users and roles
* Integration configurations
* Automations: workflows, forms, templates, triggers

## Migration specifics

{% hint style="info" %}
Your Rewst Classic account isn't changed by migration. Nothing will be deleted or disabled in Rewst Classic.
{% endhint %}

### Organizations

* Your top-level organization is your MSP org, the one directly under Rewst. Every org below it is a child org, also known as a customer org, however deeply it's nested. The copying process keeps that nesting and will replicate it in new Rewst.
* Linking is one-to-one at any one time. A Classic account can link to one new Rewst organization, and that new Rewst organization can link to only that Classic account.
* To link a different new Rewst account, sign out of new Rewst first, then connect again. Otherwise, new Rewst may sign you straight back in as the same account.
* Rewst doesn't store your new Rewst sign-in information after linking. It's used only to confirm which organization you are, then is revoked.
* Every copied org is created in new Rewst as a customer org, which limits some features. If part of your Rewst Classic tree should be its own MSP in new Rewst, we suggest you not copy organizations for migration and instead set up orgs manually in new Rewst.

### Organization variables

* Migration only adds. A re-run copies what isn’t in new Rewst yet, never overwrites or deletes anything, and never changes Classic.
* General and contact variables are copied from Classic to new Rewst, for the MSP and every child org copied in the orgs step. System variables that aren't tied to an integration become general variables.&#x20;
* Values are copied as text, exactly as they are in Classic. Workflows that read them with `fromjson` keep working as before.
* Variables on disabled organizations are also copied to new Rewst.
* Cascading variables become shared variables in new Rewst. The preview shows which orgs inherit each one.
* Migration starts with a preview. Nothing is copied until the admin starts the copy.
* A value changed in Classic after the copy is not updated in new Rewst. Change it in new Rewst by hand.

##### Issues flagged in preview

* New Rewst uses the nearest value. If the Parent and child org in the middle both cascade a variable with the same name, orgs below the middle org get the middle org's value. The preview flags these names for you.
* Secrets are not copied. The preview lists them as "Re-enter in new Rewst" and you'll need to add them in new Rewst by hand.
* Integration variables will move with the to-be-released integrations step, not this one. The preview lists them as "With integrations".&#x20;
* Values over about 1 MB can't be copied. The preview lists them as "Can't copy".
* Names with spaces at the start or end, or names that aren't simple identifiers, are flagged in the preview and not copied silently.

##### After the copy

* The results page lists each variable as copied, unchanged or failed, with a reason.
* The changes check shows which copied variables now differ between Classic and new Rewst. Secrets aren't compared, and variables that only exist in new Rewst aren't shown.
* If a new Rewst org was deleted or moved after the orgs step, its variables fail; the results explain why and what to do.

## Migration prerequisites

* You must be an Admin of your top, MSP-level organization in Rewst Classic. Only Admins whose own org is the top-level org can connect accounts, save choices, or start a copy. Admins of child orgs, delegated or managing partners can't.
* You must have a contract with Rewst for new Rewst, and have completed initial platform setup.
* You must be an Owner of your top, MSP-level organization in new Rewst, which gives you API access level permissions. You'll sign in to new Rewst during linking and again for each copy. Sign in as an Owner of your top-level organization, not a child organization.

## Migration steps

### Organizations&#x20;

<details>

<summary>Organization migration instructions</summary>

1. Open Rewst Classic. Switch to your top, MSP-level organization.
2. Click **Move to new Rewst** in the bottom right corner of your left side menu.\
   \
   ![](<.gitbook/assets/Screenshot 2026-12-01 at 3.47.12 PM.png>)<br>
3. Click **Yes, start my migration**.
4. Click **Connect**.
5. Sign in to new Rewst as an Owner of your top, MSP-level organization.
6. Allow Rewst to return you to Rewst Classic.
7. Check the following information under **Link these two accounts?**:
   1. The Rewst Classic organization name
   2. The new Rewst organization name
   3. The region of each account&#x20;
      1. If regions are mismatched, you'll see a warning message. If that isn't what you expected, stop the migration process and contact Rewst support.
8. Click **Link** to confirm.&#x20;
9. Finish the sign-in and confirm within 10 minutes. If you wait longer, the connection will time out, and you'll need to start the connection again.
   1. To link a different new Rewst account, sign out of new Rewst first, then connect again. Otherwise new Rewst may sign you straight back in as the same account.
10. Click **Start** in the Copy client orgs step. You'll see your Rewst Classic org tree with indicators of what will happen to each org. Your choices are saved when you start the copy, so you can leave the page and come back once copy is initiated.
    1. Enabled orgs are checked and will be copied.
    2. Disabled orgs will be left out. Select their checkboxes to include them.&#x20;
    3. If you uncheck a parent org, its children are also left out of migration.
    4. Needs a new name: two child orgs under the same parent org would have the same name in new Rewst. Names are compared ignoring case. Rename one of the orgs to clear this error. If you rename the org in new Rewst, this won't change the name in Rewst Classic. Names must:
       1. Be 255 characters or fewer
       2. Not contain control characters
    5. More than 4 levels below your top-level organization: the org is nested too deeply to copy yet.
    6. Didn't copy last time: the last copy attempt failed for this org. Fix the reason and copy it again.
11. Click **Copy N orgs**.
12. Sign in to new Rewst as an Owner of the same new Rewst organization you linked previously.&#x20;
13. The copying will start in the background and you'll be taken to the results page, which shows the progress of your total migration copying. If you have a very large number of orgs, the copying process may take several hours to complete. When finished, each org will show a status of one of the following:
    1. Copied: created in new Rewst, or matched to an org that already existed there.
    2. Skipped: already copied by an earlier run.
    3. Left out: you left it out, it's disabled, or its parent was left out.
    4. Failed: it didn't copy. The reason is shown.
    5. Pending: the run ended before reaching it.
    6. Not in this run: added or checked off after this run started.
14. If some orgs failed, or the run stopped early, fix the reasons shown, then click **Re-run**. You can re-run whenever you add new client orgs in Rewst Classic and want them in new Rewst too.
    1. Orgs already copied are skipped, not duplicated.
    2. Pending and failed orgs are tried again.
    3. You'll sign in to new Rewst again for each run.

</details>

### Organization variables&#x20;

<details>

<summary>Organization variables migration instructions</summary>

{% hint style="info" %}
The option to migrate org variables will only be possible once you've migrated your organizations. If you attempt to copy org variables first, Rewst will display an error message and prevent you from proceeding with migration.
{% endhint %}

1. Ensure that your child orgs have been copied and are checked as completed in the migration screen.
2. Click **Start** next to **Copy org variables**.

<figure><img src=".gitbook/assets/image (97) (1).png" alt=""><figcaption></figcaption></figure>

3.  Rewst will generate the preview list of all org variables. Note which ones you'll need to copy over manually. Reference the section of this document titled [#issues-flagged-in-preview](rewst-migration-move-from-classic-to-new-rewst.md#issues-flagged-in-preview "mention") for a list of what the statuses mean.<br>

    <figure><img src=".gitbook/assets/image (107).png" alt=""><figcaption></figcaption></figure>
4. Click **Copy n variables** when ready to initiate copying.
5. Allow Rewst to run the copying procedure.
6.  View the copy report. <br>

    <figure><img src=".gitbook/assets/image (110).png" alt=""><figcaption></figcaption></figure>

</details>

## Additional FAQs and troubleshooting for migration

### Access and permissions

<details>

<summary>Can Rewst staff do the move for us?</summary>

No. The move is started by your own Admins. Rewst staff can view the preview to help you, but can't link accounts or start a copy.

</details>

<details>

<summary>I don't see Move to new Rewst in the left side menu of my Rewst Classic platform.</summary>

Check that you're in your top, MSP-level organization and that you're an Admin there. If you are and still don't see it, contact support.

</details>

<details>

<summary>I can see the org preview but the buttons are disabled.</summary>

You can view the preview, but only an Admin of the top, MSP-level organization, signed in as themselves, can save choices or copy. This also applies to test users and Admins added to your account by Rewst staff or a partner.

</details>

<details>

<summary>I see the message "You need to be an Owner of your top-level organization in new Rewst."</summary>

The account you signed in to new Rewst with isn't an Owner. Ask an Owner in new Rewst to give you the Owner role, or have an Owner who's also a Classic Admin do the move.

</details>

<details>

<summary>I see the message "Sign in to new Rewst with your top-level organization, not a client organization."</summary>

You signed in to a child organization in new Rewst. Sign out of new Rewst, then sign in to your top, MSP-level organization.

</details>

<details>

<summary>I see the message "You're signed in to new Rewst under a different account."</summary>

Either a different Rewst Classic user finished the sign-in than the one who started it, or you signed in to a new Rewst organization other than the one you linked. Sign out of new Rewst, sign in as an Owner of the linked organization, and try again.

</details>

### Linking

<details>

<summary>I see the message "This account or that new Rewst organization is already linked."</summary>

Linking is one-to-one. Either this Rewst Classic account is already linked, or that new Rewst organization is linked to another Rewst Classic account. Check the hub to see the current link.

</details>

<details>

<summary>Can I change or remove the link?</summary>

No, not from the app today. Contact support. Once the link is removed, you can link this Rewst Classic account to a different new Rewst organization. Orgs you already copied stay in the first new Rewst organization.

</details>

<details>

<summary>Why is there a region warning?</summary>

Your Rewst Classic account and your new Rewst account are hosted in different regions. Copied data goes to your new Rewst region. If that's not what you expected, contact support before you continue.

</details>

<details>

<summary>I see the message "We couldn't connect to new Rewst. Try again."</summary>

The sign-in expired,— it lasts about 10 minutes— was opened in another tab, or new Rewst couldn't be reached. Start the connection again.

</details>

<details>

<summary>Does Rewst keep my new Rewst sign-in?</summary>

For linking, no. It's revoked as soon as Rewst has confirmed your organization. For a copy, Rewst holds an encrypted sign-in only while the copy runs, and revokes it when the copy ends.

</details>

### Choosing and copying organizations

<details>

<summary>Why are some orgs unchecked by default?</summary>

Disabled orgs in Rewst Classic are left out by default. Select their checkboxes if you want them in new Rewst. They're also left out if their parent is left out.

</details>

<details>

<summary>Why can't I copy an org that's deep in my tree?</summary>

Orgs are copied up to 4 levels below your top, MSP-level organization, matching how deep new Rewst lets an org tree go. The preview shows the limit. Orgs below it show as can't copy. Most accounts never reach this limit.

</details>

<details>

<summary>What does "Needs a new name" mean?</summary>

Two orgs under the same parent would end up with the same name in new Rewst, ignoring case. Rename one of them for new Rewst. The Rewst Classic name stays the same.

</details>

<details>

<summary>What if an org with the same name already exists in new Rewst?</summary>

If an org with the same name already exists under the same parent in new Rewst, the copy links to it instead of creating a duplicate. If that org is already linked to a different Rewst Classic org, this org fails with a reason. Rename it and re-run.

</details>

<details>

<summary>If I rename or move an org in Rewst Classic after copying, does new Rewst update?</summary>

No. The preview flags it as Renamed, Moved, Enabled or Disabled in Rewst Classic since copy so you can see what's different. Make the change in new Rewst yourself.

</details>

<details>

<summary>I deleted an org in Classic after copying it. What happens in new Rewst?</summary>

Nothing. It stays in new Rewst. The preview lists it as deleted since copy.

</details>

<details>

<summary>Can I copy just a few orgs now and the rest later?</summary>

Yes. Copy the ones you want, then come back, select more checkboxes, and re-run. Orgs already copied are skipped.

</details>

<details>

<summary>Can I change my choices while a copy is running?</summary>

No. Wait until it finishes. You'll see `A copy is running. Try again when it finishes`.

</details>

### During and after the copying

<details>

<summary>Do I need to keep the page open?</summary>

No. Copying runs in the background. Come back to the results page to check on it.

</details>

<details>

<summary>I see the message "The copy stopped unexpectedly. Re-run to carry on."</summary>

The copying stopped making progress. Click **Re-run**. Orgs that were already copied are skipped.

</details>

<details>

<summary>I see the message "New Rewst no longer accepts this sign-in" or "New Rewst refused access; sign in again as an Owner."</summary>

The copy's sign-in expired or your Owner role changed during the copy. Re-run and sign in again as an Owner.

</details>

<details>

<summary>I see the message "The copy was paused by Rewst. Re-run to carry on."</summary>

Rewst paused copies, for example during maintenance. Re-run when it's available again.

</details>

<details>

<summary>I see the message "Its parent organization wasn't copied" or "no longer exists in New Rewst"</summary>

The org's parent didn't make it to new Rewst, or was removed there. Fix the parent first, then re-run.

</details>

<details>

<summary>Will re-running create duplicates?</summary>

No. Orgs already copied are skipped, and an org that already exists with the same name under the same parent is matched rather than created again.

</details>
