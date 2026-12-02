# Secure Point-to-Site VPN to a Private Azure Linux VM

Remote employees need SSH access to a company Linux server running in Azure, but the server must not be reachable from the public internet. This project solves that with an **Azure Point-to-Site (P2S) VPN gateway** using **certificate authentication**. The VM has no public IP address, and SSH works only through the encrypted tunnel.

Built for CLO800 (Cloud Architecture & Administration, Seneca Polytechnic), Fall 2026.

![Architecture diagram](docs/architecture.png)

## Highlights

- **No public IP on the VM:** the server cannot be reached from the internet at all
- **Certificate authentication:** a self-signed root certificate trusted by Azure, and a client certificate kept on the user's PC
- **Encrypted tunnel:** OpenVPN (TLS over TCP 443) to a route-based VPN gateway
- **Least-privilege firewall:** the network security group allows SSH (TCP 22) only from the VPN client address pool
- **Tested both ways:** SSH works while the VPN is connected and times out once it disconnects

## How it secures access

1. **Authenticate:** the Azure VPN Client presents `AaronKing-P2SChildCert`. The gateway trusts it because it is signed by `AaronKing-P2SRootCert`, whose public key is uploaded to Azure. No password is shared.
2. **Encrypt:** an OpenVPN (TLS) tunnel forms across the internet to the gateway's public IP on TCP 443.
3. **Address and route:** the PC receives an address from the client pool (`10.105.0.0/24`) and a route to the VNet (`172.16.105.0/24`) through the tunnel.
4. **Filter:** the VM's network security group allows TCP 22 only from `10.105.0.0/24`.

Without the VPN, the PC has no route to `172.16.105.0/24`, and the VM has no public IP, so there is no other way in.

## IP address plan

| Component | Name | Address | Notes |
|---|---|---|---|
| Virtual network | AaronKing-VNet-CanadaCentral | 172.16.105.0/24 | 256 addresses; the default 10.0.0.0/16 was removed |
| Gateway subnet | GatewaySubnet | 172.16.105.0/27 | .0 to .31, reserved for the gateway |
| Workload subnet | WorkloadSubnet | 172.16.105.32/27 | .32 to .63, Linux VM |
| Linux VM | AaronKing-P2S-VM | 172.16.105.36 | Private only, no public IP |
| P2S client pool | Gateway P2S setting | 10.105.0.0/24 | Assigned to VPN clients; does not overlap the VNet |

## Build

### Resources

Seven resources in one resource group in Canada Central.

![Resource group](docs/screenshots/01-resource-group.png)

### Virtual network and subnets

The VNet uses only the assigned `172.16.105.0/24` range, split into two `/27` subnets. Azure requires the gateway subnet to be named exactly `GatewaySubnet`, and a `/27` leaves room for the gateway to grow.

![VNet address space](docs/screenshots/02-vnet-address-space.png)
![Subnets](docs/screenshots/03-subnets.png)

### VPN gateway

A route-based VPN gateway, SKU `VpnGw2AZ`, with a static Standard public IP.

![VPN gateway](docs/screenshots/04-vpn-gateway.png)

### Point-to-site configuration

Client pool `10.105.0.0/24`, OpenVPN (SSL) tunnel type, and Azure certificate authentication with the root certificate's public key uploaded.

![Point-to-site configuration](docs/screenshots/05-p2s-configuration.png)

### Certificates

Both certificates were generated with PowerShell. The root certificate is self-signed and only its public key is uploaded to Azure. The child certificate has the Client Authentication purpose and stays in the user's certificate store.

![Certificates generated in PowerShell](docs/screenshots/06-certificates-powershell.png)
![Certificates in certmgr](docs/screenshots/07-certificates-certmgr.png)

### Linux VM

Ubuntu Server 24.04 LTS, Standard D2s v3, in `WorkloadSubnet` at `172.16.105.36`, with no public IP and SSH key authentication.

![Linux VM](docs/screenshots/08-linux-vm.png)

### Network security group

The rule `Allow-SSH-from-P2S` (priority 100) allows TCP 22 only from the VPN client pool. The default `DenyAllInBound` rule blocks everything else from outside the VNet.

![NSG rules](docs/screenshots/09-nsg-ssh-from-p2s.png)

## Testing

| Test | Steps | Expected result |
|---|---|---|
| 1. VPN connects | Connect in the Azure VPN Client, then check `ipconfig` and the routes | Status shows Connected, the PC has a `10.105.0.x` address, and a route to `172.16.105.0/24` exists |
| 2. SSH over the private IP | `ssh azureuser@172.16.105.36`, then `hostname`, `whoami`, `ip addr`, `echo $SSH_CLIENT` | Login works; `ip addr` shows `172.16.105.36` and `$SSH_CLIENT` shows a `10.105.0.x` source |
| 3. VPN dependency | Exit SSH, disconnect the VPN, then `ssh -o ConnectTimeout=10 azureuser@172.16.105.36` | The route to `172.16.105.0/24` is gone and SSH times out |

All three tests passed. Tests 2 and 3 were shown in a live demo; the evidence for test 1 is below.

The Azure VPN Client shows **Connected** with certificate authentication. The PC received `10.105.0.2` and the routes `172.16.105.0/24` and `10.105.0.0/24`.

![Azure VPN Client connected](docs/screenshots/10-vpn-client-connected.png)

The gateway's Point-to-site Sessions blade lists the client certificate at `10.105.0.2`.

![Point-to-site sessions](docs/screenshots/11-p2s-sessions.png)

## Troubleshooting

| Problem | How I found it | Fix |
|---|---|---|
| The VM deployment failed | The top-level error was vague, so I opened the deployment's operation details, which showed that an **Azure Policy blocked the Premium SSD OS disk** | Redeployed the VM with a Standard SSD |
| The wrong resource type was being created | The form was for an Application Gateway, which is a web load balancer, not a VPN | Created the gateway from **Virtual network gateways** instead |
| The certificates had placeholder names | Noticed before uploading the root certificate | Regenerated them as `AaronKing-P2SRootCert` and `AaronKing-P2SChildCert` |

## Lessons learned

- A private IP is reachable only when something provides a route to it. Here, the VPN is that route.
- Root and client certificates create trust without sharing a password.
- `GatewaySubnet` needs its exact name and enough room to grow.
- Deployment errors often hide one level down, in the operation details.

## Next steps

- Define the deployment as infrastructure as code (Bicep or Terraform)
- Replace certificate authentication with Microsoft Entra ID authentication and multi-factor authentication
- Practise revoking a client certificate and confirm the client can no longer connect
- Send gateway and NSG flow logs to a Log Analytics workspace
- Compare this design with Azure Bastion for browser-based SSH

## Note

All Azure resources were deleted after recording to stop gateway charges. The public IP address and gateway in the screenshots no longer exist. Account details, subscription IDs, the certificate thumbprint, the gateway hostname and a local file path have been blurred.
