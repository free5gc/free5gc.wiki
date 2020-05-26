# Release Note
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


