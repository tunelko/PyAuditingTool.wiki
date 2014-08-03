The main idea of this tool is fast recollect of some (mis)configurations. User's part is not an exception. We launch independently this task with -ro optional argument and 'users'. 

## What does it checks?

For now: 

* Users that has (and not has) login access
* Group ID != 0 on users
* Last 'n' commands per user (configurable)
* Policy passwords age and information
* /etc/sudoers config file 

An output example of one user:

    Last password change                : Aug 10, 2013
    Password expires                    : never
    Password inactive                   : never
    Account expires                     : never
    Minimum number of days between password change      : 0
    Maximum number of days between password change      : 99999
    Number of days of warning before password expires   : 7
 
