# Release Note
##  v3.0.6
- Features:
  - feat(amf): Add AMFNetworkFeatureSupport5GS in amf config file (amf#29)
  - feat(amf): Support to send Unsubscribe message to UDM (amf#24)
  - feat(amf): Add locality in config and select SMF by locality (amf#37)
  - feat(amf): According to msg accessType to give Nas connection identify (amf#41)
  - feat(smf): multiple UPF support for v3.0.5 (smf#22)
  - feat(smf): P-CSCF IPv4 support for smf (needed for ims dnn) (smf#21)
  - feat(smf): Add PLMNList in config (smf#23)
  - feat(smf): Add locality in config and NF Profile of SMF (smf#25)
  - feat(udm): Maintain multiple provisioned home network keys (udm#6)
  - feat(udr): Add ipv4Addresses in NF Profile (udr#3)
  - feat(all): Add GitHub Action

- Bug fixes:

  - fix(amf): memory increase due to the IDGenerator's leakage to allocate (amf#23)
  - fix(amf): DeepEqual between pointer with entity bug (amf#20)
  - fix(amf): Initial UE Message before NGSetupRequest crash (amf#26)
  - fix(amf): panics when retransmission processing of Registration Accept (amf#17)
  - fix(amf): TestPDUSessionReleaseRequest failure due to missing PDUsessionResourceSetupRequest caused by missing locking (amf#25)
  - fix(amf): UE will not reconnect if the AMF reboots without sending a deregistration to UE (amf#32)
  - fix(amf): panics when receiving UeContextReleaseComplete continuously (amf#34)
  - fix(amf): Reject registration if old AMF transfer fails (amf#28)(amf#36)
  - fix(amf): Handled AUSF peer failure (amf#31)
  - fix(amf): failure to decode Registration Request(GUTI) (amf#35)
  - fix(amf): panics on receiving Deregistration Request after receiving UEContextReleaseComplete (amf#33)
  - fix(amf): Detach old ranUe when amfUe attaches new ranUe
  - fix(amf): HandleAuthenticationFailure() include RAND in AuthenticateRequest (amf#27)
  - fix(amf): not SendUpdateSmContextDeactivateUpCnxState if SmContext is not found
  - fix(amf): Remove redundant DetachRanUe
  - fix(amf): The sm-context is not modified when a service request (mo-data) is received (amf#38)
  - fix(amf): Error indication on NGAP request for a non-existent AMF-UE-NGAP-ID is incorrect (amf#39)
  - fix(amf): Responds to SecurityModeReject in a mobility update (amf#40)
  - fix(amf): fix member name of AuthenticationCtx.Link map
  - fix(smf): There is a memory increase in SMF due to the IDGenerator's leakage (smf#12)
  - fix(smf): condition of include PCO in PDU SessionEstablishmentAccept (smf#14)
  - fix(smf): Add handling of nasMessage.PDUSessionTypeIPv4IPv6 for getting EndPoint address (smf#13)
  - fix(smf): transition the state before sending pfcp message (smf#19)
  - fix(smf): 5GSM cause IE always presents in PDU session establishment accept (smf#20)
  - fix(smf): Add PDU Session Aggregate Maximum Bit Rate IE for NonGBR QoS flow
  - fix(smf): panic when UL/DL tunnels release
  - fix(smf): release UE IP when PDU release
  - fix(smf): handover send to ngap n3 ip
  - fix(smf): redundant PDU Session Resource setup requests
  - fix(smf): update PSA check pfcp Context state
  - fix(smf): empty NetworkInstacne value in first CreatePDR (smf#24)
  - fix(smf): GTP-TEID setting for target-RAN during XnHandover. (smf#26)
  - fix(smf): PDU Session Establishment panic without DNN for subscription (smf#28)
  - fix(udm): Add correct handling of Unsubscribe. (udm#4)
  - fix(udm): resynchronization process fails with determined values of SQN (udm#5)
  - fix(upf): When the UE send registration and deregistration repeatedly, the UPF drops with SEGV (upf#14)
  - fix(upf): Sync up to libgtp5gnl v0.3.0 for QER support (upf#17)
  - fix(upf): When DL data continues to flow without a Paging response, an error will occur due to double memory release in UPF (upf#15)
  - fix(upf): An abend may result in a bufBlk leak or NULL access. (upf#29)
  - fix(upf): fix PfcpAddNodeWithSeid preferIPv4 and typo
  - fix(upf): The spinlock should be released when we got failed in function (upf#22)
  - fix(upf): Fixed the IPv6 argument set in PfcpSockaddrToFSeid is that of IPv4 (upf#24)
  - fix(upf): Fixed index reference error in debug statement (upf#25)
  - fix(upf): Add missing \n in help message (upf#26)
  - fix(upf): Fixed globalXactId after that equal to MAX_XACT_ID (upf#30)
  - fix(upf): When DL data continues to flow without a Paging response,the UPF freezes when a buffer error occurs in the UPF. (upf#31)
  - fix(upf): When multiple PFCP Session Report Requests are sent to SMF and PFCP Session Report Responce is received, xact management information becomes abnormal. (upf#32)
  - fix(upf): SegFault due to Double Delete of PFCP Transaction. (upf#33)
  - fix(upf): Parsing PFCP Messages May Parse Information Other Than Received. (upf#34)
  - fix(upf): "spin_unlock" is executed twice on error. (upf#36)
  - fix(upf): UPF send multiple buffered packet by 1 GTP packet when paging (upf#37)
  - fix(ausf): Set RAND only if AMF doesn't send it. (ausf#3)
  - fix(ausf): fix member name of UeAuthenticationCtx.Links map
  - fix(webconsole): Support to modify a subscriber (webconsole#9)
  - fix(n3iwf): fix wrong AN-parameter format, and fix ping fail because gtp5g updated (n3iwf#5)
  - fix(nrf): Proper expiration time claim implementation, exp should be NumericDate (nrf#1)
  - fix(nrf): Update nf_management.go (nrf#2)

##  v3.0.5 
+ Bug Fixes
    + AMF: AMF Crash fix for accessing ue.AccessAndMobilitySubscriptionData null data[AMF#8]
    + AMF: Dicovery AMF param not json
    + AMF: Inner NAS security header type
    + AMF: S-NSSAI check PLMN support list
    + AMF: AMF panics at HandleRegistrationComplete when Mobility/PeriodicUpdateRegistration[AMF#11]
    + AMF: Default DNN selection
    + AMF: AMF fails to decode id-UERadioCapability in InitialContextSetupRequest[AMF#10]
    + AMF: ServiceRequest occurs two times when CM-CONNECTED transition[AMF#12]
    + AMF: Missing bit shift for NIA/NEA header bits [AMF#15]
    + AMF: Fix send to ran panic[AMF#16]
    + AMF: AMF Crash fix for accessing null nsiInformation [AMF#9]
    + AMF: NAS retransmission timer
    + free5gc: Fix version using module problem
    + free5gc: NEA2 crash issue
    + free5gc: SM policy nullable value
    + make: UPF build path
    + openapi: PCC rule & session rule nullable
    + PCF: Fix AMF status subscribe procedure
    + test: Check NAS PDU more carefully
    + test: Fix cwd bug in test script
    + test: Update SCTP module
    + N3IWF: Update N3IWF module
    + free5gc: Fix run.sh NF termination sequence
    + NSSF: Fix the faulty behavior when no NSI information exist for UE
    + test: Fix 5G GUTI octet 4 (four 1bits) in testfile - registration_test.go
    + SMF: Pick GitHub PR[#7] back
    + SMF: SMF crash when testing ULCL
    + SMF: Fix NewUEPreConfigPaths crash when there is only one UPF in path list
    + SMF: SMF crashes when connection and disconnection are repeated from multiple UEs[PFCP#4]
    + test: PDU session release request
    + test: Remove TestRequestTwoPDUSessoins from test.sh
    + test: Update module; fix length on NAS LastVisitedRegisterdTAI
    + UDM: Resolve the crash issue in the context.ManageSmData when slice information in the subscriber database is mismatched.
    + UDM: Crashes when it has zero length sNssaiList[UDM#2]
    + UPF: UPF CPU usage 100%
    + UPF: IPv4 subnet match failed in UPF
    + UPF: UPF fails to free PFCP resource
    + UPF: UPF fails to free buffered packet when repeatedly setting and releasing PDU session
    + UPF: Fixed force-kill script using UPFgtp0 (hotfix)
    + UPF: Crashed when receiving PDR
    + NAS: Requested NSSAI to models function
    + NAS: GitHub PR [#4]
    + NAS: Fix request type constant definition
    + NAS: NAS LastVisitedRegisteredTAI length fix[NAS#6]
    + NAS: 5G GUTI octet 4 to four 1bits[NAS#5]
    + NAS: fix S-NSSAI to models function[#115]
+ Features
    + all: Add license to all NFs
    + all: Add log level to config
    + all: Add stricter linter (FR5GC-1713, FR5GC-1722)
    + all: Lib go modulization
    + all: Make NFs as go modules individually
    + all: Remove src/app
    + all: Modify path_until from gofree5gc to free5gc
    + AMF: Add timer config
    + AMF: Enhance UE log at AMF
    + AMF: Handle SCTP notification event
    + build: Add Makefile for go-modulized NFs
    + CM: Add comments to the attributes in each NF config file
    + CM: Change sleep 1 to 0.1 in run.sh, modify first NRFAMFSet to NRF default addrress, fix wrong config IP, and set NFs new SBI IP/port
    + CM: Check config version
    + CM: Clarify data type in config
    + CM: Modify config file extension to .yaml
    + CM: Modify SBI IP and port config
    + free5gc: QER CP implementation
    + N3IWF: Change build to member methods
    + NF: Re-arrange NF path
    + NRF: Let NRF wait a while for handle other NF deregisteration
    + NRF/NSSF/AUSF/UDM/UDR/PCF: Add terminate feature
    + PCF: Add PCF mongo DB config
    + SMF: UPF selection includes S-NSSAI consideration
    + SMF: Add handle heartbeat request
    + test: Correct NGAP struct type
    + test: Modify test to use NF as module
    + UDM: Update module, add swap on util_3gpp:toSuci
    + UPF: Handle multi-interface in UPF
    + UPF: N4 QER parser
    + UPF: More detail settings in UPF README
    + webconsole: Support multi-smData in backend
    + NAS: Added AddPCscfIPv4Address for IMS support[NAS#7]
    + NGAP: define NGAP PPID constant
+ Refactor
    + AMF: Session management procedure at AMF
    + AMF: NGAP connection handling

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


