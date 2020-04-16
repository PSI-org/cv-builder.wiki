# CV Builder Documentation

## Activate Features
### Install Database
* ``[wp-prefix]_cv_jobs`` contains all educational institutions and jobs, with columns for: wp_user_id, title, institution, location, start and end dates, and job_type (edu, job, award)
* ``[wp-prefix]_cv_pubs`` contains all publications, with columns for: doi, [LOOK AT CITATION GENERATOR]
* ``[wp-prefix]_cv_users_pubs`` Join table for users and pubs so multiple users can belong to the same pub
* ``[wp-prefix]_cv_other`` columns: wp-user_id, option_name, option_value

## Admin Dashboard - Editor Privileges
### Add Job Titles
* Input titles, one per line, into a text box
* Select from existing titles to edit

### Add / Edit Users
* Select user from dropdown


