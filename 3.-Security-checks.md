## All or Individual checks 
PyAuditingTool is designed to run whole security and config check or individual ones. By now has four modules that contains a set of task to run:  global_info, users, services, integrity. By default will check all modules, but if you prefer to check only one of them, just pass it as argument(with -ro [module]), see the help: 

    usage: PyAuditingTool.py [-h] [-v] [-c] [-f SET_FORMAT [SET_FORMAT ...]]
                             [-ro RUN_ONLY [RUN_ONLY ...]] [-ca] [-ff] [-u]

    PyAuditingTool: A tool to test GNU/Linux security and configuration !

    optional arguments:
      -h, --help            show this help message and exit
      -v, --version         show version
      -c, --create-report   create report (default HTML format)
      -f SET_FORMAT [SET_FORMAT ...], --format SET_FORMAT [SET_FORMAT ...]
                            Available report formats: HTML(default), CSV, XML, TXT
      -ro RUN_ONLY [RUN_ONLY ...], --run-only RUN_ONLY [RUN_ONLY ...]
                            Run only a check: global_info, users, services,
                            integrity
      -ca, --cache          Do not start over again, get cached data
      -ff, --flush          Delete any previous data
      -u, --update          Update to the last version of PyAuditingTool

Example for services part: 
    
    $ ./PyAuditingTool.py -ro services
    ===================================================================================================
    [TASK] 17:08:34 Checking SSH configuration /etc/ssh/sshd_config
    ===================================================================================================
    [INFO] OpenSSL version (not vulnerable):Version: 0.9.8k-7ubuntu8.13
    ===================================================================================================
    [INFO] Value OK: Protocol 2
    [INFO] Value OK: IgnoreRhosts yes
    [INFO] Value OK: HostbasedAuthentication no
    [INFO] Value OK: PermitEmptyPasswords no
    [WARN] Value not match, commented or not include in filters: SyslogFacility AUTH
    [WARN] Value not match, commented or not include in filters: RSAAuthentication yes
    [WARN] Value not match, commented or not include in filters: Port 22
    [WARN] Value not match, commented or not include in filters: ServerKeyBits 768
    [WARN] Value not match, commented or not include in filters: TCPKeepAlive yes
    [WARN] Value not match, commented or not include in filters: UsePrivilegeSeparation yes
    [WARN] Value not match, commented or not include in filters: PrintMotd no
    [WARN] Value not match, commented or not include in filters: PubkeyAuthentication yes
    [WARN] Value not match, commented or not include in filters: LogLevel INFO
    [WARN] Value not match, commented or not include in filters: UsePAM yes
    [WARN] Value not match, commented or not include in filters: HostKey /etc/ssh/ssh_host_dsa_key
    [WARN] Value not match, commented or not include in filters: KeyRegenerationInterval 3600
    [WARN] Value not match, commented or not include in filters: PermitRootLogin yes
    [WARN] Value not match, commented or not include in filters: RhostsRSAAuthentication no
    [WARN] Value not match, commented or not include in filters: StrictModes yes
    [WARN] Value not match, commented or not include in filters: HostKey /etc/ssh/ssh_host_rsa_key
    [WARN] Value not match, commented or not include in filters: LoginGraceTime 120
    [WARN] Value not match, commented or not include in filters: X11Forwarding yes
    [WARN] Value not match, commented or not include in filters: ChallengeResponseAuthentication no
    [WARN] Value not match, commented or not include in filters: PrintLastLog yes
    [WARN] Value not match, commented or not include in filters: UseDNS no
    [WARN] Value not match, commented or not include in filters: X11DisplayOffset 10
    ===================================================================================================
    [TASK] 17:08:34 Checking Apache2 configuration /etc/apache2/conf.d/security
    ===================================================================================================
    [INFO] Value OK: ServerTokens Prod
    [INFO] Value OK: ServerSignature Off
    [INFO] Value OK: TraceEnable Off
    ===================================================================================================
    [INFO] 17:08:34 services  running checks take 0.267609119415 seconds to complete 
    ===================================================================================================
