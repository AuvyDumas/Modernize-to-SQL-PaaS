# Modernizing to PaaS & Securing Secrets on Azure

Deploying a fully managed **Azure SQL Database**, storing its credentials in **Azure Key Vault**, and giving a web server secure access to those credentials with a **Managed Identity**, so no password is stored in code.

---

## Overview

This project replaces a self-managed database VM with a managed platform service (PaaS) and secures how the web server reaches it. Microsoft handles patching, backups, and availability for the database, the password lives only in **Azure Key Vault**, and the web server authenticates with a **Managed Identity** so no credential is stored in code or on the server.

**Outcomes**

- Decommissioned the database VM and its associated disk and NIC
- Deployed an Azure SQL Server and Database on the Basic DTU tier
- Deployed an Azure Key Vault using the RBAC permission model
- Stored the SQL admin password as a Key Vault secret
- Enabled a system-assigned Managed Identity on the web server VM
- Granted that identity read-only access to secrets (least privilege)
- Verified database health through Azure Monitor metrics

---

## Skills Demonstrated

- Deploying and configuring managed PaaS services
- Decommissioning unused resources to avoid ongoing charges
- Azure SQL Database provisioning (DTU purchasing model, networking, backup redundancy)
- Secrets management with Azure Key Vault
- Secure secret access with system-assigned Managed Identities (no stored credential)
- Azure RBAC and the principle of least privilege
- Cost-aware configuration decisions
- Monitoring and observability with Azure Monitor

---

## Architecture

![Architecture diagram showing vm-web-01 reading a secret from Azure Key Vault and connecting to Azure SQL Database, with vm-db-01 decommissioned](architecture.svg)

The web server (`vm-web-01`) lives in its original resource group. The managed services (Key Vault, SQL Server and Database, and Azure Monitor metrics) live in `rg-lab03-auvy`. The old database VM, `vm-db-01`, was decommissioned and replaced by Azure SQL Database.

---

## Prerequisites

Complete these before starting.

