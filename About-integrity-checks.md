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

Example:

    ===================================================================================================
    [TASK] 18:17:03 Verifying integrity on /bin
    ===================================================================================================
    [CMD] Executing:cat /var/lib/dpkg/info/*.md5sums|grep -E "^[0-9a-f]{32}  bin" > data/tmp_md5_compare_packages.txt
    [OK] Hash OK 10a5a0be2ad3f47fff12daaf1c0256c5| File: /bin/bzexe
    [OK] Hash OK 95cd385b1178330819c6239b43f391bf| File: /bin/busybox
    [OK] Hash OK 90bfebbeef0071424f3983413e047762| File: /bin/zmore
    [OK] Hash OK 574eb6a653f1475da7abffe35e2f0ea9| File: /bin/ss
    [OK] Hash OK b5444e6967786a05b07194295b4c23d2| File: /bin/mkdir
    [OK] Hash OK 966cc4f49ac3949420e7f0dd80dd9840| File: /bin/su
    [OK] Hash OK 648db6f02d0d7732441bd1ee49ba7640| File: /bin/zforce
    [OK] Hash OK d001fb8a6572d0277590e4168d32bb5c| File: /bin/uname
    [OK] Hash OK 47b5e48167b674f2a2af92d1b8541537| File: /bin/sync
    [OK] Hash OK ed3abe6cc41eaa7b17ddb3246c0164b2| File: /bin/mount
    [OK] Hash OK 9629e85ecd7b133731e00d1f9d8f11bd| File: /bin/fuser
    [OK] Hash OK 7af6456e4611105531875b38df34a99a| File: /bin/gzip
    [OK] Hash OK 6e0ef2ddaa43b77d88afe2724df9efec| File: /bin/dnsdomainname
    [OK] Hash OK 815338161b0bbe066cae7af82f0d38d6| File: /bin/df
    [OK] Hash OK a9ffcdb2900e3f293b415ecb21911a60| File: /bin/zfgrep
    [OK] Hash OK 4ffb4a3ba0f5b7782aca08e2fa5638aa| File: /bin/fgrep
    [OK] Hash OK a2b883288a58f6e9e65044347da938bb| File: /bin/zless
    [OK] Hash OK e786fc0d18a8c8679897afec7dc20f81| File: /bin/bzdiff
    [OK] Hash OK 00e653c90aeed9f24ecc40af0f1cea0e| File: /bin/zdiff
    [OK] Hash OK a03e0c9102df415314a1f6ed4e6656b5| File: /bin/true
    [OK] Hash OK f688f685e41a3ab2e1c3dc863ec8aa0a| File: /bin/dir
    [OK] Hash OK 0b23db1e961eeeff0d3a4b71ebe26ad4| File: /bin/netstat
    [OK] Hash OK 91a38b6f62b9e02575e11fd7eb39f669| File: /bin/zcmp
    [OK] Hash OK 298a9175a3d6108b98f079a71172860b| File: /bin/mknod
    [OK] Hash OK 5640a2a7e186e75036d24c9d70d35f15| File: /bin/run-parts
    [OK] Hash OK daa91a258d569e370126cd96b823e6fa| File: /bin/ps
    [OK] Hash OK d8167a7b5b32d6745074b8cf9c4c64e0| File: /bin/sleep
    [OK] Hash OK 59b4969ee1c3890428528c6cac0abe53| File: /bin/less
    [OK] Hash OK ccbf809091623c61867960ac2b1c6c33| File: /bin/kill
    [OK] Hash OK 9f04e40f65cc0372a00f35ea9f5bcbdd| File: /bin/more
    [OK] Hash OK 7cb8a0c5aeec6afe9f2eec7b13e3b774| File: /bin/zcat
    [OK] Hash OK 066796e32f7e4f032b1199c04a39a9b9| File: /bin/lessecho
    [OK] Hash OK 8fee23b7db38f7fa439ab2a71a5dfef4| File: /bin/cat