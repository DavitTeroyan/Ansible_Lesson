server-2 | SUCCESS => 
    changed: false
    ping: pong
server-1 | SUCCESS => 
    changed: false
    ping: pong
server-2 | CHANGED | rc=0 >>
 14:15:39 up 10 min,  1 user,  load average: 0.05, 0.06, 0.02
server-1 | CHANGED | rc=0 >>
 14:15:39 up 10 min,  1 user,  load average: 0.01, 0.01, 0.00
server-1 | SUCCESS => 
    ansible_facts:
        ansible_distribution: Ubuntu
        ansible_distribution_file_parsed: true
        ansible_distribution_file_path: /etc/os-release
        ansible_distribution_file_variety: Debian
        ansible_distribution_major_version: '24'
        ansible_distribution_release: noble
        ansible_distribution_version: '24.04'
    changed: false
server-2 | SUCCESS => 
    ansible_facts:
        ansible_distribution: Ubuntu
        ansible_distribution_file_parsed: true
        ansible_distribution_file_path: /etc/os-release
        ansible_distribution_file_variety: Debian
        ansible_distribution_major_version: '24'
        ansible_distribution_release: noble
        ansible_distribution_version: '24.04'
    changed: false

PLAY [Check that Ansible can reach every server] *******************************

TASK [Ping] ********************************************************************
ok: [server-2]
ok: [server-1]

TASK [Get uptime] **************************************************************
ok: [server-2]
ok: [server-1]

TASK [Print uptime] ************************************************************
ok: [server-1] => 
    msg: 'server-1 ->  14:16:19 up 10 min,  1 user,  load average: 0.05, 0.02, 0.00'
ok: [server-2] => 
    msg: 'server-2 ->  14:16:18 up 10 min,  1 user,  load average: 0.03, 0.05, 0.01'

PLAY RECAP *********************************************************************
server-1                   : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