- [ ] An active **Azure subscription** with access to the [Azure Portal](https://portal.azure.com)
- [ ] A web server VM, `vm-web-01`, and a database VM, `vm-db-01`, deployed in resource group `rg-lab02-auvy`
- [ ] `vm-web-01` is in the **Running** state

**Verify the prior environment**

1. Open the Azure Portal and go to **Resource groups**.
2. Open `rg-lab02-auvy`.
3. Confirm `vm-web-01` is listed with a status of **Running**. If it is stopped, select it, click **Start**, and wait until it is running.

---

## Naming Conventions

| Resource | Name | Notes |
|---|---|---|
| Resource group | `rg-lab03-auvy` | |
| SQL Server | `sql-server-auvy` | Globally unique, lowercase |
| SQL Database | `sqldb-app` | Use this exact name |
| Key Vault | `kv-lab03-auvy1` | Globally unique |
| Region | Central US | Keep all resources in the same region |

---

## Deployment Guide

### Phase 1: Decommission the Old Database VM

In a real migration you would move the data first, verify, and then shut down the old server. This project covers the final decommission step. Delete the resources instead of stopping them, because a stopped VM still incurs charges for its managed disk and reserved IP.

1. In the Azure Portal, open **Resource groups** > `rg-lab02-auvy`.
2. Locate the three resources tied to `vm-db-01`:
   - The virtual machine `vm-db-01`
   - Its OS disk (`vm-db-01_OsDisk_...`)
   - Its network interface (`vm-db-01-nic` or `vm-db-01VMNic`)
3. Select the checkbox next to each of the three resources.
4. Click **Delete**, type `delete` to confirm, and click **Delete**.

**Critical:** Do **not** delete the resource group or `vm-web-01`. If unsure which disk or NIC belongs to the DB VM, open each resource and check the **Overview** tab for the associated VM name.

**Verify:** Refresh the resource group. `vm-db-01`, its disk, and its NIC are gone. `vm-web-01` and its resources remain.

![Resource group rg-lab02-auvy after decommissioning, with vm-db-01 removed and vm-web-01 still present](screenshots/01-vm-db-decommissioned.png)

*The `rg-lab02-auvy` resource group after decommissioning: `vm-db-01`, its disk, and its NIC are gone, and `vm-web-01` remains.*

---

### Phase 2: Deploy Azure SQL Database (PaaS)

1. In the portal search bar, type **SQL databases** and select it (not "SQL servers").
2. Click the **dropdown arrow** next to **+ Create** and choose **SQL database** (not the *Free offer* option).

#### Basics tab

3. **Remove the free offer.** If a green banner reads *"Free offer applied!"*, click **Advanced configuration** or **Remove offer**. Confirm the banner is completely gone before continuing. While it is applied, the DTU-based tier is not available.
4. **Subscription:** leave the default.
5. **Resource group:** **Create new** > `rg-lab03-auvy` > **OK**.
6. **Database name:** clear the auto-filled value and enter `sqldb-app`.

7. **Server:** click **Create new** and configure the panel:
   - **Server name:** `sql-server-auvy`
   - **Location:** (US) Central US (or the closest available US region; keep all resources in the same region)
   - **Authentication method:** **Use SQL authentication**
     - *Not* Entra-only, *not* "Use both" (unnecessary complexity for this project)
   - **Server admin login:** `sqladmin`
   - **Password:** create a strong password and record it for Phase 4 (minimum 8 characters, with upper case, lower case, a number, and a special character)
   - Click **OK**.

8. **Want to use SQL elastic pool?** No
9. **Workload environment:** **Development**

10. Under **Compute + storage**, click **Configure database**.
11. Set the purchasing model to **DTU-based** and select the **Basic** service tier (5 DTUs).

12. Confirm the cost summary shows about **$4.99/month**, then click **Apply**.
13. If a *"Behavior when free offer limit reached"* section appears, select **Auto-pause the database until next month**.
14. **Backup storage redundancy:** **Locally-redundant backup storage (LRS)**. This is the cheapest option and is sufficient for a lab. Production would typically use zone- or geo-redundant storage.

#### Networking tab

15. **Connectivity method:** **Public endpoint** (the default *No access* makes the database unreachable, even from your own computer).
16. Set both toggles to **Yes**:
    - **Allow Azure services and resources to access this server**
    - **Add current client IP address**
17. **Connection policy:** Default. **Minimum TLS version:** TLS 1.2.

#### Security tab

18. **Enable Microsoft Defender for SQL:** **Not now** (about $15/server/month; skipped to avoid charges but recommended in production).

#### Additional settings tab

19. **Use existing data:** None. **Collation:** default `SQL_Latin1_General_CP1_CI_AS`. **Maintenance window:** System default.

#### Review + create

20. Confirm:
    - Tier: **Basic** (not General Purpose or Standard)
    - Estimated cost: about **$4.99/month**
    - Server: `sql-server-auvy`
    - Resource group: `rg-lab03-auvy`
21. Click **Create** and wait about 2 to 3 minutes.

**Verify:** Click **Go to resource**. The Overview shows database `sqldb-app` with status **Online**.

![sqldb-app Overview showing status Online and the Basic pricing tier](screenshots/02-sql-database-online.png)

*Database `sqldb-app` is online on the Basic pricing tier in `rg-lab03-auvy`.*

---

### Phase 3: Deploy Azure Key Vault

1. Search for **Key vaults** and click **+ Create**.

#### Basics tab

2. **Subscription:** default. **Resource group:** `rg-lab03-auvy`.
3. **Key vault name:** `kv-lab03-auvy1`.
4. **Region:** (US) Central US (the portal may default to another region, so change it).
5. **Pricing tier:** **Standard** (Premium only adds HSM-backed keys).
6. **Recovery options:**

   | Setting | Value | Reason |
   |---|---|---|
   | Soft-delete | Enabled (enforced) | Azure requires it |
   | Retention days | 90 | Standard |
   | Purge protection | **Disabled** | Enabling it blocks permanent deletion during cleanup for 90 days |

#### Access configuration tab

7. **Permission model:** **Azure role-based access control** (the default).

8. Leave all three **Resource access** checkboxes (VM deployment, ARM template deployment, disk encryption) **unchecked**.

#### Networking tab

9. Keep **Enable public access** checked, **Allow access from: All networks**, and no private endpoint.

#### Review + create

10. Confirm resource group, name, region (Central US), and Standard tier, then click **Create**.

**Verify:** Click **Go to resource**. The Overview displays the Vault URI, for example `https://kv-lab03-auvy1.vault.azure.net/`.

![Key Vault Overview showing the vault name and Vault URI](screenshots/03-key-vault-overview.png)

*Key Vault `kv-lab03-auvy1` on the Standard tier.*

#### Grant yourself access (required before Phase 4)

With RBAC, nobody has data-plane access by default, not even the vault creator. Browsing **Secrets** now returns *"You are unauthorized to view these contents."* This is expected.

1. In the Key Vault, open **Access control (IAM)**.
2. Click **+ Add** > **Add role assignment**.
3. **Role:** `Key Vault Administrator` > **Next**.
4. **Members:** **User, group, or service principal** > **+ Select members** > select your own account > **Select**.
5. Click **Review + assign** twice.
6. Wait 1 to 2 minutes for propagation.

---

### Phase 4: Store the SQL Password as a Secret

1. In the Key Vault, go to **Objects** > **Secrets**.
2. Click **+ Generate/Import** and fill in:

   | Field | Value |
   |---|---|
   | Upload options | Manual |
   | Name | `SqlAdminPassword` |
   | Secret value | The SQL admin password from Phase 2 |
   | Content type | Blank |
   | Activation / expiration dates | Unchecked (use expiration to force rotation in production) |
   | Enabled | Yes |

3. Click **Create**.

**Verify:** `SqlAdminPassword` appears with status **Enabled**. Opening the current version shows metadata but never the value, which Key Vault intentionally hides after storage.

![Key Vault Secrets page showing SqlAdminPassword with status Enabled](screenshots/04-secret-stored.png)

*The `SqlAdminPassword` secret is stored in Key Vault and Enabled. The value itself is never shown.*

---

### Phase 5: Enable Managed Identity & Grant Key Vault Access

A **Managed Identity** lets a resource prove who it is to other Azure services with no password stored anywhere. This project uses a **system-assigned** identity, which is tied to one resource and deleted automatically with it.

#### Part A: Enable the identity on the web VM

1. Go to **Resource groups** > `rg-lab02-auvy` > `vm-web-01`.
2. Open **Identity** (under *Security* in the left menu, or use the menu search box).
3. On the **System assigned** tab, switch **Status** to **On**.
4. Click **Save** and confirm with **Yes**.

**Verify:** An **Object (principal) ID** is displayed. Copy it for reference.

![vm-web-01 Identity page with the system-assigned managed identity status set to On and an Object ID](screenshots/05-managed-identity-on.png)

*The system-assigned Managed Identity is On for `vm-web-01`.*

#### Part B: Grant the identity read access to secrets

1. Open the Key Vault `kv-lab03-auvy1` > **Access control (IAM)**.
2. Click **+ Add** > **Add role assignment**.
3. **Role** tab: search for and select **Key Vault Secrets User** > **Next**.
4. **Members** tab:
   - **Assign access to:** **Managed identity**
   - **+ Select members** > **Managed identity:** **Virtual machine** > select `vm-web-01` > **Select**
   - **Next** (the *Conditions* tab is skipped automatically for managed identities)
5. On **Review + assign**, confirm:

   | Field | Expected value |
   |---|---|
   | Role | Key Vault Secrets User |
   | Scope | Path contains `kv-lab03-auvy1` |
   | Member name | `vm-web-01` |
   | Member type | Virtual machine |

6. Click **Review + assign** twice.

**Verify:** On **Access control (IAM)** > **Role assignments**, `vm-web-01` is listed with the role **Key Vault Secrets User** and type **VirtualMachines**.

![Key Vault role assignments showing Key Vault Administrator for the user account and Key Vault Secrets User for the vm-web-01 managed identity](screenshots/06-key-vault-role-assignments.png)

*Role assignments on the Key Vault: Key Vault Administrator for my account (setup) and Key Vault Secrets User for the `vm-web-01` managed identity (read only).*

---

### Phase 6: Validate with Azure Monitor

1. Search for **SQL databases** and open `sqldb-app`.

2. On the Overview, check **Pricing tier**:
   - **Basic**: use **DTU percentage**
   - **Free - General Purpose - Serverless**: use **CPU percentage**
3. In the left menu, expand **Monitoring** > **Metrics**.
4. Configure the chart: **Metric** = DTU percentage, **Aggregation** = Max.

**Verify:** A chart renders with a visible line and no errors, confirming the database is live, reachable, and observable.

![Azure Monitor metrics chart showing DTU percentage for sqldb-app](screenshots/07-azure-monitor-metrics.png)

*DTU percentage for `sqldb-app` in Azure Monitor, confirming the database is live and low-utilization.*

---

## Validation Checklist

- [ ] `vm-db-01`, its OS disk, and its NIC are deleted from `rg-lab02-auvy`
- [ ] `vm-web-01` is still running in `rg-lab02-auvy`
- [ ] Azure SQL Database `sqldb-app` is deployed on the **Basic** tier in `rg-lab03-auvy`
- [ ] Key Vault `kv-lab03-auvy1` is deployed in `rg-lab03-auvy`
- [ ] Secret `SqlAdminPassword` exists and is **Enabled**
- [ ] System-assigned Managed Identity is enabled on `vm-web-01` (Object ID present)
- [ ] `vm-web-01` holds the **Key Vault Secrets User** role on the Key Vault (RBAC)
- [ ] Azure Monitor Metrics chart shows DTU percentage (or CPU percentage) for `sqldb-app`

---

## Troubleshooting

| Issue | Likely cause | Resolution |
|---|---|---|
| SQL Database creation fails | Server name already taken | Use a more unique server name (for example add a number suffix) |
| Database deployed on *Free - General Purpose - Serverless* | Free offer wasn't removed before creation | The Basic DTU tier usually can't be applied afterward, and vCore options shown can cost $400+/month if applied accidentally. Keep the database as-is and use **CPU percentage** in Phase 6. Fully dismiss the free offer banner next time |
| `vm-web-01` missing from the role assignment member picker | Identity not saved or not yet propagated | Return to `vm-web-01` > **Identity**, confirm an Object ID exists, wait 60 seconds, retry |
| "You are unauthorized to view these contents" on Secrets | Your account has no RBAC role on the vault | Assign yourself **Key Vault Administrator** under **Access control (IAM)**, wait 1 to 2 minutes, refresh |
| Metrics chart shows no data | New database hasn't emitted metrics yet | Wait about 5 minutes and refresh |
| Database created with the wrong name | Name field wasn't cleared (Azure can't rename databases) | Delete the database, then **SQL databases** > **Create** > select the **existing** server, name it `sqldb-app` |

