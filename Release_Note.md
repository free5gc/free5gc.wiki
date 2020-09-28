# Release Note
## v3.0.4
+ refactor:
    + refactor(upf): Move kernel dependency from UPF to UPDK
    + refactor(upf): Set mismatched packet log level to debug level
    + refactor(amf): event exposure service concurrency architecture
    + refactor(amf): use time.AfterFunc to implement timer
    + refactor(amf): refactor gmm fsm
    + refactor(amf): refactor sctp server
    + refactor(ngap): remove ngapSctp package
    + refactor(smf): upInfo into a object
    + refactor(pcf): modify pcf service for policyauthorization
    + refactor(pcf): modify pcf service for ampolice
    + refactor(pcf): BDTPolicy concurrent architecture done
    + refactor(nrf): nrf concurrent architectrue refactor
    + refactor(udm): udm concurrent architecture refactor
    + refactor(udr): udr concurrent architecture refactor
+ feature:
    + feat(upf): Support UPDK
    + feat(upf): Support packet matching with "PacketIn" in UPF
    + feat(amf): support “UeContextRequest“ handling
    + feat(ans): cause 5gmm to string function
    + feat(fsm): rewrite fsm lib
    + feat(smf): Gin logs output to logrus
    + feat(smf): Add CI test
    + feat(smf): remove up ip resource in config
    + feat(smf): change map to sync.Map (upfPool)
    + feat(smf): Finish pfcp concurrent architecture (verified)
    + feat(smf): finish concurrent pfcp architecture (work around)
    + feat(smf): Pass function pointer to pfcp_udp.run()
    + feat(smf): finish pfcp concurrent arch
    + feat(smf): change map to sync.map(http response queue)
    + feat(smf): add lock in upf struct
    + feat(pcf): Gin logs output to logrus
    + feat(pcf): Add CI test
    + feat(nrf): Gin logs output to logrus
    + feat(nrf): Add CI test
    + feat(udm): Gin logs output to logrus
    + feat(all): Add feature about separating Register IP and Binding IP
    + feat(all): Change build.sh to makefile
    + feat(all): Compose update to v3.0.4