server-1 | CHANGED => 
    cache_update_time: 1796653034
    cache_updated: true
    changed: true
    stderr: ''
    stderr_lines: <omitted>
    stdout: |-
        Reading package lists...
        Building dependency tree...
        Reading state information...
        The following additional packages will be installed:
          nginx-common
        Suggested packages:
          fcgiwrap nginx-doc ssl-cert
        The following NEW packages will be installed:
          nginx nginx-common
        0 upgraded, 2 newly installed, 0 to remove and 7 not upgraded.
        Need to get 571 kB of archives.
        After this operation, 1604 kB of additional disk space will be used.
        Get:1 http://eu-north-1.ec2.archive.ubuntu.com/ubuntu noble-updates/main amd64 nginx-common all 1.24.0-2ubuntu7.21 [46.0 kB]
        Get:2 http://eu-north-1.ec2.archive.ubuntu.com/ubuntu noble-updates/main amd64 nginx amd64 1.24.0-2ubuntu7.21 [525 kB]
        Preconfiguring packages ...
        Fetched 571 kB in 0s (25.5 MB/s)
        Selecting previously unselected package nginx-common.
        (Reading database ... (Reading database ... 5%(Reading database ... 10%(Reading database ... 15%(Reading database ... 20%(Reading database ... 25%(Reading database ... 30%(Reading database ... 35%(Reading database ... 40%(Reading database ... 45%(Reading database ... 50%(Reading database ... 55%(Reading database ... 60%(Reading database ... 65%(Reading database ... 70%(Reading database ... 75%(Reading database ... 80%(Reading database ... 85%(Reading database ... 90%(Reading database ... 95%(Reading database ... 100%(Reading database ... 79296 files and directories currently installed.)
        Preparing to unpack .../nginx-common_1.24.0-2ubuntu7.21_all.deb ...
        Unpacking nginx-common (1.24.0-2ubuntu7.21) ...
        Selecting previously unselected package nginx.
        Preparing to unpack .../nginx_1.24.0-2ubuntu7.21_amd64.deb ...
        Unpacking nginx (1.24.0-2ubuntu7.21) ...
        Setting up nginx-common (1.24.0-2ubuntu7.21) ...
        Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → /usr/lib/systemd/system/nginx.service.
        Setting up nginx (1.24.0-2ubuntu7.21) ...
         * Upgrading binary nginx       [80G [74G[ OK ]
        Processing triggers for man-db (2.12.0-4build2) ...
        Processing triggers for ufw (0.36.2-6) ...

        Running kernel seems to be up-to-date.

        No services need to be restarted.

        No containers need to be restarted.

        No user sessions are running outdated binaries.

        No VM guests are running outdated hypervisor (qemu) binaries on this host.
    stdout_lines: <omitted>
server-2 | CHANGED => 
    cache_update_time: 1796653034
    cache_updated: true
    changed: true
    stderr: ''
    stderr_lines: <omitted>
    stdout: |-
        Reading package lists...
        Building dependency tree...
        Reading state information...
        The following additional packages will be installed:
          nginx-common
        Suggested packages:
          fcgiwrap nginx-doc ssl-cert
        The following NEW packages will be installed:
          nginx nginx-common
        0 upgraded, 2 newly installed, 0 to remove and 7 not upgraded.
        Need to get 571 kB of archives.
        After this operation, 1604 kB of additional disk space will be used.
        Get:1 http://eu-north-1.ec2.archive.ubuntu.com/ubuntu noble-updates/main amd64 nginx-common all 1.24.0-2ubuntu7.21 [46.0 kB]
        Get:2 http://eu-north-1.ec2.archive.ubuntu.com/ubuntu noble-updates/main amd64 nginx amd64 1.24.0-2ubuntu7.21 [525 kB]
        Preconfiguring packages ...
        Fetched 571 kB in 0s (13.3 MB/s)
        Selecting previously unselected package nginx-common.
        (Reading database ... (Reading database ... 5%(Reading database ... 10%(Reading database ... 15%(Reading database ... 20%(Reading database ... 25%(Reading database ... 30%(Reading database ... 35%(Reading database ... 40%(Reading database ... 45%(Reading database ... 50%(Reading database ... 55%(Reading database ... 60%(Reading database ... 65%(Reading database ... 70%(Reading database ... 75%(Reading database ... 80%(Reading database ... 85%(Reading database ... 90%(Reading database ... 95%(Reading database ... 100%(Reading database ... 79296 files and directories currently installed.)
        Preparing to unpack .../nginx-common_1.24.0-2ubuntu7.21_all.deb ...
        Unpacking nginx-common (1.24.0-2ubuntu7.21) ...
        Selecting previously unselected package nginx.
        Preparing to unpack .../nginx_1.24.0-2ubuntu7.21_amd64.deb ...
        Unpacking nginx (1.24.0-2ubuntu7.21) ...
        Setting up nginx-common (1.24.0-2ubuntu7.21) ...
        Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → /usr/lib/systemd/system/nginx.service.
        Setting up nginx (1.24.0-2ubuntu7.21) ...
         * Upgrading binary nginx       [80G [74G[ OK ]
        Processing triggers for man-db (2.12.0-4build2) ...
        Processing triggers for ufw (0.36.2-6) ...

        Running kernel seems to be up-to-date.

        No services need to be restarted.

        No containers need to be restarted.

        No user sessions are running outdated binaries.

        No VM guests are running outdated hypervisor (qemu) binaries on this host.
    stdout_lines: <omitted>
server-1 | SUCCESS => 
    cache_update_time: 1796653057
    cache_updated: true
    changed: false
server-2 | SUCCESS => 
    cache_update_time: 1796653057
    cache_updated: true
    changed: false
server-1 | SUCCESS => 
    changed: false
    enabled: true
    name: nginx
    state: started
    status:
        ActiveEnterTimestamp: Mon 2026-12-07 14:17:24 UTC
        ActiveEnterTimestampMonotonic: '712772948'
        ActiveExitTimestampMonotonic: '0'
        ActiveState: active
        After: systemd-journald.socket system.slice nss-lookup.target network-online.target
            basic.target sysinit.target remote-fs.target
        AllowIsolate: 'no'
        AssertResult: 'yes'
        AssertTimestamp: Mon 2026-12-07 14:17:24 UTC
        AssertTimestampMonotonic: '712750612'
        Before: shutdown.target multi-user.target
        BlockIOAccounting: 'no'
        BlockIOWeight: '[not set]'
        CPUAccounting: 'yes'
        CPUAffinityFromNUMA: 'no'
        CPUQuotaPerSecUSec: infinity
        CPUQuotaPeriodUSec: infinity
        CPUSchedulingPolicy: '0'
        CPUSchedulingPriority: '0'
        CPUSchedulingResetOnFork: 'no'
        CPUShares: '[not set]'
        CPUUsageNSec: '29011000'
        CPUWeight: '[not set]'
        CacheDirectoryMode: '0755'
        CanFreeze: 'yes'
        CanIsolate: 'no'
        CanReload: 'yes'
        CanStart: 'yes'
        CanStop: 'yes'
        CapabilityBoundingSet: cap_chown cap_dac_override cap_dac_read_search cap_fowner
            cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable
            cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock
            cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct
            cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config
            cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override
            cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon
            cap_bpf cap_checkpoint_restore
        CleanResult: success
        CollectMode: inactive
        ConditionResult: 'yes'
        ConditionTimestamp: Mon 2026-12-07 14:17:24 UTC
        ConditionTimestampMonotonic: '712750604'
        ConfigurationDirectoryMode: '0755'
        Conflicts: shutdown.target
        ControlGroup: /system.slice/nginx.service
        ControlGroupId: '6238'
        ControlPID: '0'
        CoredumpFilter: '0x33'
        CoredumpReceive: 'no'
        DefaultDependencies: 'yes'
        DefaultMemoryLow: '0'
        DefaultMemoryMin: '0'
        DefaultStartupMemoryLow: '0'
        Delegate: 'no'
        Description: A high performance web server and a reverse proxy server
        DevicePolicy: auto
        Documentation: '"man:nginx(8)"'
        DynamicUser: 'no'
        ExecMainCode: '0'
        ExecMainExitTimestampMonotonic: '0'
        ExecMainPID: '2068'
        ExecMainStartTimestamp: Mon 2026-12-07 14:17:26 UTC
        ExecMainStartTimestampMonotonic: '713907477'
        ExecMainStatus: '0'
        ExecReload: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0
            ; code=(null) ; status=0/0 }'
        ExecReloadEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; flags= ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null)
            ; status=0/0 }'
        ExecStart: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:24 UTC] ; stop_time=[Mon
            2026-12-07 14:17:24 UTC] ; pid=2039 ; code=exited ; status=0 }'
        ExecStartEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; flags= ; start_time=[Mon 2026-12-07 14:17:24 UTC] ; stop_time=[Mon 2026-12-07
            14:17:24 UTC] ; pid=2039 ; code=exited ; status=0 }'
        ExecStartPre: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:24
            UTC] ; stop_time=[Mon 2026-12-07 14:17:24 UTC] ; pid=2037 ; code=exited ;
            status=0 }'
        ExecStartPreEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; flags= ; start_time=[Mon 2026-12-07 14:17:24 UTC]
            ; stop_time=[Mon 2026-12-07 14:17:24 UTC] ; pid=2037 ; code=exited ; status=0
            }'
        ExecStop: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; ignore_errors=yes ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExecStopEx: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; flags=ignore-failure ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExitType: main
        ExtensionImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        FailureAction: none
        FileDescriptorStoreMax: '0'
        FileDescriptorStorePreserve: restart
        FinalKillSignal: '9'
        FragmentPath: /usr/lib/systemd/system/nginx.service
        FreezerState: running
        GID: '[not set]'
        GuessMainPID: 'yes'
        IOAccounting: 'no'
        IOReadBytes: '[not set]'
        IOReadOperations: '[not set]'
        IOSchedulingClass: '2'
        IOSchedulingPriority: '4'
        IOWeight: '[not set]'
        IOWriteBytes: '[not set]'
        IOWriteOperations: '[not set]'
        IPAccounting: 'no'
        IPEgressBytes: '[no data]'
        IPEgressPackets: '[no data]'
        IPIngressBytes: '[no data]'
        IPIngressPackets: '[no data]'
        Id: nginx.service
        IgnoreOnIsolate: 'no'
        IgnoreSIGPIPE: 'yes'
        InactiveEnterTimestampMonotonic: '0'
        InactiveExitTimestamp: Mon 2026-12-07 14:17:24 UTC
        InactiveExitTimestampMonotonic: '712754333'
        InvocationID: 0baccd4a59514ad7ab0e173953c3a8f9
        JobRunningTimeoutUSec: infinity
        JobTimeoutAction: none
        JobTimeoutUSec: infinity
        KeyringMode: private
        KillMode: mixed
        KillSignal: '15'
        LimitAS: infinity
        LimitASSoft: infinity
        LimitCORE: infinity
        LimitCORESoft: '0'
        LimitCPU: infinity
        LimitCPUSoft: infinity
        LimitDATA: infinity
        LimitDATASoft: infinity
        LimitFSIZE: infinity
        LimitFSIZESoft: infinity
        LimitLOCKS: infinity
        LimitLOCKSSoft: infinity
        LimitMEMLOCK: '8388608'
        LimitMEMLOCKSoft: '8388608'
        LimitMSGQUEUE: '819200'
        LimitMSGQUEUESoft: '819200'
        LimitNICE: '0'
        LimitNICESoft: '0'
        LimitNOFILE: '524288'
        LimitNOFILESoft: '1024'
        LimitNPROC: '2132'
        LimitNPROCSoft: '2132'
        LimitRSS: infinity
        LimitRSSSoft: infinity
        LimitRTPRIO: '0'
        LimitRTPRIOSoft: '0'
        LimitRTTIME: infinity
        LimitRTTIMESoft: infinity
        LimitSIGPENDING: '2132'
        LimitSIGPENDINGSoft: '2132'
        LimitSTACK: infinity
        LimitSTACKSoft: '8388608'
        LoadState: loaded
        LockPersonality: 'no'
        LogLevelMax: '-1'
        LogRateLimitBurst: '0'
        LogRateLimitIntervalUSec: '0'
        LogsDirectoryMode: '0755'
        MainPID: '2068'
        ManagedOOMMemoryPressure: auto
        ManagedOOMMemoryPressureLimit: '0'
        ManagedOOMPreference: none
        ManagedOOMSwap: auto
        MemoryAccounting: 'yes'
        MemoryAvailable: '599896064'
        MemoryCurrent: '2560000'
        MemoryDenyWriteExecute: 'no'
        MemoryHigh: infinity
        MemoryKSM: 'no'
        MemoryLimit: infinity
        MemoryLow: '0'
        MemoryMax: infinity
        MemoryMin: '0'
        MemoryPeak: '5681152'
        MemoryPressureThresholdUSec: 200ms
        MemoryPressureWatch: auto
        MemorySwapCurrent: '0'
        MemorySwapMax: infinity
        MemorySwapPeak: '0'
        MemoryZSwapCurrent: '0'
        MemoryZSwapMax: infinity
        MountAPIVFS: 'no'
        MountImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        NFileDescriptorStore: '0'
        NRestarts: '0'
        NUMAPolicy: n/a
        Names: nginx.service
        NeedDaemonReload: 'no'
        Nice: '0'
        NoNewPrivileges: 'no'
        NonBlocking: 'no'
        NotifyAccess: none
        OOMPolicy: stop
        OOMScoreAdjust: '0'
        OnFailureJobMode: replace
        OnSuccessJobMode: fail
        PIDFile: /run/nginx.pid
        Perpetual: 'no'
        PrivateDevices: 'no'
        PrivateIPC: 'no'
        PrivateMounts: 'no'
        PrivateNetwork: 'no'
        PrivateTmp: 'no'
        PrivateUsers: 'no'
        ProcSubset: all
        ProtectClock: 'no'
        ProtectControlGroups: 'no'
        ProtectHome: 'no'
        ProtectHostname: 'no'
        ProtectKernelLogs: 'no'
        ProtectKernelModules: 'no'
        ProtectKernelTunables: 'no'
        ProtectProc: default
        ProtectSystem: 'no'
        RefuseManualStart: 'no'
        RefuseManualStop: 'no'
        ReloadResult: success
        ReloadSignal: '1'
        RemainAfterExit: 'no'
        RemoveIPC: 'no'
        Requires: system.slice sysinit.target
        Restart: 'no'
        RestartKillSignal: '15'
        RestartMaxDelayUSec: infinity
        RestartMode: normal
        RestartSteps: '0'
        RestartUSec: 100ms
        RestartUSecNext: 100ms
        RestrictNamespaces: 'no'
        RestrictRealtime: 'no'
        RestrictSUIDSGID: 'no'
        Result: success
        RootDirectoryStartOnly: 'no'
        RootEphemeral: 'no'
        RootImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        RuntimeDirectoryMode: '0755'
        RuntimeDirectoryPreserve: 'no'
        RuntimeMaxUSec: infinity
        RuntimeRandomizedExtraUSec: '0'
        SameProcessGroup: 'no'
        SecureBits: '0'
        SendSIGHUP: 'no'
        SendSIGKILL: 'yes'
        SetLoginEnvironment: 'no'
        Slice: system.slice
        StandardError: inherit
        StandardInput: 'null'
        StandardOutput: journal
        StartLimitAction: none
        StartLimitBurst: '5'
        StartLimitIntervalUSec: 10s
        StartupBlockIOWeight: '[not set]'
        StartupCPUShares: '[not set]'
        StartupCPUWeight: '[not set]'
        StartupIOWeight: '[not set]'
        StartupMemoryHigh: infinity
        StartupMemoryLow: '0'
        StartupMemoryMax: infinity
        StartupMemorySwapMax: infinity
        StartupMemoryZSwapMax: infinity
        StateChangeTimestamp: Mon 2026-12-07 14:17:24 UTC
        StateChangeTimestampMonotonic: '712772948'
        StateDirectoryMode: '0755'
        StatusErrno: '0'
        StopWhenUnneeded: 'no'
        SubState: running
        SuccessAction: none
        SurviveFinalKillSignal: 'no'
        SyslogFacility: '3'
        SyslogLevel: '6'
        SyslogLevelPrefix: 'yes'
        SyslogPriority: '30'
        SystemCallErrorNumber: '2147483646'
        TTYReset: 'no'
        TTYVHangup: 'no'
        TTYVTDisallocate: 'no'
        TasksAccounting: 'yes'
        TasksCurrent: '3'
        TasksMax: '639'
        TimeoutAbortUSec: 5s
        TimeoutCleanUSec: infinity
        TimeoutStartFailureMode: terminate
        TimeoutStartUSec: 1min 30s
        TimeoutStopFailureMode: terminate
        TimeoutStopUSec: 5s
        TimerSlackNSec: '50000'
        Transient: 'no'
        Type: forking
        UID: '[not set]'
        UMask: '0022'
        UnitFilePreset: enabled
        UnitFileState: enabled
        UtmpMode: init
        WantedBy: multi-user.target
        Wants: network-online.target
        WatchdogSignal: '6'
        WatchdogTimestampMonotonic: '0'
        WatchdogUSec: '0'
server-2 | SUCCESS => 
    changed: false
    enabled: true
    name: nginx
    state: started
    status:
        ActiveEnterTimestamp: Mon 2026-12-07 14:17:25 UTC
        ActiveEnterTimestampMonotonic: '713164286'
        ActiveExitTimestampMonotonic: '0'
        ActiveState: active
        After: nss-lookup.target sysinit.target systemd-journald.socket system.slice network-online.target
            remote-fs.target basic.target
        AllowIsolate: 'no'
        AssertResult: 'yes'
        AssertTimestamp: Mon 2026-12-07 14:17:25 UTC
        AssertTimestampMonotonic: '713141598'
        Before: shutdown.target multi-user.target
        BlockIOAccounting: 'no'
        BlockIOWeight: '[not set]'
        CPUAccounting: 'yes'
        CPUAffinityFromNUMA: 'no'
        CPUQuotaPerSecUSec: infinity
        CPUQuotaPeriodUSec: infinity
        CPUSchedulingPolicy: '0'
        CPUSchedulingPriority: '0'
        CPUSchedulingResetOnFork: 'no'
        CPUShares: '[not set]'
        CPUUsageNSec: '28042000'
        CPUWeight: '[not set]'
        CacheDirectoryMode: '0755'
        CanFreeze: 'yes'
        CanIsolate: 'no'
        CanReload: 'yes'
        CanStart: 'yes'
        CanStop: 'yes'
        CapabilityBoundingSet: cap_chown cap_dac_override cap_dac_read_search cap_fowner
            cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable
            cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock
            cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct
            cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config
            cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override
            cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon
            cap_bpf cap_checkpoint_restore
        CleanResult: success
        CollectMode: inactive
        ConditionResult: 'yes'
        ConditionTimestamp: Mon 2026-12-07 14:17:25 UTC
        ConditionTimestampMonotonic: '713141591'
        ConfigurationDirectoryMode: '0755'
        Conflicts: shutdown.target
        ControlGroup: /system.slice/nginx.service
        ControlGroupId: '6238'
        ControlPID: '0'
        CoredumpFilter: '0x33'
        CoredumpReceive: 'no'
        DefaultDependencies: 'yes'
        DefaultMemoryLow: '0'
        DefaultMemoryMin: '0'
        DefaultStartupMemoryLow: '0'
        Delegate: 'no'
        Description: A high performance web server and a reverse proxy server
        DevicePolicy: auto
        Documentation: '"man:nginx(8)"'
        DynamicUser: 'no'
        ExecMainCode: '0'
        ExecMainExitTimestampMonotonic: '0'
        ExecMainPID: '2069'
        ExecMainStartTimestamp: Mon 2026-12-07 14:17:26 UTC
        ExecMainStartTimestampMonotonic: '714298789'
        ExecMainStatus: '0'
        ExecReload: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0
            ; code=(null) ; status=0/0 }'
        ExecReloadEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; flags= ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null)
            ; status=0/0 }'
        ExecStart: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:25 UTC] ; stop_time=[Mon
            2026-12-07 14:17:25 UTC] ; pid=2040 ; code=exited ; status=0 }'
        ExecStartEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; flags= ; start_time=[Mon 2026-12-07 14:17:25 UTC] ; stop_time=[Mon 2026-12-07
            14:17:25 UTC] ; pid=2040 ; code=exited ; status=0 }'
        ExecStartPre: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:25
            UTC] ; stop_time=[Mon 2026-12-07 14:17:25 UTC] ; pid=2038 ; code=exited ;
            status=0 }'
        ExecStartPreEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; flags= ; start_time=[Mon 2026-12-07 14:17:25 UTC]
            ; stop_time=[Mon 2026-12-07 14:17:25 UTC] ; pid=2038 ; code=exited ; status=0
            }'
        ExecStop: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; ignore_errors=yes ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExecStopEx: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; flags=ignore-failure ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExitType: main
        ExtensionImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        FailureAction: none
        FileDescriptorStoreMax: '0'
        FileDescriptorStorePreserve: restart
        FinalKillSignal: '9'
        FragmentPath: /usr/lib/systemd/system/nginx.service
        FreezerState: running
        GID: '[not set]'
        GuessMainPID: 'yes'
        IOAccounting: 'no'
        IOReadBytes: '[not set]'
        IOReadOperations: '[not set]'
        IOSchedulingClass: '2'
        IOSchedulingPriority: '4'
        IOWeight: '[not set]'
        IOWriteBytes: '[not set]'
        IOWriteOperations: '[not set]'
        IPAccounting: 'no'
        IPEgressBytes: '[no data]'
        IPEgressPackets: '[no data]'
        IPIngressBytes: '[no data]'
        IPIngressPackets: '[no data]'
        Id: nginx.service
        IgnoreOnIsolate: 'no'
        IgnoreSIGPIPE: 'yes'
        InactiveEnterTimestampMonotonic: '0'
        InactiveExitTimestamp: Mon 2026-12-07 14:17:25 UTC
        InactiveExitTimestampMonotonic: '713146345'
        InvocationID: 15b6443ad8414ce4af97805fac77e320
        JobRunningTimeoutUSec: infinity
        JobTimeoutAction: none
        JobTimeoutUSec: infinity
        KeyringMode: private
        KillMode: mixed
        KillSignal: '15'
        LimitAS: infinity
        LimitASSoft: infinity
        LimitCORE: infinity
        LimitCORESoft: '0'
        LimitCPU: infinity
        LimitCPUSoft: infinity
        LimitDATA: infinity
        LimitDATASoft: infinity
        LimitFSIZE: infinity
        LimitFSIZESoft: infinity
        LimitLOCKS: infinity
        LimitLOCKSSoft: infinity
        LimitMEMLOCK: '8388608'
        LimitMEMLOCKSoft: '8388608'
        LimitMSGQUEUE: '819200'
        LimitMSGQUEUESoft: '819200'
        LimitNICE: '0'
        LimitNICESoft: '0'
        LimitNOFILE: '524288'
        LimitNOFILESoft: '1024'
        LimitNPROC: '2132'
        LimitNPROCSoft: '2132'
        LimitRSS: infinity
        LimitRSSSoft: infinity
        LimitRTPRIO: '0'
        LimitRTPRIOSoft: '0'
        LimitRTTIME: infinity
        LimitRTTIMESoft: infinity
        LimitSIGPENDING: '2132'
        LimitSIGPENDINGSoft: '2132'
        LimitSTACK: infinity
        LimitSTACKSoft: '8388608'
        LoadState: loaded
        LockPersonality: 'no'
        LogLevelMax: '-1'
        LogRateLimitBurst: '0'
        LogRateLimitIntervalUSec: '0'
        LogsDirectoryMode: '0755'
        MainPID: '2069'
        ManagedOOMMemoryPressure: auto
        ManagedOOMMemoryPressureLimit: '0'
        ManagedOOMPreference: none
        ManagedOOMSwap: auto
        MemoryAccounting: 'yes'
        MemoryAvailable: '616919040'
        MemoryCurrent: '2600960'
        MemoryDenyWriteExecute: 'no'
        MemoryHigh: infinity
        MemoryKSM: 'no'
        MemoryLimit: infinity
        MemoryLow: '0'
        MemoryMax: infinity
        MemoryMin: '0'
        MemoryPeak: '5509120'
        MemoryPressureThresholdUSec: 200ms
        MemoryPressureWatch: auto
        MemorySwapCurrent: '0'
        MemorySwapMax: infinity
        MemorySwapPeak: '0'
        MemoryZSwapCurrent: '0'
        MemoryZSwapMax: infinity
        MountAPIVFS: 'no'
        MountImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        NFileDescriptorStore: '0'
        NRestarts: '0'
        NUMAPolicy: n/a
        Names: nginx.service
        NeedDaemonReload: 'no'
        Nice: '0'
        NoNewPrivileges: 'no'
        NonBlocking: 'no'
        NotifyAccess: none
        OOMPolicy: stop
        OOMScoreAdjust: '0'
        OnFailureJobMode: replace
        OnSuccessJobMode: fail
        PIDFile: /run/nginx.pid
        Perpetual: 'no'
        PrivateDevices: 'no'
        PrivateIPC: 'no'
        PrivateMounts: 'no'
        PrivateNetwork: 'no'
        PrivateTmp: 'no'
        PrivateUsers: 'no'
        ProcSubset: all
        ProtectClock: 'no'
        ProtectControlGroups: 'no'
        ProtectHome: 'no'
        ProtectHostname: 'no'
        ProtectKernelLogs: 'no'
        ProtectKernelModules: 'no'
        ProtectKernelTunables: 'no'
        ProtectProc: default
        ProtectSystem: 'no'
        RefuseManualStart: 'no'
        RefuseManualStop: 'no'
        ReloadResult: success
        ReloadSignal: '1'
        RemainAfterExit: 'no'
        RemoveIPC: 'no'
        Requires: sysinit.target system.slice
        Restart: 'no'
        RestartKillSignal: '15'
        RestartMaxDelayUSec: infinity
        RestartMode: normal
        RestartSteps: '0'
        RestartUSec: 100ms
        RestartUSecNext: 100ms
        RestrictNamespaces: 'no'
        RestrictRealtime: 'no'
        RestrictSUIDSGID: 'no'
        Result: success
        RootDirectoryStartOnly: 'no'
        RootEphemeral: 'no'
        RootImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        RuntimeDirectoryMode: '0755'
        RuntimeDirectoryPreserve: 'no'
        RuntimeMaxUSec: infinity
        RuntimeRandomizedExtraUSec: '0'
        SameProcessGroup: 'no'
        SecureBits: '0'
        SendSIGHUP: 'no'
        SendSIGKILL: 'yes'
        SetLoginEnvironment: 'no'
        Slice: system.slice
        StandardError: inherit
        StandardInput: 'null'
        StandardOutput: journal
        StartLimitAction: none
        StartLimitBurst: '5'
        StartLimitIntervalUSec: 10s
        StartupBlockIOWeight: '[not set]'
        StartupCPUShares: '[not set]'
        StartupCPUWeight: '[not set]'
        StartupIOWeight: '[not set]'
        StartupMemoryHigh: infinity
        StartupMemoryLow: '0'
        StartupMemoryMax: infinity
        StartupMemorySwapMax: infinity
        StartupMemoryZSwapMax: infinity
        StateChangeTimestamp: Mon 2026-12-07 14:17:25 UTC
        StateChangeTimestampMonotonic: '713164286'
        StateDirectoryMode: '0755'
        StatusErrno: '0'
        StopWhenUnneeded: 'no'
        SubState: running
        SuccessAction: none
        SurviveFinalKillSignal: 'no'
        SyslogFacility: '3'
        SyslogLevel: '6'
        SyslogLevelPrefix: 'yes'
        SyslogPriority: '30'
        SystemCallErrorNumber: '2147483646'
        TTYReset: 'no'
        TTYVHangup: 'no'
        TTYVTDisallocate: 'no'
        TasksAccounting: 'yes'
        TasksCurrent: '3'
        TasksMax: '639'
        TimeoutAbortUSec: 5s
        TimeoutCleanUSec: infinity
        TimeoutStartFailureMode: terminate
        TimeoutStartUSec: 1min 30s
        TimeoutStopFailureMode: terminate
        TimeoutStopUSec: 5s
        TimerSlackNSec: '50000'
        Transient: 'no'
        Type: forking
        UID: '[not set]'
        UMask: '0022'
        UnitFilePreset: enabled
        UnitFileState: enabled
        UtmpMode: init
        WantedBy: multi-user.target
        Wants: network-online.target
        WatchdogSignal: '6'
        WatchdogTimestampMonotonic: '0'
        WatchdogUSec: '0'
server-2 | CHANGED => 
    changed: true
    checksum: 80d6ffc245e8d1331fa3e1e46a3d64eceb1beb00
    dest: /var/www/html/index.html
    gid: 0
    group: root
    md5sum: 74d12d898328ebcab1743bc0088f69f9
    mode: '0644'
    owner: root
    size: 75
    src: /home/ubuntu/.ansible/tmp/ansible-tmp-1796653069.6212556-22503-228698734898232/.source.html
    state: file
    uid: 0
server-1 | CHANGED => 
    changed: true
    checksum: 80d6ffc245e8d1331fa3e1e46a3d64eceb1beb00
    dest: /var/www/html/index.html
    gid: 0
    group: root
    md5sum: 74d12d898328ebcab1743bc0088f69f9
    mode: '0644'
    owner: root
    size: 75
    src: /home/ubuntu/.ansible/tmp/ansible-tmp-1796653069.608466-22502-74565302626409/.source.html
    state: file
    uid: 0
server-1 | CHANGED | rc=0 >>
<h1>Hello from Ansible 👋</h1>
<p>This page was deployed by Ansible.</p>
server-2 | CHANGED | rc=0 >>
<h1>Hello from Ansible 👋</h1>
<p>This page was deployed by Ansible.</p>

PLAY [Install and configure Nginx] *********************************************

TASK [Gathering Facts] *********************************************************
ok: [server-2]
ok: [server-1]

TASK [Install Nginx] ***********************************************************
ok: [server-1]
ok: [server-2]

TASK [Start Nginx and enable it on boot] ***************************************
ok: [server-1]
ok: [server-2]

TASK [Deploy our index.html] ***************************************************
ok: [server-1]
ok: [server-2]

PLAY RECAP *********************************************************************
server-1                   : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   


PLAY [Install and configure Nginx] *********************************************

TASK [Gathering Facts] *********************************************************
ok: [server-1]
ok: [server-2]

TASK [Install Nginx] ***********************************************************
ok: [server-1]
ok: [server-2]

TASK [Start Nginx and enable it on boot] ***************************************
ok: [server-2]
ok: [server-1]

TASK [Deploy our index.html] ***************************************************
ok: [server-2]
ok: [server-1]

PLAY RECAP *********************************************************************
server-1                   : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   


PLAY [Install and configure Nginx] *********************************************

TASK [Gathering Facts] *********************************************************
ok: [server-2]
ok: [server-1]

TASK [Install Nginx] ***********************************************************
ok: [server-2]
ok: [server-1]

TASK [Start Nginx and enable it on boot] ***************************************
ok: [server-1]
ok: [server-2]

TASK [Deploy our index.html] ***************************************************
ok: [server-1]
ok: [server-2]

PLAY RECAP *********************************************************************
server-1                   : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   


PLAY [Install and configure Nginx] *********************************************

TASK [Gathering Facts] *********************************************************
ok: [server-1]
ok: [server-2]

TASK [Install Nginx] ***********************************************************
ok: [server-1]
ok: [server-2]

TASK [Start Nginx and enable it on boot] ***************************************
ok: [server-2]
ok: [server-1]

TASK [Deploy our index.html] ***************************************************
changed: [server-1]
changed: [server-2]

PLAY RECAP *********************************************************************
server-1                   : ok=4    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=4    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

server-2 | SUCCESS => 
    cache_update_time: 1796653338
    cache_updated: true
    changed: false
server-1 | SUCCESS => 
    cache_update_time: 1796653338
    cache_updated: true
    changed: false
server-2 | CHANGED => 
    changed: true
    name: nginx
    state: started
    status:
        ActiveEnterTimestamp: Mon 2026-12-07 14:17:25 UTC
        ActiveEnterTimestampMonotonic: '713164286'
        ActiveExitTimestampMonotonic: '0'
        ActiveState: active
        After: nss-lookup.target sysinit.target systemd-journald.socket system.slice network-online.target
            remote-fs.target basic.target
        AllowIsolate: 'no'
        AssertResult: 'yes'
        AssertTimestamp: Mon 2026-12-07 14:17:25 UTC
        AssertTimestampMonotonic: '713141598'
        Before: shutdown.target multi-user.target
        BlockIOAccounting: 'no'
        BlockIOWeight: '[not set]'
        CPUAccounting: 'yes'
        CPUAffinityFromNUMA: 'no'
        CPUQuotaPerSecUSec: infinity
        CPUQuotaPeriodUSec: infinity
        CPUSchedulingPolicy: '0'
        CPUSchedulingPriority: '0'
        CPUSchedulingResetOnFork: 'no'
        CPUShares: '[not set]'
        CPUUsageNSec: '29615000'
        CPUWeight: '[not set]'
        CacheDirectoryMode: '0755'
        CanFreeze: 'yes'
        CanIsolate: 'no'
        CanReload: 'yes'
        CanStart: 'yes'
        CanStop: 'yes'
        CapabilityBoundingSet: cap_chown cap_dac_override cap_dac_read_search cap_fowner
            cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable
            cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock
            cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct
            cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config
            cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override
            cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon
            cap_bpf cap_checkpoint_restore
        CleanResult: success
        CollectMode: inactive
        ConditionResult: 'yes'
        ConditionTimestamp: Mon 2026-12-07 14:17:25 UTC
        ConditionTimestampMonotonic: '713141591'
        ConfigurationDirectoryMode: '0755'
        Conflicts: shutdown.target
        ControlGroup: /system.slice/nginx.service
        ControlGroupId: '6238'
        ControlPID: '0'
        CoredumpFilter: '0x33'
        CoredumpReceive: 'no'
        DefaultDependencies: 'yes'
        DefaultMemoryLow: '0'
        DefaultMemoryMin: '0'
        DefaultStartupMemoryLow: '0'
        Delegate: 'no'
        Description: A high performance web server and a reverse proxy server
        DevicePolicy: auto
        Documentation: '"man:nginx(8)"'
        DynamicUser: 'no'
        ExecMainCode: '0'
        ExecMainExitTimestampMonotonic: '0'
        ExecMainPID: '2069'
        ExecMainStartTimestamp: Mon 2026-12-07 14:17:26 UTC
        ExecMainStartTimestampMonotonic: '714298789'
        ExecMainStatus: '0'
        ExecReload: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0
            ; code=(null) ; status=0/0 }'
        ExecReloadEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; flags= ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null)
            ; status=0/0 }'
        ExecStart: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:25 UTC] ; stop_time=[Mon
            2026-12-07 14:17:25 UTC] ; pid=2040 ; code=exited ; status=0 }'
        ExecStartEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; flags= ; start_time=[Mon 2026-12-07 14:17:25 UTC] ; stop_time=[Mon 2026-12-07
            14:17:25 UTC] ; pid=2040 ; code=exited ; status=0 }'
        ExecStartPre: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:25
            UTC] ; stop_time=[Mon 2026-12-07 14:17:25 UTC] ; pid=2038 ; code=exited ;
            status=0 }'
        ExecStartPreEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; flags= ; start_time=[Mon 2026-12-07 14:17:25 UTC]
            ; stop_time=[Mon 2026-12-07 14:17:25 UTC] ; pid=2038 ; code=exited ; status=0
            }'
        ExecStop: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; ignore_errors=yes ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExecStopEx: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; flags=ignore-failure ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExitType: main
        ExtensionImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        FailureAction: none
        FileDescriptorStoreMax: '0'
        FileDescriptorStorePreserve: restart
        FinalKillSignal: '9'
        FragmentPath: /usr/lib/systemd/system/nginx.service
        FreezerState: running
        GID: '[not set]'
        GuessMainPID: 'yes'
        IOAccounting: 'no'
        IOReadBytes: '[not set]'
        IOReadOperations: '[not set]'
        IOSchedulingClass: '2'
        IOSchedulingPriority: '4'
        IOWeight: '[not set]'
        IOWriteBytes: '[not set]'
        IOWriteOperations: '[not set]'
        IPAccounting: 'no'
        IPEgressBytes: '[no data]'
        IPEgressPackets: '[no data]'
        IPIngressBytes: '[no data]'
        IPIngressPackets: '[no data]'
        Id: nginx.service
        IgnoreOnIsolate: 'no'
        IgnoreSIGPIPE: 'yes'
        InactiveEnterTimestampMonotonic: '0'
        InactiveExitTimestamp: Mon 2026-12-07 14:17:25 UTC
        InactiveExitTimestampMonotonic: '713146345'
        InvocationID: 15b6443ad8414ce4af97805fac77e320
        JobRunningTimeoutUSec: infinity
        JobTimeoutAction: none
        JobTimeoutUSec: infinity
        KeyringMode: private
        KillMode: mixed
        KillSignal: '15'
        LimitAS: infinity
        LimitASSoft: infinity
        LimitCORE: infinity
        LimitCORESoft: '0'
        LimitCPU: infinity
        LimitCPUSoft: infinity
        LimitDATA: infinity
        LimitDATASoft: infinity
        LimitFSIZE: infinity
        LimitFSIZESoft: infinity
        LimitLOCKS: infinity
        LimitLOCKSSoft: infinity
        LimitMEMLOCK: '8388608'
        LimitMEMLOCKSoft: '8388608'
        LimitMSGQUEUE: '819200'
        LimitMSGQUEUESoft: '819200'
        LimitNICE: '0'
        LimitNICESoft: '0'
        LimitNOFILE: '524288'
        LimitNOFILESoft: '1024'
        LimitNPROC: '2132'
        LimitNPROCSoft: '2132'
        LimitRSS: infinity
        LimitRSSSoft: infinity
        LimitRTPRIO: '0'
        LimitRTPRIOSoft: '0'
        LimitRTTIME: infinity
        LimitRTTIMESoft: infinity
        LimitSIGPENDING: '2132'
        LimitSIGPENDINGSoft: '2132'
        LimitSTACK: infinity
        LimitSTACKSoft: '8388608'
        LoadState: loaded
        LockPersonality: 'no'
        LogLevelMax: '-1'
        LogRateLimitBurst: '0'
        LogRateLimitIntervalUSec: '0'
        LogsDirectoryMode: '0755'
        MainPID: '2069'
        ManagedOOMMemoryPressure: auto
        ManagedOOMMemoryPressureLimit: '0'
        ManagedOOMPreference: none
        ManagedOOMSwap: auto
        MemoryAccounting: 'yes'
        MemoryAvailable: '598654976'
        MemoryCurrent: '2641920'
        MemoryDenyWriteExecute: 'no'
        MemoryHigh: infinity
        MemoryKSM: 'no'
        MemoryLimit: infinity
        MemoryLow: '0'
        MemoryMax: infinity
        MemoryMin: '0'
        MemoryPeak: '5509120'
        MemoryPressureThresholdUSec: 200ms
        MemoryPressureWatch: auto
        MemorySwapCurrent: '0'
        MemorySwapMax: infinity
        MemorySwapPeak: '0'
        MemoryZSwapCurrent: '0'
        MemoryZSwapMax: infinity
        MountAPIVFS: 'no'
        MountImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        NFileDescriptorStore: '0'
        NRestarts: '0'
        NUMAPolicy: n/a
        Names: nginx.service
        NeedDaemonReload: 'no'
        Nice: '0'
        NoNewPrivileges: 'no'
        NonBlocking: 'no'
        NotifyAccess: none
        OOMPolicy: stop
        OOMScoreAdjust: '0'
        OnFailureJobMode: replace
        OnSuccessJobMode: fail
        PIDFile: /run/nginx.pid
        Perpetual: 'no'
        PrivateDevices: 'no'
        PrivateIPC: 'no'
        PrivateMounts: 'no'
        PrivateNetwork: 'no'
        PrivateTmp: 'no'
        PrivateUsers: 'no'
        ProcSubset: all
        ProtectClock: 'no'
        ProtectControlGroups: 'no'
        ProtectHome: 'no'
        ProtectHostname: 'no'
        ProtectKernelLogs: 'no'
        ProtectKernelModules: 'no'
        ProtectKernelTunables: 'no'
        ProtectProc: default
        ProtectSystem: 'no'
        RefuseManualStart: 'no'
        RefuseManualStop: 'no'
        ReloadResult: success
        ReloadSignal: '1'
        RemainAfterExit: 'no'
        RemoveIPC: 'no'
        Requires: sysinit.target system.slice
        Restart: 'no'
        RestartKillSignal: '15'
        RestartMaxDelayUSec: infinity
        RestartMode: normal
        RestartSteps: '0'
        RestartUSec: 100ms
        RestartUSecNext: 100ms
        RestrictNamespaces: 'no'
        RestrictRealtime: 'no'
        RestrictSUIDSGID: 'no'
        Result: success
        RootDirectoryStartOnly: 'no'
        RootEphemeral: 'no'
        RootImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        RuntimeDirectoryMode: '0755'
        RuntimeDirectoryPreserve: 'no'
        RuntimeMaxUSec: infinity
        RuntimeRandomizedExtraUSec: '0'
        SameProcessGroup: 'no'
        SecureBits: '0'
        SendSIGHUP: 'no'
        SendSIGKILL: 'yes'
        SetLoginEnvironment: 'no'
        Slice: system.slice
        StandardError: inherit
        StandardInput: 'null'
        StandardOutput: journal
        StartLimitAction: none
        StartLimitBurst: '5'
        StartLimitIntervalUSec: 10s
        StartupBlockIOWeight: '[not set]'
        StartupCPUShares: '[not set]'
        StartupCPUWeight: '[not set]'
        StartupIOWeight: '[not set]'
        StartupMemoryHigh: infinity
        StartupMemoryLow: '0'
        StartupMemoryMax: infinity
        StartupMemorySwapMax: infinity
        StartupMemoryZSwapMax: infinity
        StateChangeTimestamp: Mon 2026-12-07 14:17:25 UTC
        StateChangeTimestampMonotonic: '713164286'
        StateDirectoryMode: '0755'
        StatusErrno: '0'
        StopWhenUnneeded: 'no'
        SubState: running
        SuccessAction: none
        SurviveFinalKillSignal: 'no'
        SyslogFacility: '3'
        SyslogLevel: '6'
        SyslogLevelPrefix: 'yes'
        SyslogPriority: '30'
        SystemCallErrorNumber: '2147483646'
        TTYReset: 'no'
        TTYVHangup: 'no'
        TTYVTDisallocate: 'no'
        TasksAccounting: 'yes'
        TasksCurrent: '3'
        TasksMax: '639'
        TimeoutAbortUSec: 5s
        TimeoutCleanUSec: infinity
        TimeoutStartFailureMode: terminate
        TimeoutStartUSec: 1min 30s
        TimeoutStopFailureMode: terminate
        TimeoutStopUSec: 5s
        TimerSlackNSec: '50000'
        Transient: 'no'
        Type: forking
        UID: '[not set]'
        UMask: '0022'
        UnitFilePreset: enabled
        UnitFileState: enabled
        UtmpMode: init
        WantedBy: multi-user.target
        Wants: network-online.target
        WatchdogSignal: '6'
        WatchdogTimestampMonotonic: '0'
        WatchdogUSec: '0'
server-1 | CHANGED => 
    changed: true
    name: nginx
    state: started
    status:
        ActiveEnterTimestamp: Mon 2026-12-07 14:17:24 UTC
        ActiveEnterTimestampMonotonic: '712772948'
        ActiveExitTimestampMonotonic: '0'
        ActiveState: active
        After: systemd-journald.socket system.slice nss-lookup.target network-online.target
            basic.target sysinit.target remote-fs.target
        AllowIsolate: 'no'
        AssertResult: 'yes'
        AssertTimestamp: Mon 2026-12-07 14:17:24 UTC
        AssertTimestampMonotonic: '712750612'
        Before: shutdown.target multi-user.target
        BlockIOAccounting: 'no'
        BlockIOWeight: '[not set]'
        CPUAccounting: 'yes'
        CPUAffinityFromNUMA: 'no'
        CPUQuotaPerSecUSec: infinity
        CPUQuotaPeriodUSec: infinity
        CPUSchedulingPolicy: '0'
        CPUSchedulingPriority: '0'
        CPUSchedulingResetOnFork: 'no'
        CPUShares: '[not set]'
        CPUUsageNSec: '31777000'
        CPUWeight: '[not set]'
        CacheDirectoryMode: '0755'
        CanFreeze: 'yes'
        CanIsolate: 'no'
        CanReload: 'yes'
        CanStart: 'yes'
        CanStop: 'yes'
        CapabilityBoundingSet: cap_chown cap_dac_override cap_dac_read_search cap_fowner
            cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable
            cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock
            cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct
            cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config
            cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override
            cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon
            cap_bpf cap_checkpoint_restore
        CleanResult: success
        CollectMode: inactive
        ConditionResult: 'yes'
        ConditionTimestamp: Mon 2026-12-07 14:17:24 UTC
        ConditionTimestampMonotonic: '712750604'
        ConfigurationDirectoryMode: '0755'
        Conflicts: shutdown.target
        ControlGroup: /system.slice/nginx.service
        ControlGroupId: '6238'
        ControlPID: '0'
        CoredumpFilter: '0x33'
        CoredumpReceive: 'no'
        DefaultDependencies: 'yes'
        DefaultMemoryLow: '0'
        DefaultMemoryMin: '0'
        DefaultStartupMemoryLow: '0'
        Delegate: 'no'
        Description: A high performance web server and a reverse proxy server
        DevicePolicy: auto
        Documentation: '"man:nginx(8)"'
        DynamicUser: 'no'
        ExecMainCode: '0'
        ExecMainExitTimestampMonotonic: '0'
        ExecMainPID: '2068'
        ExecMainStartTimestamp: Mon 2026-12-07 14:17:26 UTC
        ExecMainStartTimestampMonotonic: '713907477'
        ExecMainStatus: '0'
        ExecReload: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0
            ; code=(null) ; status=0/0 }'
        ExecReloadEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; flags= ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null)
            ; status=0/0 }'
        ExecStart: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:24 UTC] ; stop_time=[Mon
            2026-12-07 14:17:24 UTC] ; pid=2039 ; code=exited ; status=0 }'
        ExecStartEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; flags= ; start_time=[Mon 2026-12-07 14:17:24 UTC] ; stop_time=[Mon 2026-12-07
            14:17:24 UTC] ; pid=2039 ; code=exited ; status=0 }'
        ExecStartPre: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:17:24
            UTC] ; stop_time=[Mon 2026-12-07 14:17:24 UTC] ; pid=2037 ; code=exited ;
            status=0 }'
        ExecStartPreEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; flags= ; start_time=[Mon 2026-12-07 14:17:24 UTC]
            ; stop_time=[Mon 2026-12-07 14:17:24 UTC] ; pid=2037 ; code=exited ; status=0
            }'
        ExecStop: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; ignore_errors=yes ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExecStopEx: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; flags=ignore-failure ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExitType: main
        ExtensionImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        FailureAction: none
        FileDescriptorStoreMax: '0'
        FileDescriptorStorePreserve: restart
        FinalKillSignal: '9'
        FragmentPath: /usr/lib/systemd/system/nginx.service
        FreezerState: running
        GID: '[not set]'
        GuessMainPID: 'yes'
        IOAccounting: 'no'
        IOReadBytes: '[not set]'
        IOReadOperations: '[not set]'
        IOSchedulingClass: '2'
        IOSchedulingPriority: '4'
        IOWeight: '[not set]'
        IOWriteBytes: '[not set]'
        IOWriteOperations: '[not set]'
        IPAccounting: 'no'
        IPEgressBytes: '[no data]'
        IPEgressPackets: '[no data]'
        IPIngressBytes: '[no data]'
        IPIngressPackets: '[no data]'
        Id: nginx.service
        IgnoreOnIsolate: 'no'
        IgnoreSIGPIPE: 'yes'
        InactiveEnterTimestampMonotonic: '0'
        InactiveExitTimestamp: Mon 2026-12-07 14:17:24 UTC
        InactiveExitTimestampMonotonic: '712754333'
        InvocationID: 0baccd4a59514ad7ab0e173953c3a8f9
        JobRunningTimeoutUSec: infinity
        JobTimeoutAction: none
        JobTimeoutUSec: infinity
        KeyringMode: private
        KillMode: mixed
        KillSignal: '15'
        LimitAS: infinity
        LimitASSoft: infinity
        LimitCORE: infinity
        LimitCORESoft: '0'
        LimitCPU: infinity
        LimitCPUSoft: infinity
        LimitDATA: infinity
        LimitDATASoft: infinity
        LimitFSIZE: infinity
        LimitFSIZESoft: infinity
        LimitLOCKS: infinity
        LimitLOCKSSoft: infinity
        LimitMEMLOCK: '8388608'
        LimitMEMLOCKSoft: '8388608'
        LimitMSGQUEUE: '819200'
        LimitMSGQUEUESoft: '819200'
        LimitNICE: '0'
        LimitNICESoft: '0'
        LimitNOFILE: '524288'
        LimitNOFILESoft: '1024'
        LimitNPROC: '2132'
        LimitNPROCSoft: '2132'
        LimitRSS: infinity
        LimitRSSSoft: infinity
        LimitRTPRIO: '0'
        LimitRTPRIOSoft: '0'
        LimitRTTIME: infinity
        LimitRTTIMESoft: infinity
        LimitSIGPENDING: '2132'
        LimitSIGPENDINGSoft: '2132'
        LimitSTACK: infinity
        LimitSTACKSoft: '8388608'
        LoadState: loaded
        LockPersonality: 'no'
        LogLevelMax: '-1'
        LogRateLimitBurst: '0'
        LogRateLimitIntervalUSec: '0'
        LogsDirectoryMode: '0755'
        MainPID: '2068'
        ManagedOOMMemoryPressure: auto
        ManagedOOMMemoryPressureLimit: '0'
        ManagedOOMPreference: none
        ManagedOOMSwap: auto
        MemoryAccounting: 'yes'
        MemoryAvailable: '609538048'
        MemoryCurrent: '2617344'
        MemoryDenyWriteExecute: 'no'
        MemoryHigh: infinity
        MemoryKSM: 'no'
        MemoryLimit: infinity
        MemoryLow: '0'
        MemoryMax: infinity
        MemoryMin: '0'
        MemoryPeak: '5681152'
        MemoryPressureThresholdUSec: 200ms
        MemoryPressureWatch: auto
        MemorySwapCurrent: '0'
        MemorySwapMax: infinity
        MemorySwapPeak: '0'
        MemoryZSwapCurrent: '0'
        MemoryZSwapMax: infinity
        MountAPIVFS: 'no'
        MountImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        NFileDescriptorStore: '0'
        NRestarts: '0'
        NUMAPolicy: n/a
        Names: nginx.service
        NeedDaemonReload: 'no'
        Nice: '0'
        NoNewPrivileges: 'no'
        NonBlocking: 'no'
        NotifyAccess: none
        OOMPolicy: stop
        OOMScoreAdjust: '0'
        OnFailureJobMode: replace
        OnSuccessJobMode: fail
        PIDFile: /run/nginx.pid
        Perpetual: 'no'
        PrivateDevices: 'no'
        PrivateIPC: 'no'
        PrivateMounts: 'no'
        PrivateNetwork: 'no'
        PrivateTmp: 'no'
        PrivateUsers: 'no'
        ProcSubset: all
        ProtectClock: 'no'
        ProtectControlGroups: 'no'
        ProtectHome: 'no'
        ProtectHostname: 'no'
        ProtectKernelLogs: 'no'
        ProtectKernelModules: 'no'
        ProtectKernelTunables: 'no'
        ProtectProc: default
        ProtectSystem: 'no'
        RefuseManualStart: 'no'
        RefuseManualStop: 'no'
        ReloadResult: success
        ReloadSignal: '1'
        RemainAfterExit: 'no'
        RemoveIPC: 'no'
        Requires: system.slice sysinit.target
        Restart: 'no'
        RestartKillSignal: '15'
        RestartMaxDelayUSec: infinity
        RestartMode: normal
        RestartSteps: '0'
        RestartUSec: 100ms
        RestartUSecNext: 100ms
        RestrictNamespaces: 'no'
        RestrictRealtime: 'no'
        RestrictSUIDSGID: 'no'
        Result: success
        RootDirectoryStartOnly: 'no'
        RootEphemeral: 'no'
        RootImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        RuntimeDirectoryMode: '0755'
        RuntimeDirectoryPreserve: 'no'
        RuntimeMaxUSec: infinity
        RuntimeRandomizedExtraUSec: '0'
        SameProcessGroup: 'no'
        SecureBits: '0'
        SendSIGHUP: 'no'
        SendSIGKILL: 'yes'
        SetLoginEnvironment: 'no'
        Slice: system.slice
        StandardError: inherit
        StandardInput: 'null'
        StandardOutput: journal
        StartLimitAction: none
        StartLimitBurst: '5'
        StartLimitIntervalUSec: 10s
        StartupBlockIOWeight: '[not set]'
        StartupCPUShares: '[not set]'
        StartupCPUWeight: '[not set]'
        StartupIOWeight: '[not set]'
        StartupMemoryHigh: infinity
        StartupMemoryLow: '0'
        StartupMemoryMax: infinity
        StartupMemorySwapMax: infinity
        StartupMemoryZSwapMax: infinity
        StateChangeTimestamp: Mon 2026-12-07 14:17:24 UTC
        StateChangeTimestampMonotonic: '712772948'
        StateDirectoryMode: '0755'
        StatusErrno: '0'
        StopWhenUnneeded: 'no'
        SubState: running
        SuccessAction: none
        SurviveFinalKillSignal: 'no'
        SyslogFacility: '3'
        SyslogLevel: '6'
        SyslogLevelPrefix: 'yes'
        SyslogPriority: '30'
        SystemCallErrorNumber: '2147483646'
        TTYReset: 'no'
        TTYVHangup: 'no'
        TTYVTDisallocate: 'no'
        TasksAccounting: 'yes'
        TasksCurrent: '3'
        TasksMax: '639'
        TimeoutAbortUSec: 5s
        TimeoutCleanUSec: infinity
        TimeoutStartFailureMode: terminate
        TimeoutStartUSec: 1min 30s
        TimeoutStopFailureMode: terminate
        TimeoutStopUSec: 5s
        TimerSlackNSec: '50000'
        Transient: 'no'
        Type: forking
        UID: '[not set]'
        UMask: '0022'
        UnitFilePreset: enabled
        UnitFileState: enabled
        UtmpMode: init
        WantedBy: multi-user.target
        Wants: network-online.target
        WatchdogSignal: '6'
        WatchdogTimestampMonotonic: '0'
        WatchdogUSec: '0'

PLAY [Update Nginx] ************************************************************

TASK [Gathering Facts] *********************************************************
ok: [server-1]
ok: [server-2]

TASK [Upgrade Nginx to latest] *************************************************
ok: [server-1]
ok: [server-2]

PLAY RECAP *********************************************************************
server-1                   : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=2    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

server-2 | CHANGED => 
    changed: true
    enabled: false
    name: nginx
    state: stopped
    status:
        ActiveEnterTimestamp: Mon 2026-12-07 14:22:29 UTC
        ActiveEnterTimestampMonotonic: '1017186235'
        ActiveExitTimestamp: Mon 2026-12-07 14:22:29 UTC
        ActiveExitTimestampMonotonic: '1017139406'
        ActiveState: active
        After: nss-lookup.target sysinit.target systemd-journald.socket system.slice network-online.target
            remote-fs.target basic.target
        AllowIsolate: 'no'
        AssertResult: 'yes'
        AssertTimestamp: Mon 2026-12-07 14:22:29 UTC
        AssertTimestampMonotonic: '1017163669'
        Before: shutdown.target multi-user.target
        BlockIOAccounting: 'no'
        BlockIOWeight: '[not set]'
        CPUAccounting: 'yes'
        CPUAffinityFromNUMA: 'no'
        CPUQuotaPerSecUSec: infinity
        CPUQuotaPeriodUSec: infinity
        CPUSchedulingPolicy: '0'
        CPUSchedulingPriority: '0'
        CPUSchedulingResetOnFork: 'no'
        CPUShares: '[not set]'
        CPUUsageNSec: '18401000'
        CPUWeight: '[not set]'
        CacheDirectoryMode: '0755'
        CanFreeze: 'yes'
        CanIsolate: 'no'
        CanReload: 'yes'
        CanStart: 'yes'
        CanStop: 'yes'
        CapabilityBoundingSet: cap_chown cap_dac_override cap_dac_read_search cap_fowner
            cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable
            cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock
            cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct
            cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config
            cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override
            cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon
            cap_bpf cap_checkpoint_restore
        CleanResult: success
        CollectMode: inactive
        ConditionResult: 'yes'
        ConditionTimestamp: Mon 2026-12-07 14:22:29 UTC
        ConditionTimestampMonotonic: '1017163660'
        ConfigurationDirectoryMode: '0755'
        Conflicts: shutdown.target
        ControlGroup: /system.slice/nginx.service
        ControlGroupId: '7318'
        ControlPID: '0'
        CoredumpFilter: '0x33'
        CoredumpReceive: 'no'
        DefaultDependencies: 'yes'
        DefaultMemoryLow: '0'
        DefaultMemoryMin: '0'
        DefaultStartupMemoryLow: '0'
        Delegate: 'no'
        Description: A high performance web server and a reverse proxy server
        DevicePolicy: auto
        Documentation: '"man:nginx(8)"'
        DynamicUser: 'no'
        ExecMainCode: '0'
        ExecMainExitTimestampMonotonic: '0'
        ExecMainPID: '4402'
        ExecMainStartTimestamp: Mon 2026-12-07 14:22:29 UTC
        ExecMainStartTimestampMonotonic: '1017186202'
        ExecMainStatus: '0'
        ExecReload: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0
            ; code=(null) ; status=0/0 }'
        ExecReloadEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; flags= ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null)
            ; status=0/0 }'
        ExecStart: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:22:29 UTC] ; stop_time=[Mon
            2026-12-07 14:22:29 UTC] ; pid=4401 ; code=exited ; status=0 }'
        ExecStartEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; flags= ; start_time=[Mon 2026-12-07 14:22:29 UTC] ; stop_time=[Mon 2026-12-07
            14:22:29 UTC] ; pid=4401 ; code=exited ; status=0 }'
        ExecStartPre: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:22:29
            UTC] ; stop_time=[Mon 2026-12-07 14:22:29 UTC] ; pid=4399 ; code=exited ;
            status=0 }'
        ExecStartPreEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; flags= ; start_time=[Mon 2026-12-07 14:22:29 UTC]
            ; stop_time=[Mon 2026-12-07 14:22:29 UTC] ; pid=4399 ; code=exited ; status=0
            }'
        ExecStop: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; ignore_errors=yes ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExecStopEx: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; flags=ignore-failure ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExitType: main
        ExtensionImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        FailureAction: none
        FileDescriptorStoreMax: '0'
        FileDescriptorStorePreserve: restart
        FinalKillSignal: '9'
        FragmentPath: /usr/lib/systemd/system/nginx.service
        FreezerState: running
        GID: '[not set]'
        GuessMainPID: 'yes'
        IOAccounting: 'no'
        IOReadBytes: '[not set]'
        IOReadOperations: '[not set]'
        IOSchedulingClass: '2'
        IOSchedulingPriority: '4'
        IOWeight: '[not set]'
        IOWriteBytes: '[not set]'
        IOWriteOperations: '[not set]'
        IPAccounting: 'no'
        IPEgressBytes: '[no data]'
        IPEgressPackets: '[no data]'
        IPIngressBytes: '[no data]'
        IPIngressPackets: '[no data]'
        Id: nginx.service
        IgnoreOnIsolate: 'no'
        IgnoreSIGPIPE: 'yes'
        InactiveEnterTimestamp: Mon 2026-12-07 14:22:29 UTC
        InactiveEnterTimestampMonotonic: '1017162747'
        InactiveExitTimestamp: Mon 2026-12-07 14:22:29 UTC
        InactiveExitTimestampMonotonic: '1017168350'
        InvocationID: c02cda4913af46029b5a6507ac9b8692
        JobRunningTimeoutUSec: infinity
        JobTimeoutAction: none
        JobTimeoutUSec: infinity
        KeyringMode: private
        KillMode: mixed
        KillSignal: '15'
        LimitAS: infinity
        LimitASSoft: infinity
        LimitCORE: infinity
        LimitCORESoft: '0'
        LimitCPU: infinity
        LimitCPUSoft: infinity
        LimitDATA: infinity
        LimitDATASoft: infinity
        LimitFSIZE: infinity
        LimitFSIZESoft: infinity
        LimitLOCKS: infinity
        LimitLOCKSSoft: infinity
        LimitMEMLOCK: '8388608'
        LimitMEMLOCKSoft: '8388608'
        LimitMSGQUEUE: '819200'
        LimitMSGQUEUESoft: '819200'
        LimitNICE: '0'
        LimitNICESoft: '0'
        LimitNOFILE: '524288'
        LimitNOFILESoft: '1024'
        LimitNPROC: '2132'
        LimitNPROCSoft: '2132'
        LimitRSS: infinity
        LimitRSSSoft: infinity
        LimitRTPRIO: '0'
        LimitRTPRIOSoft: '0'
        LimitRTTIME: infinity
        LimitRTTIMESoft: infinity
        LimitSIGPENDING: '2132'
        LimitSIGPENDINGSoft: '2132'
        LimitSTACK: infinity
        LimitSTACKSoft: '8388608'
        LoadState: loaded
        LockPersonality: 'no'
        LogLevelMax: '-1'
        LogRateLimitBurst: '0'
        LogRateLimitIntervalUSec: '0'
        LogsDirectoryMode: '0755'
        MainPID: '4402'
        ManagedOOMMemoryPressure: auto
        ManagedOOMMemoryPressureLimit: '0'
        ManagedOOMPreference: none
        ManagedOOMSwap: auto
        MemoryAccounting: 'yes'
        MemoryAvailable: '595501056'
        MemoryCurrent: '2523136'
        MemoryDenyWriteExecute: 'no'
        MemoryHigh: infinity
        MemoryKSM: 'no'
        MemoryLimit: infinity
        MemoryLow: '0'
        MemoryMax: infinity
        MemoryMin: '0'
        MemoryPeak: '2777088'
        MemoryPressureThresholdUSec: 200ms
        MemoryPressureWatch: auto
        MemorySwapCurrent: '0'
        MemorySwapMax: infinity
        MemorySwapPeak: '0'
        MemoryZSwapCurrent: '0'
        MemoryZSwapMax: infinity
        MountAPIVFS: 'no'
        MountImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        NFileDescriptorStore: '0'
        NRestarts: '0'
        NUMAPolicy: n/a
        Names: nginx.service
        NeedDaemonReload: 'no'
        Nice: '0'
        NoNewPrivileges: 'no'
        NonBlocking: 'no'
        NotifyAccess: none
        OOMPolicy: stop
        OOMScoreAdjust: '0'
        OnFailureJobMode: replace
        OnSuccessJobMode: fail
        PIDFile: /run/nginx.pid
        Perpetual: 'no'
        PrivateDevices: 'no'
        PrivateIPC: 'no'
        PrivateMounts: 'no'
        PrivateNetwork: 'no'
        PrivateTmp: 'no'
        PrivateUsers: 'no'
        ProcSubset: all
        ProtectClock: 'no'
        ProtectControlGroups: 'no'
        ProtectHome: 'no'
        ProtectHostname: 'no'
        ProtectKernelLogs: 'no'
        ProtectKernelModules: 'no'
        ProtectKernelTunables: 'no'
        ProtectProc: default
        ProtectSystem: 'no'
        RefuseManualStart: 'no'
        RefuseManualStop: 'no'
        ReloadResult: success
        ReloadSignal: '1'
        RemainAfterExit: 'no'
        RemoveIPC: 'no'
        Requires: sysinit.target system.slice
        Restart: 'no'
        RestartKillSignal: '15'
        RestartMaxDelayUSec: infinity
        RestartMode: normal
        RestartSteps: '0'
        RestartUSec: 100ms
        RestartUSecNext: 100ms
        RestrictNamespaces: 'no'
        RestrictRealtime: 'no'
        RestrictSUIDSGID: 'no'
        Result: success
        RootDirectoryStartOnly: 'no'
        RootEphemeral: 'no'
        RootImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        RuntimeDirectoryMode: '0755'
        RuntimeDirectoryPreserve: 'no'
        RuntimeMaxUSec: infinity
        RuntimeRandomizedExtraUSec: '0'
        SameProcessGroup: 'no'
        SecureBits: '0'
        SendSIGHUP: 'no'
        SendSIGKILL: 'yes'
        SetLoginEnvironment: 'no'
        Slice: system.slice
        StandardError: inherit
        StandardInput: 'null'
        StandardOutput: journal
        StartLimitAction: none
        StartLimitBurst: '5'
        StartLimitIntervalUSec: 10s
        StartupBlockIOWeight: '[not set]'
        StartupCPUShares: '[not set]'
        StartupCPUWeight: '[not set]'
        StartupIOWeight: '[not set]'
        StartupMemoryHigh: infinity
        StartupMemoryLow: '0'
        StartupMemoryMax: infinity
        StartupMemorySwapMax: infinity
        StartupMemoryZSwapMax: infinity
        StateChangeTimestamp: Mon 2026-12-07 14:22:29 UTC
        StateChangeTimestampMonotonic: '1017186235'
        StateDirectoryMode: '0755'
        StatusErrno: '0'
        StopWhenUnneeded: 'no'
        SubState: running
        SuccessAction: none
        SurviveFinalKillSignal: 'no'
        SyslogFacility: '3'
        SyslogLevel: '6'
        SyslogLevelPrefix: 'yes'
        SyslogPriority: '30'
        SystemCallErrorNumber: '2147483646'
        TTYReset: 'no'
        TTYVHangup: 'no'
        TTYVTDisallocate: 'no'
        TasksAccounting: 'yes'
        TasksCurrent: '3'
        TasksMax: '639'
        TimeoutAbortUSec: 5s
        TimeoutCleanUSec: infinity
        TimeoutStartFailureMode: terminate
        TimeoutStartUSec: 1min 30s
        TimeoutStopFailureMode: terminate
        TimeoutStopUSec: 5s
        TimerSlackNSec: '50000'
        Transient: 'no'
        Type: forking
        UID: '[not set]'
        UMask: '0022'
        UnitFilePreset: enabled
        UnitFileState: enabled
        UtmpMode: init
        WantedBy: multi-user.target
        Wants: network-online.target
        WatchdogSignal: '6'
        WatchdogTimestampMonotonic: '0'
        WatchdogUSec: '0'
server-1 | CHANGED => 
    changed: true
    enabled: false
    name: nginx
    state: stopped
    status:
        ActiveEnterTimestamp: Mon 2026-12-07 14:22:30 UTC
        ActiveEnterTimestampMonotonic: '1017877550'
        ActiveExitTimestamp: Mon 2026-12-07 14:22:29 UTC
        ActiveExitTimestampMonotonic: '1017819352'
        ActiveState: active
        After: systemd-journald.socket system.slice nss-lookup.target network-online.target
            basic.target sysinit.target remote-fs.target
        AllowIsolate: 'no'
        AssertResult: 'yes'
        AssertTimestamp: Mon 2026-12-07 14:22:30 UTC
        AssertTimestampMonotonic: '1017845393'
        Before: shutdown.target multi-user.target
        BlockIOAccounting: 'no'
        BlockIOWeight: '[not set]'
        CPUAccounting: 'yes'
        CPUAffinityFromNUMA: 'no'
        CPUQuotaPerSecUSec: infinity
        CPUQuotaPeriodUSec: infinity
        CPUSchedulingPolicy: '0'
        CPUSchedulingPriority: '0'
        CPUSchedulingResetOnFork: 'no'
        CPUShares: '[not set]'
        CPUUsageNSec: '23441000'
        CPUWeight: '[not set]'
        CacheDirectoryMode: '0755'
        CanFreeze: 'yes'
        CanIsolate: 'no'
        CanReload: 'yes'
        CanStart: 'yes'
        CanStop: 'yes'
        CapabilityBoundingSet: cap_chown cap_dac_override cap_dac_read_search cap_fowner
            cap_fsetid cap_kill cap_setgid cap_setuid cap_setpcap cap_linux_immutable
            cap_net_bind_service cap_net_broadcast cap_net_admin cap_net_raw cap_ipc_lock
            cap_ipc_owner cap_sys_module cap_sys_rawio cap_sys_chroot cap_sys_ptrace cap_sys_pacct
            cap_sys_admin cap_sys_boot cap_sys_nice cap_sys_resource cap_sys_time cap_sys_tty_config
            cap_mknod cap_lease cap_audit_write cap_audit_control cap_setfcap cap_mac_override
            cap_mac_admin cap_syslog cap_wake_alarm cap_block_suspend cap_audit_read cap_perfmon
            cap_bpf cap_checkpoint_restore
        CleanResult: success
        CollectMode: inactive
        ConditionResult: 'yes'
        ConditionTimestamp: Mon 2026-12-07 14:22:30 UTC
        ConditionTimestampMonotonic: '1017845384'
        ConfigurationDirectoryMode: '0755'
        Conflicts: shutdown.target
        ControlGroup: /system.slice/nginx.service
        ControlGroupId: '7318'
        ControlPID: '0'
        CoredumpFilter: '0x33'
        CoredumpReceive: 'no'
        DefaultDependencies: 'yes'
        DefaultMemoryLow: '0'
        DefaultMemoryMin: '0'
        DefaultStartupMemoryLow: '0'
        Delegate: 'no'
        Description: A high performance web server and a reverse proxy server
        DevicePolicy: auto
        Documentation: '"man:nginx(8)"'
        DynamicUser: 'no'
        ExecMainCode: '0'
        ExecMainExitTimestampMonotonic: '0'
        ExecMainPID: '4397'
        ExecMainStartTimestamp: Mon 2026-12-07 14:22:30 UTC
        ExecMainStartTimestampMonotonic: '1017877514'
        ExecMainStatus: '0'
        ExecReload: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; ignore_errors=no ; start_time=[n/a] ; stop_time=[n/a] ; pid=0
            ; code=(null) ; status=0/0 }'
        ExecReloadEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; -s reload ; flags= ; start_time=[n/a] ; stop_time=[n/a] ; pid=0 ; code=(null)
            ; status=0/0 }'
        ExecStart: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:22:30 UTC] ; stop_time=[Mon
            2026-12-07 14:22:30 UTC] ; pid=4396 ; code=exited ; status=0 }'
        ExecStartEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -g daemon on; master_process
            on; ; flags= ; start_time=[Mon 2026-12-07 14:22:30 UTC] ; stop_time=[Mon 2026-12-07
            14:22:30 UTC] ; pid=4396 ; code=exited ; status=0 }'
        ExecStartPre: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; ignore_errors=no ; start_time=[Mon 2026-12-07 14:22:30
            UTC] ; stop_time=[Mon 2026-12-07 14:22:30 UTC] ; pid=4394 ; code=exited ;
            status=0 }'
        ExecStartPreEx: '{ path=/usr/sbin/nginx ; argv[]=/usr/sbin/nginx -t -q -g daemon
            on; master_process on; ; flags= ; start_time=[Mon 2026-12-07 14:22:30 UTC]
            ; stop_time=[Mon 2026-12-07 14:22:30 UTC] ; pid=4394 ; code=exited ; status=0
            }'
        ExecStop: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; ignore_errors=yes ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExecStopEx: '{ path=/sbin/start-stop-daemon ; argv[]=/sbin/start-stop-daemon --quiet
            --stop --retry QUIT/5 --pidfile /run/nginx.pid ; flags=ignore-failure ; start_time=[n/a]
            ; stop_time=[n/a] ; pid=0 ; code=(null) ; status=0/0 }'
        ExitType: main
        ExtensionImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        FailureAction: none
        FileDescriptorStoreMax: '0'
        FileDescriptorStorePreserve: restart
        FinalKillSignal: '9'
        FragmentPath: /usr/lib/systemd/system/nginx.service
        FreezerState: running
        GID: '[not set]'
        GuessMainPID: 'yes'
        IOAccounting: 'no'
        IOReadBytes: '[not set]'
        IOReadOperations: '[not set]'
        IOSchedulingClass: '2'
        IOSchedulingPriority: '4'
        IOWeight: '[not set]'
        IOWriteBytes: '[not set]'
        IOWriteOperations: '[not set]'
        IPAccounting: 'no'
        IPEgressBytes: '[no data]'
        IPEgressPackets: '[no data]'
        IPIngressBytes: '[no data]'
        IPIngressPackets: '[no data]'
        Id: nginx.service
        IgnoreOnIsolate: 'no'
        IgnoreSIGPIPE: 'yes'
        InactiveEnterTimestamp: Mon 2026-12-07 14:22:29 UTC
        InactiveEnterTimestampMonotonic: '1017844199'
        InactiveExitTimestamp: Mon 2026-12-07 14:22:30 UTC
        InactiveExitTimestampMonotonic: '1017848504'
        InvocationID: c228cb490266421e8c5dc0b96c34a0d2
        JobRunningTimeoutUSec: infinity
        JobTimeoutAction: none
        JobTimeoutUSec: infinity
        KeyringMode: private
        KillMode: mixed
        KillSignal: '15'
        LimitAS: infinity
        LimitASSoft: infinity
        LimitCORE: infinity
        LimitCORESoft: '0'
        LimitCPU: infinity
        LimitCPUSoft: infinity
        LimitDATA: infinity
        LimitDATASoft: infinity
        LimitFSIZE: infinity
        LimitFSIZESoft: infinity
        LimitLOCKS: infinity
        LimitLOCKSSoft: infinity
        LimitMEMLOCK: '8388608'
        LimitMEMLOCKSoft: '8388608'
        LimitMSGQUEUE: '819200'
        LimitMSGQUEUESoft: '819200'
        LimitNICE: '0'
        LimitNICESoft: '0'
        LimitNOFILE: '524288'
        LimitNOFILESoft: '1024'
        LimitNPROC: '2132'
        LimitNPROCSoft: '2132'
        LimitRSS: infinity
        LimitRSSSoft: infinity
        LimitRTPRIO: '0'
        LimitRTPRIOSoft: '0'
        LimitRTTIME: infinity
        LimitRTTIMESoft: infinity
        LimitSIGPENDING: '2132'
        LimitSIGPENDINGSoft: '2132'
        LimitSTACK: infinity
        LimitSTACKSoft: '8388608'
        LoadState: loaded
        LockPersonality: 'no'
        LogLevelMax: '-1'
        LogRateLimitBurst: '0'
        LogRateLimitIntervalUSec: '0'
        LogsDirectoryMode: '0755'
        MainPID: '4397'
        ManagedOOMMemoryPressure: auto
        ManagedOOMMemoryPressureLimit: '0'
        ManagedOOMPreference: none
        ManagedOOMSwap: auto
        MemoryAccounting: 'yes'
        MemoryAvailable: '599519232'
        MemoryCurrent: '2539520'
        MemoryDenyWriteExecute: 'no'
        MemoryHigh: infinity
        MemoryKSM: 'no'
        MemoryLimit: infinity
        MemoryLow: '0'
        MemoryMax: infinity
        MemoryMin: '0'
        MemoryPeak: '2826240'
        MemoryPressureThresholdUSec: 200ms
        MemoryPressureWatch: auto
        MemorySwapCurrent: '0'
        MemorySwapMax: infinity
        MemorySwapPeak: '0'
        MemoryZSwapCurrent: '0'
        MemoryZSwapMax: infinity
        MountAPIVFS: 'no'
        MountImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        NFileDescriptorStore: '0'
        NRestarts: '0'
        NUMAPolicy: n/a
        Names: nginx.service
        NeedDaemonReload: 'no'
        Nice: '0'
        NoNewPrivileges: 'no'
        NonBlocking: 'no'
        NotifyAccess: none
        OOMPolicy: stop
        OOMScoreAdjust: '0'
        OnFailureJobMode: replace
        OnSuccessJobMode: fail
        PIDFile: /run/nginx.pid
        Perpetual: 'no'
        PrivateDevices: 'no'
        PrivateIPC: 'no'
        PrivateMounts: 'no'
        PrivateNetwork: 'no'
        PrivateTmp: 'no'
        PrivateUsers: 'no'
        ProcSubset: all
        ProtectClock: 'no'
        ProtectControlGroups: 'no'
        ProtectHome: 'no'
        ProtectHostname: 'no'
        ProtectKernelLogs: 'no'
        ProtectKernelModules: 'no'
        ProtectKernelTunables: 'no'
        ProtectProc: default
        ProtectSystem: 'no'
        RefuseManualStart: 'no'
        RefuseManualStop: 'no'
        ReloadResult: success
        ReloadSignal: '1'
        RemainAfterExit: 'no'
        RemoveIPC: 'no'
        Requires: system.slice sysinit.target
        Restart: 'no'
        RestartKillSignal: '15'
        RestartMaxDelayUSec: infinity
        RestartMode: normal
        RestartSteps: '0'
        RestartUSec: 100ms
        RestartUSecNext: 100ms
        RestrictNamespaces: 'no'
        RestrictRealtime: 'no'
        RestrictSUIDSGID: 'no'
        Result: success
        RootDirectoryStartOnly: 'no'
        RootEphemeral: 'no'
        RootImagePolicy: root=verity+signed+encrypted+unprotected+absent:usr=verity+signed+encrypted+unprotected+absent:home=encrypted+unprotected+absent:srv=encrypted+unprotected+absent:tmp=encrypted+unprotected+absent:var=encrypted+unprotected+absent
        RuntimeDirectoryMode: '0755'
        RuntimeDirectoryPreserve: 'no'
        RuntimeMaxUSec: infinity
        RuntimeRandomizedExtraUSec: '0'
        SameProcessGroup: 'no'
        SecureBits: '0'
        SendSIGHUP: 'no'
        SendSIGKILL: 'yes'
        SetLoginEnvironment: 'no'
        Slice: system.slice
        StandardError: inherit
        StandardInput: 'null'
        StandardOutput: journal
        StartLimitAction: none
        StartLimitBurst: '5'
        StartLimitIntervalUSec: 10s
        StartupBlockIOWeight: '[not set]'
        StartupCPUShares: '[not set]'
        StartupCPUWeight: '[not set]'
        StartupIOWeight: '[not set]'
        StartupMemoryHigh: infinity
        StartupMemoryLow: '0'
        StartupMemoryMax: infinity
        StartupMemorySwapMax: infinity
        StartupMemoryZSwapMax: infinity
        StateChangeTimestamp: Mon 2026-12-07 14:22:30 UTC
        StateChangeTimestampMonotonic: '1017877550'
        StateDirectoryMode: '0755'
        StatusErrno: '0'
        StopWhenUnneeded: 'no'
        SubState: running
        SuccessAction: none
        SurviveFinalKillSignal: 'no'
        SyslogFacility: '3'
        SyslogLevel: '6'
        SyslogLevelPrefix: 'yes'
        SyslogPriority: '30'
        SystemCallErrorNumber: '2147483646'
        TTYReset: 'no'
        TTYVHangup: 'no'
        TTYVTDisallocate: 'no'
        TasksAccounting: 'yes'
        TasksCurrent: '3'
        TasksMax: '639'
        TimeoutAbortUSec: 5s
        TimeoutCleanUSec: infinity
        TimeoutStartFailureMode: terminate
        TimeoutStartUSec: 1min 30s
        TimeoutStopFailureMode: terminate
        TimeoutStopUSec: 5s
        TimerSlackNSec: '50000'
        Transient: 'no'
        Type: forking
        UID: '[not set]'
        UMask: '0022'
        UnitFilePreset: enabled
        UnitFileState: enabled
        UtmpMode: init
        WantedBy: multi-user.target
        Wants: network-online.target
        WatchdogSignal: '6'
        WatchdogTimestampMonotonic: '0'
        WatchdogUSec: '0'