---

## Key Concepts

| Term | Definition |
|---|---|
| **PaaS** | Platform as a Service: the provider manages the underlying infrastructure |
| **Azure SQL Database** | Fully managed relational database service based on SQL Server |
| **Azure Key Vault** | Secure store for secrets, keys, and certificates |
| **Secret** | A sensitive value (password, API key) stored in Key Vault |
| **Managed Identity** | An Entra ID identity automatically managed for an Azure resource, with no password to store |
| **RBAC Role Assignment** | Grants an identity permissions on a resource via a standardized role |
| **Key Vault Secrets User** | Built-in role granting read-only access to secret values |
| **Least Privilege** | Granting only the minimum permissions needed |
| **Observability** | Using metrics, logs, and traces to understand system health |
| **DTU** | Database Transaction Unit: a blended measure of compute, memory, and I/O |
| **LRS** | Locally-redundant storage: replication within a single datacenter |

---

## Cleanup

Delete resources when finished to avoid charges.

1. Go to **Resource groups** > `rg-lab03-auvy`.
2. Click **Delete resource group**, type the group name to confirm, and click **Delete**.

This removes the SQL Server, SQL Database, and Key Vault in one action. Because purge protection was left disabled, the vault can also be purged from the soft-deleted list if you need to reuse the name immediately.

Optionally, repeat for `rg-lab02-auvy` if you no longer need `vm-web-01`. **Do not** delete it if you plan to build on this environment next.

---

## Lessons Learned and Next Steps

**Lessons learned**

- Portal defaults aren't always the right choice. The *Production* workload environment and the free-offer banner both change which tiers are available and can cost hundreds per month if missed.
- RBAC means no implicit access. Even the person who creates a Key Vault must assign themselves a role before reading or writing secrets.
- Separate duties by role. An administrator role for setup and a read-only role for the workload is a simple, real-world least-privilege pattern.
- Delete, don't stop. Stopped VMs still bill for disks and IPs.
- Read every field in the creation form. Some defaults, like connectivity set to *No access*, would have blocked the web server entirely.

**Possible improvements**

- Deploy everything with **Bicep** or **Terraform** instead of the portal
- Restrict Key Vault and SQL networking with **private endpoints** and VNet integration
- Use **Microsoft Entra authentication** for SQL so no SQL password is needed at all
- Add **Azure Monitor alerts** on DTU percentage
- Enable **Microsoft Defender for SQL** and Key Vault diagnostic logging
- Set secret **expiration dates** and automate rotation
- Use zone- or geo-redundant backups for production workloads
