# E2EE

- Creating a **Secure Channel** for Communication

- The **Message** is Received by the Receiver, only when he Types the **Correct Password**

## CONNECTION - `NOT SECURE`

### `1ST` CONNECT TO RECEIVER 

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/75d6ba5f-2450-4c5b-b6fa-7548cff6199b)

> Once Connected to the RECEIVER, Connect to the Sender.
>
> When the SENDER is connected, it Prompts with a Message to Enter the Message
>
> When the Message is entered, it reaches the Receiver only when he types the Correct Password

### `2ND` CONNECT TO SENDER

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/9eee459c-dad6-4d21-b859-901309b30e71)\

### WIRESHARK FOR CAPTURING PACKETS

> Here, We can observe that the Message which is `UNENCRYPTED` is Captured by the Wireshark, so the connection is not Secure.

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/b1a747c0-e3aa-48c5-865b-af0f619e524d)

## CONNECTION - `SECURE`

### `1ST` CONNECT TO RECEIVER 

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/02370548-a3e6-4578-9a2c-3f8e2c4cca2b)

### `2ND` CONNECT TO SENDER

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/8f179f6f-04de-4bc8-ad0a-44d1635f9889)

### WIRESHARK FOR CAPTURING PACKETS

> Here, We can observe that the Connection is **Secure**, as the Message is not Captured by the Wireshark as the Message is `ENCRYPTED`

![image](https://github.com/NANDITHA90/Network-Security-Labs/assets/85455463/4bc2d68c-0c4a-4bb5-83d2-ec117893fd12)
