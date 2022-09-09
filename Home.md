Tools are cool. This is the output from the flaky_test_tool.py from 2022-09-08

```
Test results
├── Docs PR Builds » master
├── Lint PR Builds » master
├── Pre-Commit PR Builds » master
├── Salt PR Alma Linux 8 x86_64 Py3 Pytest Builds » master
│   ├── 1917
│   ├── 1918
│   │   └── tests.pytests.scenarios.multimaster.test_multimaster.test_minion_reconnection_attempts
│   ├── 1919
│   │   ├── tests.pytests.scenarios.failover.multimaster.test_failover_master.test_pki
│   │   ├── tests.pytests.scenarios.failover.multimaster.test_failover_master.test_return_to_assigned_master
│   │   ├── tests.pytests.scenarios.failover.multimaster.test_failover_master.test_failover_to_second_master
│   │   ├── tests.pytests.scenarios.failover.multimaster.test_failover_master.test_minion_reconnection
│   │   └── tests.pytests.scenarios.failover.multimaster.test_failover_master.test_minions_alive_with_no_master
│   └── 1920
├── Salt PR Amazon Linux 2 x86_64 Py3 Pytest Builds » master
├── Salt PR Arch Linux x86_64 Py3 Pytest Builds » master
│   ├── 1991
│   ├── 1992
│   │   ├── tests.unit.netapi.rest_tornado.test_saltnado.TestDisbatchLocal.test_when_is_timed_out_then_all_collected_data_should_be_returned
│   │   └── tests.unit.transport.test_ipc.IPCMessagePubSubCase.test_async_reading_streamclosederror
│   ├── 1993
│   └── 1994
├── Salt PR CentOS 7 x86_64 Py3 M2Crypto Pytest Builds » master
│   ├── 1991
│   ├── 1992
│   │   ├── tests.pytests.functional.states.test_mysql.test_database_present_absent
│   │   ├── tests.pytests.functional.states.test_mysql.test_grants_present_absent
│   │   ├── tests.pytests.functional.states.test_mysql.test_user_present_absent
│   │   ├── tests.pytests.functional.states.test_mysql.test_user_present_absent_passwordless
│   │   └── tests.pytests.functional.states.test_mysql.test_user_present_absent_unixsocket
│   ├── 1993
│   └── 1994
├── Salt PR CentOS 7 x86_64 Py3 PyCryptodome Pytest Builds » master
├── Salt PR CentOS 7 x86_64 Py3 Pytest Builds » master
│   ├── 1983
│   │   └── tests.pytests.functional.modules.test_mysql.test_query
│   ├── 1984
│   ├── 1985
│   │   └── tests.pytests.functional.modules.test_mysql.test_query
│   └── 1986
├── Salt PR CentOS 7 x86_64 Py3 TCP Pytest Builds » master
│   ├── 1982
│   ├── 1983
│   │   ├── tests.pytests.functional.states.test_mysql.test_database_present_absent
│   │   └── tests.pytests.functional.states.test_mysql.test_grants_present_absent
│   ├── 1984
│   └── 1985
├── Salt PR CentOS Stream 8 x86_64 Py3 Pytest Builds » master
├── Salt PR CentOS Stream 9 x86_64 Py3 Pytest Builds » master
├── Salt PR Debian 10 amd64 Py3 Pytest Builds » master
├── Salt PR Debian 11 amd64 Py3 Pytest Builds » master
├── Salt PR Debian 11 arm64 Py3 Pytest Builds » master
├── Salt PR Fedora 35 x86_64 Py3 Pytest Builds » master
├── Salt PR FreeBSD 13.1 amd64 Py3 Pytest Builds » master
├── Salt PR Opensuse 15 x86_64 Py3 Pytest Builds » master
├── Salt PR PhotonOS 3.0 x86_64 Py3 Pytest Builds » master
│   ├── 1036
│   ├── 1037
│   │   ├── tests.pytests.functional.transport.zeromq.test_pub_server_channel.test_issue_36469_tcp
│   │   └── tests.unit.utils.test_process.TestSignalHandlingProcess.test_signal_processing_handle_signals_called
│   ├── 1038
│   └── 1039
├── Salt PR Ubuntu 18.04 amd64 Py3 Pytest Builds » master
├── Salt PR Ubuntu 20.04 amd64 Py3 M2Crypto Pytest Builds » master
├── Salt PR Ubuntu 20.04 amd64 Py3 PyCryptodome Pytest Builds » master
├── Salt PR Ubuntu 20.04 amd64 Py3 Pytest Builds » master
├── Salt PR Ubuntu 20.04 amd64 Py3 TCP Pytest Builds » master
│   ├── 1973
│   ├── 1974
│   ├── 1975
│   └── 1976
│       └── tests.integration.output.test_output.OutputReturnTest.test_output_highstate_falls_back_nested
├── Salt PR Ubuntu 20.04 arm64 Py3 Pytest Builds » master
├── Salt PR Ubuntu 22.04 amd64 Py3 M2Crypto Pytest Builds » master
├── Salt PR Ubuntu 22.04 amd64 Py3 PyCryptodome Pytest Builds » master
├── Salt PR Ubuntu 22.04 amd64 Py3 Pytest Builds » master
├── Salt PR Ubuntu 22.04 amd64 Py3 TCP Pytest Builds » master
├── Salt PR Windows 2016 x64 Py3 Pytest Builds » master
├── Salt PR Windows 2019 x64 Py3 Pytest Builds » master
└── Salt PR macOS 10.15 Catalina x86_64 Py3 Pytest Builds » master
    ├── 1960
    │   ├── tests.integration.modules.test_mac_user.MacUserModuleTest.test_mac_user_changes
    │   ├── tests.pytests.integration.minion.test_return_retries.test_publish_retry
    │   └── tests.pytests.scenarios.swarm.test_minion_swarm.test_ping
    ├── 1961
    │   ├── tests.integration.modules.test_mac_user.MacUserModuleTest.test_mac_user_changes
    │   └── tests.pytests.scenarios.swarm.test_minion_swarm.test_ping
    ├── 1962
    │   └── tests.integration.modules.test_mac_user.MacUserModuleTest.test_mac_user_changes
    └── 1963 
```