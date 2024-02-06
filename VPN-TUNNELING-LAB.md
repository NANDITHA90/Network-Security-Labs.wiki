# VPN TUNNELING 

## SET UP

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/77e43881-ed75-4538-a6d0-626cd990c99a)

**Configuring** the **Set-UP** :

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/0b080e6d-7e7b-417a-bfc6-8b0d48cd2438)

## Update the Security License 

> Updating it to **SECURITYK9**

> License : `license boot module c1900 technology-package securityk9`

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/8cdd1f06-774f-4139-a002-0acdfabdbc41)


> !**R1**
> 
> crypto isakmp policy 10
> 
> 
>  encryption aes 256
> 
>  authentication pre-share
> 
>  group 5
> 
> !
> 
> crypto isakmp key secretkey address 209.165.200.1
> 
> !
> 
> crypto ipsec transform-set R1-R3 esp-aes 256 esp-sha-hmac
> 
> !
> 
> crypto map IPSEC-MAP 10 ipsec-isakmp 
> 
>  set peer 209.165.200.1
> 
>  set pfs group5
> 
>  set security-association lifetime seconds 86400
> 
>  set transform-set R1->R3 
> 
>  match address 100
> 
> !
> 
> interface GigabitEthernet0/0
> 
>  crypto map IPSEC-MAP
> 
> !
> 
> access-list 100 permit ip 192.168.1.0 0.0.0.255 192.168.3.0 0.0.0.255



> !**R3**
> 
> crypto isakmp policy 10
> 
>  encryption aes 256
> 
>  authentication pre-share
> 
>  group 5
> 
> !
> 
> crypto isakmp key secretkey address 209.165.100.1
> 
> !
> 
> crypto ipsec transform-set R3-R1 esp-aes 256 esp-sha-hmac
> 
> !
> 
> crypto map IPSEC-MAP 10 ipsec-isakmp 
> 
>  set peer 209.165.100.1
> 
>  set pfs group5
> 
>  set security-association lifetime seconds 86400
> 
>  set transform-set R3->R1 
> 
>  match address 100
> 
> !
> 
> interface GigabitEthernet0/0
> 
>  crypto map IPSEC-MAP
> 
> !
> 
> access-list 100 permit ip 192.168.3.0 0.0.0.255 192.168.1.0 0.0.0.255


## Access (R1)

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/adbe03e0-b772-4e0a-9803-dd7339b3bd8c)

## Access (R3)

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/18819ba9-744d-425d-b63f-322498729a5f)

## Encryption & Authentication

###  R1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/909ab7ea-5cf5-4253-8053-c8121e196e5f)

###  R3

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/ccea85e9-b5eb-445d-8cd4-4804eb09a0aa)

## Secret Key

### R1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/bf967381-96b1-4ce0-8840-b112e1e08cdf)

### R3

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/5a739ffd-66cf-48f9-ae0f-3187862263f3)

## Transform Set

### R1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/15dfb702-6573-4fb2-a1a6-10a5b484f126)

### R3

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/d9ebf056-5290-4219-9042-042f1543cec3)

## IPSEC-MAP

### R1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/e03dc8cb-00b0-471b-bc09-0afe237ea236)

### R3

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/f3555902-7dd6-456b-be7e-960db31ceb60)

## Check IPSEC-MAP

### R1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/8a2a06b9-0b7d-42d3-b53f-6369f2cf7c9a)

### R3

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/d0916fd2-c377-4008-b42a-544c7cd55f8c)

## Pinging 

> Starting at **PC-A** (**192.168.1.10**) : Request Timed Out

> Starting **PC-B** (**192.168.3.10**) : Getting **Reply** from **192.168.1.10**

> At **PC-A** : Starts getting **Reply** from **192.168.3.10**

> **SUCCESSFUL**

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/82ca3a99-f455-4757-9b6a-8b87cb4b18ca)

## IPSEC SA

> Shows the Packets **Encrypted** and **Decrypted**

### R1

> **Local** Crypto End Point : **209.165.100.1**

> **Remote** Crypto End Point : **209.165.200.1**

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/60bca2f2-ea4b-4919-b63f-2afb1877e27a)

### R3

> **Local** Crypto End Point : **209.165.200.1**

> **Remote** Crypto End Point : **209.165.100.1**

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/cdb95988-2f0a-4e1a-9c3f-cd6ffe0f2d6a)

## Packet Transfer

> During Transfer, the Packet is **Encrypted** with **Different IP Address** (Not the Actual IP Address)

![39cc881a-0a9d-43f3-9248-d3c514546b1e](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/7765c0e9-8530-4a9d-a967-721acb52698e)


