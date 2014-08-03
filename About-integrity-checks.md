## How it works?

PyAuditingTool checks by default integrity defined via config.cfg (integrity_check_dirs) against md5sums of packages installed on system. Usually on **/var/lib/dpkg/info/*.md5sums** but configurable with **md5sums_packages_path**

So this two parameters are configurable:
     
    [Integrity]
    # put here paths that you want to check, for binary integrity
    integrity_check_dirs = /usr/sbin:/usr/bin:/bin
    md5packages_paths = /var/lib/dpkg/info/

Local compare mode works in two steps: first running store md5sums of files defined via config.cfg (**integrity_check_dirs**) and next ones just compare it against. So md5sums on this mode are that they are in the moment of the first run. 

You can run this mode with:
 
    $ ./PyAuditingTool.py -ro integrity local_compare
