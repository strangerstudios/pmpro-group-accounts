=== Paid Memberships Pro - Group Accounts Add On ===
Contributors: strangerstudios
Tags: paid memberships pro, pmpro, group accounts, corporate accounts, team memberships
Requires at least: 5.4
Tested up to: 7.2
Stable tag: 1.6.4
License: GPLv3
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Sell group memberships where one member pays for a collection of people to access your content individually.

== Description ==

This plugin allows you to sell memberships to corporate organizations, families, teams, or any group of people where one member pays for a collection of people to access your content individually.

== Installation ==

= Prerequisites =
1. You must have Paid Memberships Pro installed and activated on your site.

= Download, Install and Activate! =
1. Download the latest version of the plugin.
1. Unzip the downloaded file to your computer.
1. Upload the /pmpro-group-accounts/ directory to the /wp-content/plugins/ directory of your site.
1. Activate the plugin through the 'Plugins' menu in WordPress.

View full documentation at: https://www.paidmembershipspro.com/add-ons/group-accounts/

== Changelog ==
= 1.6.4 - 2026-12-09 =
* BUG FIX: Fixed Add Existing Member on the Manage Group page not showing a result message or checking for an open seat, and fixed broken message markup. #104 (@dparker1005)

= 1.6.3 - 2026-11-18 =
* ENHANCEMENT: Added optional First Name and Last Name fields to the Create a New Group Member form on the Manage Group page. #101 (@dparker1005)
* ENHANCEMENT: The `!!pmprogroupacct_group_info!!` email variable can now be used in the Approvals Add On's Application Approved email. #99 (@dparker1005)
* ENHANCEMENT: Logged-out visitors to the Manage Group page are now sent to the login page and returned to their group after logging in. #102 (@dparker1005)
* BUG FIX: Fixed an issue where page builders like Elementor could not load the Manage Group page for editing. #102 (@dparker1005)
* BUG FIX: Fixed an issue where deleted membership levels remained in other levels' group child level settings. #100 (@dparker1005)
* BUG FIX: Fixed an issue where child members could see "Managed by" text in place of the level cost on every page when no Membership Account page was set. #103 (@dparker1005)

= 1.6.2 - 2026-10-01 =
* SECURITY: Improved sanitization and escaping throughout the plugin to resolve Plugin Check security findings. #98 (@dparker1005)
* BUG FIX: Fixed an issue where invite email addresses containing an apostrophe were rejected as invalid. #98 (@dparker1005)
* BUG FIX: Fixed an issue where custom group codes containing a quote or backslash were saved with stray backslashes. If a group code shows a backslash on the Manage Group page, edit the code to remove it or regenerate the code so that checkout and invite links match. #98 (@dparker1005)

= 1.6.1 - 2026-09-11 =
* SECURITY: Fixed an issue where the group seat total and group checkout code could be updated on the Manage Group page even when the permission or nonce checks failed. #95 (@flintfromthebasement)
* SECURITY: Fixed an issue where invites could be sent for levels that are not child levels of the group. #97 (@flintfromthebasement)
* BUG FIX: Fixed an issue where new group members could be created on the Manage Group page after all seats in the group were filled. #96 (@flintfromthebasement)
* BUG FIX: Fixed an issue where sorting the Group Accounts admin list by any column other than ID showed no results. #94 (@kimwhite)

= 1.6 - 2026-05-21 =
* FEATURE: Added a new "Group Accounts" admin page (Memberships → Group Accounts) for administrators to view all groups on the site and manually create new groups. The new admin list table supports custom columns via the `pmprogroupacct_manage_groupslist_columns` filter and the `pmprogroupacct_manage_grouplist_custom_column` action. #92 (@dparker1005)
* ENHANCEMENT: Added a "Managed by [parent name]" message to the membership account page level cards for child group members, supporting the PMPro 3.4+ card-based account layout. #87 (@dparker1005)
* ENHANCEMENT: Added Group Accounts fields to the new mapping screen in the Import Users From CSV Add On so administrators can map CSV headers to group seat counts and group IDs. #91 (@andrewlimaza)
* DEPRECATED: Removed automatic creation of empty 0-seat groups on level gain and parent login. Groups are now created only at checkout or by an administrator via the new admin page. #92 (@dparker1005)

= 1.5.2 - 2026-04-01 =
* ENHANCEMENT: Updated the invite email template to use liquid syntax for PMPro 3.7+ with a fallback to the legacy `!!` syntax for older versions. #85 (@dparker1005)
* BUG FIX: Fixed the seats input on checkout to prefill from the previous submission when a user is returned to checkout after a validation error. #86 (@dparker1005)

