# OPNsense

OPNsense is a powerful FOSS router/firewall OS. Run it in a VM to have a full dedicated router on your home network.

For a more complete guide, see: <https://homenetworkguy.com/how-to/run-opnsense-in-proxmox-vm/>

## Summary

1. Go to [opnsense.org](https://opnsense.org/download/) and download the latest ISO, in DVD format.
2. Upload it to your Proxmox storage (or, on PVE 7+, use **Download from URL** directly in PVE).
3. Create a new VM as usual, with a few exceptions:
   - **Hard Disk** tab: give the VM 40+ GB of storage, and enable **IO Thread** in the advanced options.
   - **CPU** tab: give the VM 4 cores and turn **aes** on in the advanced options.
   - **Memory** tab: 8 GB RAM, **Ballooning Device** checked.
   - **Network** tab: any bridge will work. You can only add one NIC here, but you can add the rest later.
   - **Confirm** tab: uncheck **Start after created**.
