# Playbook: Wazuh Agent Impersonation & Compromised Workload Indicators (Kubernetes)

**Playbook ID:** PB-WAZUH-001  
**Version:** 1.1 (Sanitized for Portfolio)  
**Last Updated:** 2026-05-26  
**Severity:** Critical  
**Owner:** Homelab SOC Portfolio  
**Related Playbooks:** PB-LAPTOP-HARDENING-001, PB-WAZUH-HA-001 (planned)

## Purpose
Respond to indicators of compromised Wazuh agent credentials being actively replayed from inside a Kubernetes cluster. This includes rogue processes impersonating legitimate agents, "key already in use" events for non-existent or legitimate agent IDs originating from pod CIDRs, and correlated high-risk activity on an admin workstation.

This playbook addresses the highest-blast-radius scenario: **credential theft + active impersonation from within the cluster network**.

## MITRE ATT&CK Mapping
- **T1552.001** — Unsecured Credentials: Credentials In Files (`/var/ossec/etc/client.keys`)
- **T1078** — Valid Accounts (replay of legitimate agent identity)
- **T1613** — Container and Resource Discovery
- **T1021** — Remote Services (abuse of Wazuh remoted/authd protocol)
- **T1543** — Create or Modify System Process (potential persistence mechanisms)

## Triggering Conditions (Detection Logic)
This playbook is triggered when **multiple** of the following signals are observed together:

- Repeated `wazuh-remoted` WARNING (Invalid ID) + `wazuh-authd` ERROR (Invalid password) bursts occurring at regular intervals (e.g., every ~20 minutes)
- `Agent key already in use` events for legitimate or non-existent agent IDs during/near the above bursts
- Source traffic originating from within the pod CIDR on worker nodes
- Use of non-existent agent IDs when only a known small set of legitimate agents exist
- Correlated high interactive privileged activity + authentication anomalies on the admin workstation whose agent identity is being replayed

**Note:** Individual signals may appear as low-to-medium severity. The **combination and context** (especially internal pod CIDR source + key replay) significantly increases confidence and priority.

## Priority Ranking (Blast Radius + Confidence)

1. **Rogue process inside cluster actively impersonating Wazuh agents**  
   (Active malicious indicators — highest priority. Suggests credential theft or compromised workload.)

2. **Admin workstation (high-value target)**  
   Poorly secured admin system whose Wazuh identity is being abused. High vulnerability count + interactive root usage + recent auth anomalies.

3. **Wazuh deployment as single point of failure**  
   Incomplete high-availability setup increases risk of detection blind spots during response.

## Investigation Steps

### Step 1: Confirm Scope & Timeline
- Review SIEM logs for the exact time windows of authentication bursts.
- Correlate with container logs from the Wazuh manager components.
- Identify all workloads running on the affected worker node(s).
- Note any recent pod creation/deletion events around the suspicious activity windows.

### Step 2: Node-Level Forensics (Affected Worker Node)
Run the following (adapt to your container runtime):

```bash
# Search for Wazuh/OSSEC artifacts outside expected locations
sudo find / -name "*wazuh*" -o -name "*ossec*" 2>/dev/null | head -30

# Check running processes and persistence
sudo ps aux | grep -E 'wazuh|ossec' | grep -v grep
sudo crontab -l 2>/dev/null || true

# Network connections on Wazuh ports
sudo ss -tulnpe | grep -E '1514|1515' || netstat -tulnpe | grep -E '1514|1515'

# Container runtime inspection (crictl or docker)
sudo crictl ps 2>/dev/null || sudo docker ps -a 2>/dev/null || true
```

Document all findings with timestamps and context.

### Step 3: Assess Admin Workstation Risk
- Review recent privileged command execution and authentication events.
- Note patch level, CIS benchmark score, and vulnerability exposure.
- Confirm whether its Wazuh agent identity matches the replayed credentials.

## Containment Actions (Execute in Priority Order)

### Immediate Containment – Block Wazuh Protocol Abuse
Create targeted NetworkPolicies to restrict outbound Wazuh agent communication (ports 1514/1515) from suspicious or high-risk namespaces.

Example (adapt namespace and CIDR as needed):

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-wazuh-remoted-authd-egress
  namespace: workload-gateway-ns
spec:
  podSelector: {}
  policyTypes:
  - Egress
  egress:
  - to:
    - ipBlock:
        cidr: 0.0.0.0/0
        except:
        - 10.42.0.0/16
    ports:
    - protocol: TCP
      port: 1514
    - protocol: TCP
      port: 1515
```

Apply similar policies to storage and other critical namespaces as appropriate.

### Key Rotation (After Initial Containment)
1. On the Wazuh manager, review and clean `client.keys` if compromised entries are present.
2. For each legitimate agent:
   - Stop the agent service
   - Remove the existing `client.keys` file
   - Re-enroll the agent (using `agent-auth` or the Wazuh dashboard/API)
3. For containerized agents: Update secrets or PersistentVolumes according to your deployment strategy.
4. Restart agents and verify clean communication with fresh keys.

### Admin Workstation Containment
- Apply critical patches immediately.
- Re-run CIS benchmark and remediate high-impact failures.
- Consider temporary enhanced monitoring or isolation until the cluster-side threat is resolved.
- Move cluster administration tasks to a dedicated, hardened jump host/bastion.

## Eradication & Recovery
- Remove any unauthorized binaries, cron jobs, or debug containers discovered during forensics.
- Verify no other worker nodes exhibit similar Wazuh artifact patterns.
- Confirm all legitimate agents are re-enrolled and reporting cleanly.
- Gradually relax NetworkPolicies once the threat is confirmed eradicated.

## Communication & Escalation
For solo homelab use: Document thoroughly in the associated incident ticket and update this playbook's Lessons Learned section.  
In a team environment: Escalate to Tier 2 / Incident Response team if lateral movement or data access is suspected.

## Post-Incident Hardening & Improvements

### Wazuh Architecture
- Implement high-availability Wazuh manager + indexer (multiple replicas/workers).
- Add external monitoring and alerting for the Wazuh stack itself.
- Clean up or properly document any unused namespaces from previous deployments.

### Detection Improvements
- Develop custom correlation rules for:
  - Frequency-based invalid ID + key-already-in-use patterns
  - Authentication events originating from pod CIDR ranges
  - Use of unexpected/non-existent agent IDs

### Workstation & Access Hardening
- Enforce dedicated jump hosts for cluster administration.
- Automate CIS benchmark compliance.
- Add endpoint detection / enhanced logging on admin systems.

## Lessons Learned & Playbook Update Process
After every use of this playbook:
1. Update the playbook with new TTPs observed or commands that proved effective.
2. Create or refine custom detection rules in Wazuh.
3. Improve NetworkPolicy coverage and Wazuh high-availability posture.
4. Harden or replace high-risk admin workstations.
5. Increment the version number and commit changes with a clear message referencing the incident.

## References
- Wazuh Documentation – Custom Rules, Active Response, Agent Enrollment
- Kubernetes Network Policies
- MITRE ATT&CK techniques mapped above
- Associated incident documentation (see `/incidents/` folder)

---

**Sanitization Note**: All hostnames, specific IP addresses, namespace names, and environment-specific identifiers have been generalized for public portfolio use while preserving the educational and procedural value of the playbook.