= 1.5.1 - 2025-09-08 =
* BUG FIX/ENHANCEMENT: Now protecting against group leaders being added to their own groups on the Manage Group page. #79 (@dparker1005)
* BUG FIX: Fixed the placeholder for the "Transfer" bulk action input field. #78 (@dparker1005)

= 1.5 - 2025-09-04 =
* FEATURE: Admins can now migrate users between groups on the Manage Group page. #69 (@dparker1005)
* FEATURE: Admins can now add existing users to a group on the Manage Group page. #69 (@dparker1005)
* ENHANCEMENT: Now showing the date that a user joined or left a group on the Group Members table. #74 (@dparker1005)
* ENHANCEMENT: Now allowing filtering the Group Members table by current members and old members. #77 (@dparker1005, @kimcoleman)
* ENHANCEMENT: Added search capabilities to the Group Members table. #77 (@dparker1005, @kimcoleman)
* ENHANCEMENT: Added pagination to the Group Members table. #77 (@dparker1005, @kimcoleman)
* ENHANCEMENT: Child memberships are now removed asynchronously via Action Scheduler when a group parent loses their membership level to avoid timeouts. #71 (@dparker1005)

= 1.4.1 - 2025-08-07 =
* ENHANCEMENT: Now allowing sending test emails when editing the "Invite Member" email template. #57 (@MaximilianoRicoTabo)
* ENHANCEMENT: Improved performance of the `pmprogroupacct_level_can_be_claimed_using_group_codes()` function. #67 (@dalemugford)
* BUG FIX: Fixed an issue where the number of group members listed on the "Manage Group" page would be limited to 100. #68 (@dparker1005)
* BUG FIX: Fixed an issue where parent users would retain their current number of group seats when repurchasing their current level with 0 seats selected. #64 (@kvnbra)

= 1.4 - 2025-05-23 =
* ENHANCEMENT: Added parent account information to child accounts on the Members List admin table as well as the Member's List export. (@dwanjuki)
* ENHANCEMENT: Added group code and parent account information to the Orders List admin table as well as the Orders List export. (@dwanjuki)
* ENHANCEMENT: Added support for the "copy" a membership level logic, to copy the group account settings for parent levels. (@dwanjuki)
* BUG FIX: Fixed various PHP warnings when viewing the Manage Group page and child accounts or levels were deleted. This will now show "[deleted]" in these cases. (@andrewlimaza, @dwanjuki)

= 1.3 - 2025-03-04 =
* FEATURE: Added support for creating groups and adding members to a group during member imports when using the Import Members From CSV Add On. #31 (@MaximilianoRicoTabo)
* ENHANCEMENT: Now using the new `PMPro_Email_Template` class to show email template variables when editing email templates in PMPro v3.4+. #56 (@MaximilianoRicoTabo)
* BUG FIX/ENHANCEMENT: Changed the default price application setting to `initial`. This helps to avoid cases where a checkout level is not recurring but the Group Accounts setup accidentally makes it recurring. #50 (@andrewlimaza)
* BUG FIX/ENHANCEMENT: Now setting the existing member record to `active` when calling `PMProGroupAcct_Group_Member::create()` for a record that already exists. #35 (@andrewlimaza)
* BUG FIX: Fixed a PHP fatal error that would show when the "Manage Group" page was viewed without Paid Memberships Pro active. #54 (@dparker1005)
* BUG FIX: Fixed incorrect text domains throughout the plugin. #55 (@davidmutero)

= 1.2 - 2024-10-24 =
* FEATURE: Now allowing group owners to add new users to their group from the Manage Group page. #46 (@dparker1005)
* ENHANCEMENT: Added translation files for Spanish. #45 (@MaximilianoRicoTabo)
* BUG FIX: Fixed a fatal error when trying to apply an invalid group code at checkout. #48 (@dparker1005)

= 1.1 - 2024-07-18 =
* ENHANCEMENT: Updated UI for compatibility with PMPro v3.1. #43 (@dparker1005, @kimcoleman)
* BUG FIX/ENHANCEMENT: Adding the `pmpro_alter_price` class to the "seats" field at checkout. #39 (@dwanjuki)

= 1.0.1 - 2024-03-12 =
* ENHANCEMENT: Added a "Group Accounts" tab to the Edit Member page when using PMPro v3.0+. #23 (@kimcoleman)
* BUG FIX/ENHANCEMENT: Now creating a new group when a user has a group level and a group does not already exist. #27 (@dparker1005)
* BUG FIX: Fixed an issue where group codes could claim levels other than the ones specified for their corresponding parent level. #28 (@dparker1005)
* BUG FIX: Fixed some cases where payment fields may not show when purchasing seats at checkout. #33 (@dparker1005)

= 1.0 - 2023-12-06 =
* Initial release.