server-1 | CHANGED => 
    changed: true
    stderr: ''
    stderr_lines: <omitted>
    stdout: |-
        Reading package lists...
        Building dependency tree...
        Reading state information...
        The following packages will be REMOVED:
          nginx* nginx-common*
        0 upgraded, 0 newly installed, 2 to remove and 7 not upgraded.
        After this operation, 1604 kB disk space will be freed.
        (Reading database ... (Reading database ... 5%(Reading database ... 10%(Reading database ... 15%(Reading database ... 20%(Reading database ... 25%(Reading database ... 30%(Reading database ... 35%(Reading database ... 40%(Reading database ... 45%(Reading database ... 50%(Reading database ... 55%(Reading database ... 60%(Reading database ... 65%(Reading database ... 70%(Reading database ... 75%(Reading database ... 80%(Reading database ... 85%(Reading database ... 90%(Reading database ... 95%(Reading database ... 100%(Reading database ... 79342 files and directories currently installed.)
        Removing nginx (1.24.0-2ubuntu7.21) ...
        Removing nginx-common (1.24.0-2ubuntu7.21) ...
        Processing triggers for man-db (2.12.0-4build2) ...
        (Reading database ... (Reading database ... 5%(Reading database ... 10%(Reading database ... 15%(Reading database ... 20%(Reading database ... 25%(Reading database ... 30%(Reading database ... 35%(Reading database ... 40%(Reading database ... 45%(Reading database ... 50%(Reading database ... 55%(Reading database ... 60%(Reading database ... 65%(Reading database ... 70%(Reading database ... 75%(Reading database ... 80%(Reading database ... 85%(Reading database ... 90%(Reading database ... 95%(Reading database ... 100%(Reading database ... 79317 files and directories currently installed.)
        Purging configuration files for nginx-common (1.24.0-2ubuntu7.21) ...
        Processing triggers for ufw (0.36.2-6) ...
    stdout_lines: <omitted>
server-2 | CHANGED => 
    changed: true
    stderr: ''
    stderr_lines: <omitted>
    stdout: |-
        Reading package lists...
        Building dependency tree...
        Reading state information...
        The following packages will be REMOVED:
          nginx* nginx-common*
        0 upgraded, 0 newly installed, 2 to remove and 7 not upgraded.
        After this operation, 1604 kB disk space will be freed.
        (Reading database ... (Reading database ... 5%(Reading database ... 10%(Reading database ... 15%(Reading database ... 20%(Reading database ... 25%(Reading database ... 30%(Reading database ... 35%(Reading database ... 40%(Reading database ... 45%(Reading database ... 50%(Reading database ... 55%(Reading database ... 60%(Reading database ... 65%(Reading database ... 70%(Reading database ... 75%(Reading database ... 80%(Reading database ... 85%(Reading database ... 90%(Reading database ... 95%(Reading database ... 100%(Reading database ... 79342 files and directories currently installed.)
        Removing nginx (1.24.0-2ubuntu7.21) ...
        Removing nginx-common (1.24.0-2ubuntu7.21) ...
        Processing triggers for man-db (2.12.0-4build2) ...
        (Reading database ... (Reading database ... 5%(Reading database ... 10%(Reading database ... 15%(Reading database ... 20%(Reading database ... 25%(Reading database ... 30%(Reading database ... 35%(Reading database ... 40%(Reading database ... 45%(Reading database ... 50%(Reading database ... 55%(Reading database ... 60%(Reading database ... 65%(Reading database ... 70%(Reading database ... 75%(Reading database ... 80%(Reading database ... 85%(Reading database ... 90%(Reading database ... 95%(Reading database ... 100%(Reading database ... 79317 files and directories currently installed.)
        Purging configuration files for nginx-common (1.24.0-2ubuntu7.21) ...
        Processing triggers for ufw (0.36.2-6) ...
    stdout_lines: <omitted>

PLAY [Remove Nginx] ************************************************************

TASK [Gathering Facts] *********************************************************
ok: [server-2]
ok: [server-1]

TASK [Stop and disable Nginx] **************************************************
changed: [server-1]
changed: [server-2]

TASK [Remove Nginx completely] *************************************************
changed: [server-1]
changed: [server-2]

PLAY RECAP *********************************************************************
server-1                   : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=3    changed=2    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   


PLAY [Install my tools and create deploy user] *********************************

TASK [Gathering Facts] *********************************************************
ok: [server-1]
ok: [server-2]

TASK [Install git, curl and htop] **********************************************
ok: [server-1]
ok: [server-2]

TASK [Create deploy user] ******************************************************
changed: [server-2]
changed: [server-1]

PLAY RECAP *********************************************************************
server-1                   : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=3    changed=1    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   


PLAY [Install my tools and create deploy user] *********************************

TASK [Gathering Facts] *********************************************************
ok: [server-1]
ok: [server-2]

TASK [Install git, curl and htop] **********************************************
ok: [server-2]
ok: [server-1]

TASK [Create deploy user] ******************************************************
ok: [server-1]
ok: [server-2]

PLAY RECAP *********************************************************************
server-1                   : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   
server-2                   : ok=3    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0   

