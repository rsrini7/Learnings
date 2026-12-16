# Microsoft Azure Storage (YG6T-SK8) & Microsoft 365 DNS (MO1591835) Outages: Host-Agent Memory Corruption and Regional DNS Collapse

Daily learning · December 16, 2026 · Incident review
*By Srinivasan Ragothaman ([@rsrini7](https://github.com/rsrini7))*

> **Core idea:** Between December 13 and December 14, 2026, Microsoft experienced two technically distinct cloud outages within 48 hours: an ~11-hour multi-region Azure Storage disruption (`YG6T-SK8`) triggered by `RDAgent` host-agent memory corruption—which rippled into 12+ Azure services and contributed to 287 IndiGo flight cancellations—followed hours later by an ~5-hour West Europe Azure DNS resolver fault (`MO1591835`) that cut off Microsoft 365 collaboration services. Both events demonstrate how failures in foundational infrastructure planes bypass application-level redundancy.

> [!NOTE]
> **Provenance & Observational Scope:** Operational windows, tracking identifiers (`YG6T-SK8` and `MO1591835`), preliminary root-cause summaries, and mitigation steps are drawn from Microsoft's Azure Status History, Microsoft 365 Service Health advisories, and Microsoft Learn platform documentation. Real-world aviation impact figures (287 cancelled flights out of 2,253 scheduled, 51,000+ affected passengers, and DGCA continuity guidance) are corroborated by India's Press Information Bureau (PIB) and news reporting. Because internal cloud host telemetry, crash dumps, and proprietary DNS control-plane code are not publicly auditable, the low-level failure mechanics are evaluated as an analytical systems architecture review based on Microsoft's published disclosures.

---

## 1. Foundations: Two Separate Foundation Planes

Cloud applications often assume that deploying across multiple virtual machines or availability zones insulates them from single-node failures. In practice, every cloud workload sits atop shared **control, host-management, and name-resolution planes** that sit *below* customer-managed redundancy.

Think of a modern cloud region like a high-rise apartment building:
- **Storage Host Plane (`YG6T-SK8`):** Like the building's pressurized water pumps and structural telemetry controllers. Even if an apartment has backup batteries, if the floor-level pump controller crashes, every unit depending on water (compute disks, databases, secrets vaults) stalls simultaneously.
- **Regional DNS & Edge Plane (`MO1591835`):** Like the building's street address sign and lobby directory. Even if every office inside is open and healthy, if the lobby directory stops resolving suite numbers, visitors and delivery couriers cannot reach their destination.

### Subsystems, Roles & Failure Modes

| Subsystem / Layer | Architectural Role | Incident | Observed Failure Mode |
|---|---|---|---|
| **Azure Fabric Controller** | Orchestrates physical server allocation, health monitoring, and guest/host lifecycle | `YG6T-SK8` | Marked physical storage servers unhealthy when host-agent heartbeats/health checks failed. |
| **Host Agent (`RDAgent`)** | Manages host-level server state, extensions, and lifecycle communication with Fabric Controller | `YG6T-SK8` | Experienced memory corruption, crashing or failing to start, halting storage request servicing. |
| **Azure Storage Stamps** | Distributed storage clusters backing disks, blobs, queues, and tables | `YG6T-SK8` | Dependent services (VMs, SQL, Cosmos DB, Key Vault) lost underlying storage I/O. |
| **Azure DNS (West Europe)** | Authoritative and recursive DNS resolution infrastructure for regional cloud endpoints | `MO1591835` | Backend resolver nodes in West Europe became unhealthy and intermittently unavailable. |
| **Azure Front Door (AFD)** | Global Anycast Layer 7 edge proxy routing client requests to healthy M365 backends | `MO1591835` | Surfaced initial routing/resolution failures, blocking European user access to M365 workloads. |
| **Navitaire / Airline Check-In** | Third-party reservation and departure control platform hosted on Azure | `YG6T-SK8` | Lost storage-backed reservation/check-in availability, forcing manual boarding passes. |

---

## 2. Architectural Visual: Side-by-Side Failure Planes

![Microsoft Azure Storage and M365 DNS Outages Architecture](assets/Microsoft-Azure-Storage-M365-DNS-Outages-Dec-2026.svg)

---

## 3. Incident 1 (`YG6T-SK8`): Azure Storage & `RDAgent` Memory Corruption

### 3.1 What `RDAgent` Does in Azure's Architecture

In Azure's server architecture (originating from Microsoft's internal "RedDog" cloud OS), `RDAgent` is a core lifecycle and health-management agent bridging the physical host/guest boundary and the **Azure Fabric Controller**. On Azure virtual machines, `RdAgent` runs alongside `WindowsAzureGuestAgent`, communicating with the host fabric over the non-routable virtual IP `168.63.129.16` (Wireserver) to report heartbeats, stage updates, and execute lifecycle commands. On physical storage servers, the **Host Agent (`RDAgent`)** performs the analogous role of managing the host server's operational state and reporting health to the storage/fabric control plane.

### 3.2 Mechanism: Memory Corruption & Unhealthy Server Cascade

Starting at approximately **17:20–17:30 UTC on December 13, 2026**, Microsoft observed elevated failure rates across Azure Storage in multiple regions:

1. **Suspected Rollout Trigger:** Microsoft's initial investigation indicated the failures were likely associated with a recent software or configuration change deployed to the storage host fleet. Pausing standard global deployment activities stabilized the rate of newly failing servers.
2. **Memory Corruption Loop:** Inside the Host Agent (`RDAgent`), **memory corruption** caused the agent process to terminate unexpectedly or fail during startup. Memory corruption in native or mixed-mode host daemons typically stems from use-after-free, buffer overruns, or unguarded pointer/state deserialization across agent restarts—leaving corrupted persisted state on disk or in shared memory that causes immediate re-crashes on respawn.
3. **Fabric Health Eviction:** When `RDAgent` fails to start or maintain heartbeats, the Fabric Controller transitions the underlying physical storage server into an **unhealthy** state, pulling it out of active request servicing to prevent silent data inconsistency.
4. **Cascading Downstream Impact:** Because Azure Storage is the persistence substrate for higher-level PaaS and IaaS offerings, at least **12 major Azure services** degraded concurrently: Virtual Machines (VMs), Virtual Machine Scale Sets (VMSS), Azure SQL Database, Azure Cosmos DB, App Service, Key Vault, Service Bus, Event Hubs, Azure Backup, and Azure Container Registry.

```mermaid
sequenceDiagram
    participant Rollout as Deployment Pipeline
    participant Host as Storage Host (RDAgent)
    participant Fabric as Azure Fabric Controller
    participant Services as Downstream Azure Services

    Rollout->>Host: Deploy software or config update
    Host->>Host: Memory corruption triggers crash loop
    Host--xFabric: Heartbeat and health checks fail
    Fabric->>Host: Mark storage node unhealthy (halt I/O)
    Services--xHost: VMs, SQL, Cosmos DB, Key Vault stall
    Note over Rollout,Fabric: Mitigation: Pause global rollouts
    Fabric->>Host: Clear corrupted agent state and restart RDAgent
    Host->>Fabric: Healthy heartbeat restored (no full host reboot)
```

### 3.3 Recovery Without Full Host Reboots

Rebooting thousands of physical storage servers simultaneously risks prolonged data-rebuilding storms and massive cluster capacity drops. Instead, Microsoft engineers validated a targeted remediation procedure that **cleared the corrupted agent state and restarted `RDAgent` in-place** without requiring a full physical server reboot. Automated recovery scripts handled the majority of stamps, supplemented by manual engineering intervention on stubborn storage clusters. Customer data remained intact with no reported permanent data loss, and Microsoft explicitly ruled out any cyberattack.

### 3.4 Real-World Impact: IndiGo & Aviation Operations

The outage occurred during late-night / early-morning peak departure waves in India (early hours of December 14 IST). India's largest carrier, **IndiGo**—which relies on Azure-hosted reservation and departure control systems (via technology partner Navitaire)—lost automated booking and check-in availability:
- **Scale of Disruption:** Out of **2,253 scheduled flights** for December 14, IndiGo cancelled **287 flights** (~12% of its daily schedule) to contain cascading delays, affecting **more than 51,000 passengers** across hubs including Delhi, Mumbai, Bengaluru, Hyderabad, and Kolkata.
- **Manual Fallback:** Airport staff activated backup protocols around 00:30 IST and issued **handwritten boarding passes** until primary systems stabilized around 06:30 IST.
- **Regulatory Response:** India's Ministry of Civil Aviation and the Directorate General of Civil Aviation (DGCA) reinforced mandatory business-continuity and IT failover expectations for airline reservation infrastructure.

---

## 4. Incident 2 (`MO1591835`): Microsoft 365 & Azure DNS in West Europe

Hours after the Azure Storage recovery, a **completely separate** incident (`MO1591835`) struck European Microsoft 365 users on **December 14, 2026** (roughly **11:05 UTC to 16:00 UTC**, ~5 hours).

### 4.1 Mechanism: Regional DNS Resolver Node Unavailability

1. **Unhealthy DNS Backend Nodes:** Network-level faults caused backend nodes in the **West Europe Azure DNS resolver infrastructure** to become unhealthy and intermittently unavailable.
2. **Edge & Front Door Impact:** Because clients and edge proxies rely on DNS resolution to locate healthy **Azure Front Door (AFD)** Points of Presence (PoPs) and backend service VIPs, the issue initially surfaced as AFD routing failures.
3. **Asymmetric Workload Blast Radius:**
   - **Impacted:** Microsoft Teams (chats, meetings, file tabs), SharePoint Online, OneDrive for Business, Office for the Web, Microsoft Defender for Office 365, Microsoft Graph, and the **Microsoft 365 Admin Center**.
   - **Largely Unaffected:** Exchange Online / Outlook continued operating normally for most users, as mail transport and mailbox routing paths did not depend on the degraded West Europe resolution path.
4. **Mitigation:** Microsoft mitigated `MO1591835` by **rerouting affected regional traffic away from the unhealthy West Europe DNS infrastructure** to alternate healthy cloud nodes, followed by telemetry verification before closing the incident.

```mermaid
flowchart LR
    Client["European M365 Clients"] -->|"DNS Query"| WEU_DNS["West Europe Azure DNS Nodes"]
    WEU_DNS -->|"Intermittent Failure / Unhealthy"| AFD["Azure Front Door (AFD)"]
    WEU_DNS -.->|"Mitigation: Traffic Rerouted"| Alt_DNS["Alternate Healthy DNS / Edge"]
    AFD -->|"Blocked / Degraded"| M365["Teams, SharePoint, OneDrive, Admin Center"]
    Alt_DNS -->|"Restored Ingress"| M365
    Client -->|"Separate Mail Path"| EXO["Exchange Online (Largely Unaffected)"]
```

---

## 5. Production Implementations & Resilience Recipes

When a cloud provider's storage host plane or regional DNS plane degrades, application-level retries against the *same* endpoint only amplify congestion. Resilient clients must combine **bounded retries with jitter**, **cross-region read fallbacks (RA-GRS)**, and **synthetic DNS/edge diagnostics**.

### 5.1 Python: Azure Blob Storage Client with RA-GRS Read Fallback & Bounded Retries

Using the official `azure-storage-blob` SDK, configure `LocationMode.SECONDARY` fallback for read-heavy workloads (such as flight manifests, boarding pass lookups, or cached configuration) alongside capped exponential backoff so a primary region storage stall does not hang worker threads indefinitely:

```python
from azure.storage.blob import BlobServiceClient, ExponentialRetry
from azure.core.exceptions import AzureError, ServiceResponseError
from azure.storage.common import LocationMode
import logging

logger = logging.getLogger("storage_resilience")

def create_resilient_blob_client(account_url: str, credential) -> BlobServiceClient:
    """Configure bounded exponential backoff and secondary-region read fallback."""
    retry_policy = ExponentialRetry(
        initial_backoff=1,       # 1s base delay
        increment_base=2,        # exponential factor
        retry_total=3,           # cap retries to avoid thread-pool exhaustion
        random_jitter_range=1,   # break thundering-herd synchronization
        retry_to_secondary=True  # automatically fail over GETs to RA-GRS secondary
    )
    return BlobServiceClient(
        account_url=account_url,
        credential=credential,
        retry_policy=retry_policy,
        connection_timeout=3,
        read_timeout=10,
    )

def read_manifest_with_fallback(
    client: BlobServiceClient, container: str, blob_name: str
) -> bytes:
    """Read critical operational state with explicit primary -> secondary fallback."""
    blob_client = client.get_blob_client(container=container, blob=blob_name)
    try:
        return blob_client.download_blob(timeout=8).readall()
    except (ServiceResponseError, AzureError) as exc:
        logger.warning("Primary/auto-retry failed (%s); forcing secondary read", exc)
        return blob_client.download_blob(
            location_mode=LocationMode.SECONDARY, timeout=8
        ).readall()
```

### 5.2 Diagnostics: Separating DNS Resolution Faults from Edge/Storage Failures

During an incident like `MO1591835`, operators often mistake DNS resolver failures for TLS or application outages. Use these commands to isolate the failing layer in under 60 seconds:

```bash
# 1. Measure raw DNS resolution latency & SERVFAIL/NXDOMAIN against regional vs public resolvers
dig +time=2 +tries=1 teams.microsoft.com @168.63.129.16
dig +time=2 +tries=1 teams.microsoft.com @1.1.1.1

# 2. Trace full authoritative delegation path to spot unhealthy regional NS/DNS nodes
dig +trace +nodnssec sharepoint.com

# 3. Bypass DNS entirely to test whether Azure Front Door / origin TLS is healthy
curl -svo /dev/null --connect-timeout 3 \
  --resolve teams.microsoft.com:443:52.113.194.132 \
  https://teams.microsoft.com/

# 4. Check Azure Storage account secondary read endpoint status (for RA-GRS / GZRS accounts)
az storage account show \
  --name <storage-account> \
  --resource-group <rg> \
  --query "{primary:statusOfPrimary, secondary:statusOfSecondary, geoReplication:geoReplicationStats.status}"
```

---

## 6. Common Claims vs. Technical Realities & Edge Cases

| Common Claim | Technical Reality |
|---|---|
| *"The Dec 13 Storage outage and Dec 14 M365 outage were the same cascading failure."* | **False.** Microsoft tracked them as distinct events with separate root causes: `YG6T-SK8` was `RDAgent` memory corruption on physical storage hosts; `MO1591835` was unhealthy West Europe Azure DNS resolver nodes. |
| *"A cyberattack or ransomware caused the multi-region storage failure."* | **Unsupported.** Microsoft explicitly stated initial investigations found no evidence of a cybersecurity event; pausing internal software/configuration rollouts stabilized new host failures. |
| *"Multi-AZ deployment guarantees zero downtime during storage outages."* | **Incomplete.** Availability Zones isolate power, cooling, and network racks, but a shared control-plane or host-agent software rollout (`RDAgent`) that crosses AZ boundaries simultaneously defeats intra-region AZ isolation. |
| *"RA-GRS storage solves write-heavy reservation system outages."* | **Nuanced.** Read-Access Geo-Redundant Storage (`RA-GRS`) only provides asynchronous **read** fallback to the paired region. Write-heavy transactional systems (like live seat inventory or check-in) still fail unless engineered for active-active multi-region writes or local degraded-mode caching. |
| *"Admins can always check the M365 Admin Center during an outage."* | **False.** In `MO1591835`, the Microsoft 365 Admin Center itself depended on the affected West Europe DNS/AFD path, locking out administrators from viewing live health advisories. |

---

## 7. Practical Adoption Blueprint & Verification Checklist

1. **Control-Plane & Agent Blast-Radius Audit:**
   - [ ] Verify whether your workloads depend on single-region Azure Storage endpoints without secondary read fallbacks (`RA-GRS` / `RA-GZRS`).
   - [ ] Ensure critical operational data (passenger manifests, auth caches, feature flags) can operate in a **degraded local read-only mode** when primary cloud storage stalls.
2. **DNS & Edge Decoupling:**
   - [ ] Avoid hardcoding single-region DNS dependencies; test client behavior against `SERVFAIL` and `NXDOMAIN` responses with short, bounded timeouts (`<= 3s`).
   - [ ] Maintain out-of-band status monitoring (external synthetic probes from multiple regions) so operations teams are not blind when `admin.microsoft.com` is unreachable.
3. **Deployment Ring Discipline (For Platform Teams):**
   - [ ] Never roll out host-agent (`RDAgent`-class) or DNS-resolver updates globally without canary rings, automated memory-corruption/crash-loop gates, and automatic rollback triggers.
4. **Chaos & Failover Drills:**
   - [ ] Test **full primary-region storage blackholing** and **DNS resolution failure injection** quarterly; verify that client thread pools fail fast rather than hanging on infinite retries.

---

## 8. Timelines & Broader Context

### Incident 1: Azure Storage Multi-Region (`YG6T-SK8`)
- **Dec 13, ~17:20–17:30 UTC:** Multi-region Azure Storage degradation begins; dependent services (VMs, SQL, Cosmos DB, Key Vault) report timeouts.
- **Dec 13, Evening UTC (Early Dec 14 IST):** IndiGo reservation and check-in systems degrade; manual backup check-in activated (~00:30 IST / ~19:00 UTC).
- **Dec 13, Late UTC:** Microsoft pauses global deployment/configuration activities, stabilizing new host failures, and identifies `RDAgent` memory corruption.
- **Dec 14, ~01:00–04:30 UTC:** Microsoft deploys state-clearing + agent-restart remediation without full host reboots; widespread storage recovery achieved by ~04:30 UTC (~11 hours total). IndiGo primary systems stabilize around ~06:30 IST (~01:00 UTC) after 287 flight cancellations.

### Incident 2: Microsoft 365 & Azure DNS West Europe (`MO1591835`)
- **Dec 14, ~11:05 UTC:** European users report failures accessing Teams, SharePoint Online, OneDrive, Office for the Web, and M365 Admin Center.
- **Dec 14, Afternoon UTC:** Microsoft initially tracks Azure Front Door routing anomalies, then isolates unhealthy West Europe Azure DNS resolver nodes and reroutes regional traffic.
- **Dec 14, ~16:00 UTC:** Service restored and confirmed stable after monitoring (~5 hours total).

### 32-Day Reliability Context
These two incidents followed the **November 12–13, 2026** Microsoft 365 / Exchange Online cascading outage (`EX1550543` / `MO1550821`), marking three major Microsoft cloud reliability events within roughly one month.

---

## Primary Sources & References

1. [Microsoft Azure: Azure Status History](https://azure.status.microsoft/en-us/status/history/) — Official post-incident tracking records for Azure Storage multi-region disruption (`YG6T-SK8`, Dec 13–14, 2026).
2. [Microsoft Learn: Azure Windows VM Agent (`RdAgent`) Overview](https://learn.microsoft.com/en-us/azure/virtual-machines/extensions/agent-windows) — Technical documentation on `RdAgent` lifecycle management, heartbeat mechanisms, and host-fabric communication.
3. [Microsoft Learn: What is IP address `168.63.129.16` (Wireserver)?](https://learn.microsoft.com/en-us/azure/virtual-network/what-is-ip-address-168-63-129-16) — Official specification of Azure's virtual host-fabric communication channel used by platform agents and DNS.
4. [Microsoft Learn: Azure Storage Redundancy (`RA-GRS` / `GZRS`)](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy) — Official documentation on geo-redundant storage replication and secondary-region read access patterns.
5. [Microsoft 365 Admin Center: Service Health Advisories (`MO1591835`)](https://admin.microsoft.com/) — Tenant-authenticated service health disclosure detailing the Dec 14, 2026 West Europe Azure DNS / Azure Front Door disruption.
6. [Press Information Bureau (PIB), Government of India: IndiGo Operations & Azure Outage Statement](https://pib.gov.in/) — Official Indian civil aviation summary reporting 287 cancelled flights out of 2,253 scheduled, 51,000+ affected passengers, and DGCA continuity directives.

### Source Context & Evidence Scope

| Citation / Identifier | Issuing Organization | Scope & Focus Area | Provenance & Evidence Scope |
|---|---|---|---|
| **YG6T-SK8** | Microsoft Azure | Dec 13–14 Azure Storage outage, `RDAgent` memory corruption, deployment pause, and in-place restart | Official Cloud Status Disclosure (Internal Telemetry Not Publicly Auditable) |
| **MO1591835** | Microsoft 365 | Dec 14 West Europe Azure DNS resolver node failure and AFD traffic rerouting | Official Tenant Service Advisory |
| **RdAgent / Wireserver Docs** | Microsoft Learn | Agent architecture, `168.63.129.16` channel, and `RA-GRS` redundancy semantics | Primary Technical Documentation |
| **PIB / DGCA Reporting** | Government of India / News | IndiGo flight cancellations (287/2,253), passenger count (51,000+), and manual check-in fallback | Official Government & News Reporting |

---

**Related:**
- [Microsoft-365-Outlook-Cascading-Outage-Nov-2026.md](Microsoft-365-Outlook-Cascading-Outage-Nov-2026.md) — November 2026 M365 gateway collapse (`EX1550543`) caused by high-core lock contention, occurring one month prior.
- [AWS-US-East-1-Outage-October-2025.md](AWS-US-East-1-Outage-October-2025.md) — Multi-hour cloud control-plane and DNS race-condition outage with wide downstream blast radius.
- [Cloudflare-Global-Outage-ClickHouse-Config-Nov-2025.md](Cloudflare-Global-Outage-ClickHouse-Config-Nov-2025.md) — Fleet-wide crash loop triggered by un-canaried configuration/software propagation.
- [United-Airlines-Dispatch-System-Outage-Nov-2026.md](United-Airlines-Dispatch-System-Outage-Nov-2026.md) — Aviation operational disruption illustrating airline dependency on centralized IT and dispatch platforms.
