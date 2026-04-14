I found two ports open **139 and 445** so i tried smb file share enumeration.
## Command:`smbclient -L //<IP> -N `
## Raw output
``` Sharename       Type      Comment
        ---------       ----      -------
        Anonymous       Disk      
        IPC$            IPC       IPC Service (Samba Server 4.15.13-Ubuntu)
Reconnecting with SMB1 for workgroup listing.
smbXcli_negprot_smb1_done: No compatible protocol selected by server.
Protocol negotiation to server 10.129.166.220 (for a protocol between LANMAN1 and NT1) failed: NT_STATUS_INVALID_NETWORK_RESPONSE
Unable to connect with SMB1 -- no workgroup available

```
1. **Anonymous:** no need password verification
2. **IPC:** No need password but nothing important
