moodle-local_bulkenrol
======================

Changes
-------

### Unreleased

* 2026-12-31 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r3

* 2026-11-15 - Bugfix: Do not add the bulk enrolment menu item to the course navigation and do not allow to access the bulk enrolment page if the enrolment plugin setting is not set or the configured enrolment method is not installed anymore. Until now, the bulk enrolment ended with a fatal error in this case.
* 2026-11-14 - Improvement: Pass the course ID to the function which displays the tables on the confirmation page as an argument instead of reading it from the request within the function.
* 2026-11-14 - Improvement: Do not load the admin library on the enrolment page and the plugin library in the enrolment form anymore, as nothing from these files is used there.
* 2026-11-14 - Improvement: Raise the PHP time limit for the bulk enrolment with the Moodle core time limit API instead of setting it directly. Due to this change, the $CFG->maxtimelimit setting is respected if it is set in config.php.
* 2026-11-14 - Improvement: Only offer the enrolment methods 'Manual enrolments' and 'Self enrolment' from the enrolment methods which are shipped with Moodle core in the enrolment plugin setting, as the other ones are not suitable for bulk-enrolling users. Enrolment methods which are provided by third-party plugins are still offered, but have to be tested thoroughly by the admin.\
               Please note: In the unexpected case of an existing installation which is configured to use another Moodle core enrolment method, the enrolment plugin setting is reset to its default during the upgrade and a notification is shown. Please check the plugin settings after the upgrade.
* 2026-11-14 - Improvement: If the configured enrolment method has to be added to a course during a bulk enrolment, create it with the default settings of the enrolment method, the same way as Moodle core does it for a new course, instead of modifying the enrolment instance directly in the database afterwards.\
               Please note: Due to this change, new manual enrolment instances also get the default enrolment duration and the default expiry notification recipients, new self enrolment instances get a random enrolment key if enrolment keys are required on the site, and new enrolment instances are always enabled even if the enrolment method is configured to be disabled by default. For the enrolment method 'Self enrolment', this means that every logged-in user will be able to enrol themselves into a course as soon as the enrolment method was added to the course by a bulk enrolment, if the default settings of the enrolment method allow new self enrolments and do not require an enrolment key. Please check the default settings of the configured enrolment method after the upgrade.
* 2026-11-14 - Improvement: Escape the e-mail address in the error messages which are shown if enrolling a user, unenrolling a user or changing the group membership of a user failed, and build the group membership error message from the submitted e-mail address instead of the user record.
* 2026-11-14 - Improvement: Escape the e-mail address, first name and last name of the users in the table on the confirmation page, as a defence in depth against user fields which were stored with HTML markup by third-party plugins.
* 2026-11-14 - Bugfix: Only unenrol users from enrolment methods which allow to unenrol users manually. Until now, users were also removed from enrolment methods like cohort sync or course meta link, which deleted their grades although the enrolment was restored by the next synchronisation. Such enrolments are now left untouched and a hint is shown on the confirmation page.
* 2026-11-14 - Improvement: Flag the local/bulkenrol:enrolusers capability with RISK_DATALOSS as well and explain in the README that this capability covers enrolling users, managing groups and unenrolling users without checking the corresponding Moodle core capabilities.

### v5.3-r2

* 2026-10-30 - Improvement: Flag the local/bulkenrol:enrolusers capability with RISK_PERSONAL and explain in the README that the plugin resolves e-mail addresses to user names site-wide and what this means when granting the capability to other roles than the manager role.
* 2026-10-30 - Improvement: Load the course groups only once when checking the list of e-mail addresses instead of once per e-mail address and use the cached course groups for the group overview on the confirmation page.
* 2026-10-30 - Bugfix: Report errors which occur while checking the existing group memberships on the confirmation page instead of silently discarding them.
* 2026-10-30 - Improvement: Always require a valid course and a login on the enrolment page and only accept session keys which belong to the given course.
* 2026-10-30 - Improvement: Type the hidden course ID and session key fields of the forms consistently with the request parameters and use the already validated course ID when preparing the bulk enrolment.
* 2026-10-30 - Improvement: Remove the session data of edited or abandoned bulk enrolments when a new list of e-mail addresses is submitted.
* 2026-10-29 - Improvement: Only store the necessary user fields in the session and remove the session data after the bulk enrolment was executed or cancelled.
* 2026-10-29 - Bugfix: Fix the empty line check when parsing the list of e-mail addresses.
* 2026-10-29 - Bugfix: Escape user-provided group names and e-mail lines on the confirmation page to prevent self-XSS.

### v5.3-r1

* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r1

* 2026-04-20 - Fix Behat tests which broke due to changes in Moodle 5.2
* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r1

* 2025-10-26 - Make the enrolment tables a little bit prettier
* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r4

* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r3

* 2025-09-11 - Improvement: Make enrollment instructions gender-neutral, solved by #40.
* 2025-09-10 - Improvement: Document the fact that the teacher can use multiple users per line as well.
* 2025-09-05 - Feature: Allow the teacher to unenrol users from the course as well, thanks to the MoodleMootDACH '25 DevCamp team 35.

