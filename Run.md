## Run

### A. Run the Core Network

**(Optional) Before you run the Core Network, it is better to drop the old NF Profiles in DB:**
```bash
mongo --eval "db.NfProfile.drop()" free5gc
```

Option 1. Run network function services individually.  For example, to run the AMF:

```bash
cd ~/free5gc
./bin/amf
```
NFs should be run in priority as below:
```
NRF > UDR > UDM > AUSF > NSSF > AMF > PCF > UPF > SMF > N3IWF
```
1. Other NFs will register to NRF
2. PCF will query AMF service via NRF
3. SMF will query AMF and PCF service via NRF, and set up PFCP association with UPF
4. N3IWF will set up NGAP connection to AMF


**Note: The N3IWF needs specific configuration, which is detailed in section B.**

Option 2. Run whole core network

```bash
cd ~/free5gc
./run.sh
```

### B. Run the N3IWF (Individually)

To run an instance of the N3IWF, make sure your system is equipped with three network interfaces: the first connects to the AMF, the second connects to the UPF, and the third is for IKE daemon.

Configure each interface with a suitable IP address.

Create an interface for IPSec traffic:

```bash
# replace <...> to suitable value
sudo ip link add ipsec0 type vti local <IKEBindAddress> remote 0.0.0.0 key <IPSecInterfaceMark>
```

Assign an address to this interface, then bring it up:

```bash
# replace <...> to suitable value
sudo ip address add <IPSecInterfaceAddress/CIDRPrefix> dev ipsec0
sudo ip link set dev ipsec0 up
```

Run the N3IWF (root privilege is required):

```bash
cd ~/free5gc/
sudo ./bin/n3iwf
```

### C. Run all-in-one with external RAN

Refer to this [sample config](./sample/ran_attach_config) if you wish to connect an external RAN with a complete free5GC core network.

### D. Deploy within containers

[free5gc-compose](https://github.com/free5gc/free5gc-compose/) provides a sample for the deployment of elements within containers.

