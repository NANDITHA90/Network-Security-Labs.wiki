# ASA FIREWALL

## SET UP

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/531de318-87c7-4e1e-98c0-d78697bb1647)

##  1) Assign IP on the Cisco ASA and ISP Router And set int inside and outside on Cisco ASA

### PC2

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/f3b0ab43-aba6-4d68-9120-37d5fab8c348)
![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/7de8874d-92f9-41e0-99e1-c52d612a4b40)

> Security-level 100 = inside

> Security-level 0 = outside

> Security-level 1-99 = DMZ

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/815cde11-4837-42ae-95c2-bfae9de77731)

### ISP

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/92e3a130-d168-41f6-9eb4-1a30fdb2468c)

### At Server-PT (Google.com)

> Pinging 8.8.8.1

> Pinging 203.1.1.1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/ee1984e5-5ae6-4db0-afbc-419b9d8647e5)

## 2) Configure DHCP Server and DNS on Cisco ASA

> 172.16.1.5 - 172.16.1.6

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/81fbbfee-2eca-4abd-84bc-7638b3601f52)
![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/090c01f0-c8de-4820-aa76-7562bdd0f314)

### PC0

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/10f69594-d3c9-4257-803a-a3057d1df888)

### PC1

> DHCP

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/82f06e0f-2644-440e-a5e6-3ecd466f2abd)

### PC0

> Pinging 172.16.1.1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/1ec1cf89-4f86-4895-b8d9-9023977f8191)

### PC1

> Pinging 172.16.1.1

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/a3e5a07e-89cf-4a1d-93e2-c1d8e3f0947e)

## 3) Configure Default Route on Cisco ASA And Dynamic Route on Cisco ISP (OSPF 1)

### PC2

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/13ef52e2-83f1-49ff-ab81-6cb4b021e0bb)

### ISP

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/8bc906de-acc4-4d45-917a-686e319082eb)

## 4) Create Object Network and Enable NAT

### PC2

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/fde9c6aa-fc77-4245-a1b8-e9f8217c9413)

## 5) Create Access-List 

### PC2

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/6d6b7c9e-14ee-4ba5-bfe1-5b9da4e17a94)

> Until the command is executed (From PC2), it prints : **Request Timed Out**

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/a254d89c-3265-4345-b137-a0116ef46a19)

> After the Execution (From PC2 Terminal)

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/89c87e1b-69e8-4d02-aa2b-67d6cee5f837)

## 6) Verify NAT

> show xlate

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/6e866adc-a8d0-404f-9147-7da22a3ffd76)


