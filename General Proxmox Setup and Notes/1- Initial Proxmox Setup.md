# Initial Proxmox Setup

Rough notes on general Proxmox setup.

## Switch to the no-subscription repository

Right after installing, disable the Enterprise repositories. Without a subscription, PVE won't be able to update from them.

As of PVE 7:

1. Go to **Updates > Repositories**.
2. Click the **Enterprise** repo (usually the last one) and click **Disable**.
3. Click **Add** and select the **No-Subscription** repository.

> **Note:** On PVE 8 and later there is also a Ceph Enterprise repository. Disable it the same way (and add the Ceph No-Subscription repo only if you use Ceph).

## Refresh the template list

You might need to run this in the Proxmox host shell to update the list of container/VM templates:

```bash
pveam update
```