### v5.0-r2

* 2025-05-22 - Improvement: E-Mail adresses are now case-insensitive, resolves #30 and #35

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2024-10-14 - Upgrade: Adopt changes from MDL-82183 and use new \core\output\pix_icon class
* 2024-10-14 - Upgrade: Adopt changes from MDL-82183 and use new \core\output\html_writer
* 2024-10-14 - Upgrade: Adopt changes from MDL-81960 and use new \core\url class
* 2024-10-14 - Upgrade: Adopt changes from MDL-82183 and use new \core_table\output\html_table_cell class.
* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-20 - Upgrade: Fix a behat test which broke on Moodle 4.4.
* 2024-08-20 - Upgrade: Update Bootstrap classes for Moodle 4.4.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r2

* 2024-08-19 - Fix a behat test which broke recently
* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r1

* 2023-10-23 - Fix Behat tests which broke on Moodle 4.3.
* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r1

* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.

### v4.0-r3

* 2023-04-26 - Allow teachers to configure the navigation node placement.
* 2023-04-26 - Add a missing setting to README.md
* 2023-03-12 - Tests: Fix a Behat test which broke after Moodle core upstream changes
* 2023-03-11 - Make codechecker happy again
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r2

* 2022-07-12 - Fix README description how this plugin works in Moodle 4.0

### v4.0-r1

* 2022-07-12 - Fix Behat tests which broke with Moodle 4.0
* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r3

* 2022-07-10 - Add Visual checks section to UPGRADE.md

### v3.11-r2

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r1

* 2021-11-02 - Prepare compatibility for Moodle 3.11.

### v3.10-r2

* 2021-10-20 - Improvement: Grant local/bulkenrol:enrolusers to manager archetype by default - Thanks to Luca Bösch.
* 2021-10-19 - Improvement: Distinguish warnings caused by empty line or by invalid content - Thanks to Luca Bösch.
* 2021-10-19 - Improvement: Use a enrol option as default - Thanks to gustavorivas96.
* 2021-10-19 - Bugfix: Small typo in a language string - Thanks to Luca Bösch.
* 2021-10-15 - Replace the deprecated print_error() function with a Moodle exception
* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### v3.9-r1

* 2020-08-17 - Prepare compatibility for Moodle 3.9.

### v3.8-r2
* 2020-05-11 - Bugfix: Teachers were not redirected to the participants page on Moodle instances which are installed in subdirectories - Credits to rtschu and MaimaKhan.
* 2020-05-11 - Feature: Add information table about the groups included in the list and to highlight which groups will be created - Credits to Scott Hardwick for proposing the improvement and to Soon Systems for implementing the solution.
* 2020-05-11 - Improvement: Display user enrolment status and group membership status with Bootstrap badges - Credits to Soon Systems.
* 2020-05-11 - Improvement: Don't enrol a user with the given enrolment method additionally if he is already enrolled with something else like meta enrolment. Do only add him to the groups in this case - Credits to Scott Hardwick for reporting the issue and to Soon Systems for implementing the solution.
* 2020-05-11 - Improvement: Don't show the "Enrol users" button if there aren't any valid email addresses given - Credits to Scott Hardwick for reporting the issue and to Soon Systems for implementing the solution.
* 2020-05-11 - Feature: Add admin setting to control the role to be used for bulk enrolment. Up to now, the default role of the configured enrolment method was used - Credits to Soon Systems.

### v3.8-r1

* 2020-02-14 - Prepare compatibility for Moodle 3.8.

### V3.7-r1

* 2019-08-01 - Added behat tests.
* 2019-08-01 - Fixed bug with enrolment method.
* 2019-07-17 - Corrected typos.
* 2019-07-16 - Prepare compatibility for Moodle 3.7.

### v3.6-r1

* 2019-01-21 - Check compatibility for Moodle 3.6, no functionality change.
* 2018-12-05 - Changed travis.yml due to upstream changes.

### v3.5-r2

* 2018-09-20 - Bugfix: Information about group membership when enrolling users was wrong

### v3.5-r1

* 2018-08-22 - Check compatibility for Moodle 3.5, no functionality change.

### v3.4-r4

* 2018-07-11 - Minor cleanups for approval in Moodle plugins repo, no functionality change.

### v3.4-r3

* 2018-05-16 - Implement Privacy API.

### v3.4-r2

* 2018-05-07 - Finish PHPDoc in locallib.php
* 2018-05-07 - Eliminate an unneeded string from the language pack

### v3.4-r1

* 2018-04-30 - Check compatibility for Moodle 3.4, no functionality change
* 2018-04-30 - Improve information about users who are already enrolled and about group memberships
* 2018-04-30 - Process expections which could happen within bulk enrolment
* 2018-04-30 - Change feedback to use a redirect notification
* 2018-04-30 - Show section headings on confirmation page only if needed
* 2018-04-30 - Eliminate an unneeded string from the language pack

### v3.2-r3

* 2018-04-04 - Add a missing string to the language pack.

### v3.2-r2

* 2018-03-19 - Make codechecker happier.

### v3.2-r1

* 2018-03-15 - Initial implementation.