+ bugfix:
    + fix(upf): Change epoll mode to level trigger
    + fix(upf): Bugfix about “any“ in flow description decoder
    + fix(amf): fix GUTI registration procedure
    + fix(amf): amf should handle security mode reject
    + fix(amf): extent t3513 expire time
    + fix(amf): CreateSmContextRequest error return type
    + fix(amf): nas encrypt payload before exchanging security context (#104)
    + fix(amf): change sctp lib to github.com/ishidawataru/sctp
    + fix(amf): fix NSSelectionGetForPduSession error handling (free5gc/amf#6 by am677)
    + fix(nas): fix mac algorithm switch case constant
    + fix(nas): remove GetRegistrationRequestWith5GMM
    + fix(smf): node ID FQDN issue
    + fix(smf): destination interface error in uplink
    + fix(smf): move to new flowdesc api
    + fix(smf): format string with print & govet
    + fix(smf): reply error response when dnn can't use
    + fix(pcf): modify pcf for go linter
    + fix(udm): correct subscribeToSharedDataProcedure
    + fix(udm): correct Subscribe procedure
    + fix(udm): fix udm context method
    + fix(udm): correct Sequence number format
    + fix(all): Fix free5GC coding style with golangci-lint

## v3.0.3
+ refactor:
    + refactor(amf): import NAS security algorithm from nas library
    + refactor(amf): modify SBI service of AMF to concurrent architecture
    + refactor(smf): Refactor user plane traffic routing Management (#26)
    + refactor(ausf): remove ausf handler
    + refactor(ausf): new sbi concurrent architecture
    + refactor(udr): modify amdata service to new architecture
+ feature:
    + feat(all): Update go version to go1.14.4
    + feat(all): Using go module to manage package
    + feat(amf): NAS security layer allow NEA0 (#47) from 3.0.3, test script use NEA0 as default
    + feat(smf): Support DNS IPv4/6 request from PCO (#77)
    + feat(smf): Reliable delivery of PFCP message
    + feat(udr): Support Resource (PFD Data & Individual PFD Data) in Nudr_DataRepository serviceSMF
    + feat(smf): Modify SMPolicyUpdateNotify handlerPCF:
    + feat(openapi): Add Nsmf_EventExposure in lib/openapi
    + feat(nas): add security package to handle NAS security algorithmfeat(nas): support NEA1 and NIA1 (#74)
    + feat(lib): add idgenerator package
+ bugfix:
    + fix(all): fix NF's logger level not properly set issue
    + fix(amf): handler don't quit on error (#68 fixed by mrlnc free5gc/amf#3)
    + fix(amf): correct NAS security encode/decode procedure (#60, #69, #73)
    + fix(smf): Correct ULCL procedure
    + fix(smf): Add PFCP Session Context for each PFCP Session
    + fix(smf): Handle PDU Session Type IPv4v6 (#72)
    + fix(smf): Missing Forwarding Parameters IE in PFCP Establishment Request (#44)
    + fix(ausf): Fix the UDM cannot find UDR problem (#59)
    + fix(udr): log level setting message
    + fix(bcf): DNN shall be present when the “afRoutReq“ attribute is present.Openapi:
    + fix(openapi): Fix linter

## v3.0.2
+ refactor:
    + (all) refactor coding style for NFs written in golang, including folder name, package name, and file name
    + (upf) refactor the method of UPF initialization
    + (all) merge NF config models to one file each
    + (openapi) move openapi clients to repo "openapi"
+ feature:
    + (all) logger support output to file
    + (openapi) Add Convert to convert interface
    + (all) support h2c mode for SBI, use h2c as default mode
    + (openapi) add serialize deserialize function
    + (infra) Add compose repository
+ bugfix:
    + (smf) fix duplicated pdu session handling in SMF
    + (nrf) fix subscribe time decode issue
    + (udm) op and opc decision rule
    + (smf) sm context release occur panic
    + (smf) fix A-UPF use NodeID not UPIP in DL
    + (amf) add ie nil check when handling handover request acknowledge
    + (amf) add missing ie sourceToTargetTransparentContaier to ngap message handoverRequest
    + (smf) fix ulcl workaround in release v3.0.0
    + (milenage) fix f1 function bug
    + (amf) fix generate Kamf P0 parameter

## v3.0.1
+ project:
    + Change the way we manage project. Using git submodule to manage hole
      project to let each NF and library has its own version control
    + Open source our library
+ Add document of SMF ULCL limitation
+ hotfix:
    + fix NRF return nil error (issue#12)
    + fix OPc crash error (issue#21)
    + update webconsole pakcage version to prevent security issue
    + SMF fix pdu session release procedure
    + fix pdu session release procedure test
+ SMF:
    + SMF support NF deregistration

## v3.0.0
+ AMF
    + Support SMF selection at PDU session establishment
    + Fix SUCI handling procedure
+ SMF
    + Feature
        + ULCL by config
        + Authorized QoS
    + Bugfix
        + PDU Session Establishment PDUAddress Information
        + PDU Session Establishment N1 Message
        + SMContext Release Procedure
+ UPF:
    + ULCL feature
    + support SDF Filter
    + support N9 interface
+ OAM
    + Get Registered UE Context API
    + OAM web UI to display Registered UE Context
+ N3IWF
    + Support Registration procedure for untrusted non-3GPP access
    + Support UE Requested PDU Session Establishment via Untrusted non-3GPP Access
+ UDM
    + SUCI to SUPI de-concealment
    + Notification 
        + Callback notification to NF ( in SDM service)
        + UDM initiated deregistration notification to NF ( in UECM service)

## v2.0.2
+ Add debug mode on NFs
+ Auto add Linux routing when UPF runs
+ Add AMF consumer for AM policy
+ Add SM policy
+ Allow security NIA0 and NEA0
+ Add handover feature
+ Add webui
+ Update license
+ Bugfix for incorrect DNN
+ Bugfix for NFs registering to NRF

## v2.0.1
+ Global
    + Update license and readme
    + Add Paging feature
    + Bugfix for AN release issue
    + Add URL for SBI in NFs' config

+ AMF
    + Add Paging feature
    + Bugfix for SCTP PPID to 60
    + Bugfix for UE release in testing
    + Bugfix for too fast send UP data in testing
    + Bugfix for sync with defaultc config in testing

+ SMF
    + Add Paging feature
    + Create PDR with FAR ID
    + Bugfix for selecting DNN fail handler

+ UPF
    + Sync config default address with Go NFs
    + Remove GTP tunnel by removing PDR/FAR
    + Bugfix for PFCP association setup
    + Bugfix for new PDR/FAR creating
    + Bugfix for PFCP session report
    + Bugfix for getting from PDR
    + Bugfix for log format and update logger version

+ PCF
    + Bugfix for lost field and method


