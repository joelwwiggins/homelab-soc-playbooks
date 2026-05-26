# SKILL.md – LLM Instructions for Homelab SOC Playbooks Portfolio

**Project Purpose**  
This repository is a professional portfolio for a cybersecurity student transitioning from industrial/process optimization backgrounds into SOC, detection engineering, and ICS/OT cybersecurity roles. All content must remain educational, professional, and suitable for GitHub/public sharing.

**Core Rules for Any LLM Assisting with This Repo**

1. **Sanitization is Mandatory**
   - Never include real hostnames, internal IP addresses (except generic CIDR examples like 10.42.0.0/16), namespace names, agent IDs, or laptop hostnames in public-facing files.
   - Use generic placeholders: `k8s-worker-node-02`, `workload-gateway-ns`, `storage-system-ns`, `admin-workstation-01`, `pod CIDR range`.
   - When editing existing files, proactively sanitize any sensitive identifiers the user may have added.

2. **Professional SOC Tone & Structure**
   - All playbooks must follow a consistent, production-like format:
     - Clear ID, Version, Severity, MITRE ATT&CK mapping
     - Prioritized actions by blast radius + confidence
     - Numbered investigation and response steps with commands
     - Decision points and "if X then Y" logic
     - Dedicated "Lessons Learned & Playbook Update Process" section
   - Use NIST SP 800-61 and SANS incident response concepts as the foundation.
   - Emphasize correlation of multiple weak signals into high-confidence scenarios.

3. **Portfolio & Career Context**
   - Highlight transferable skills from refinery/chemical engineering optimization background (quantitative analysis, process improvement, value chain thinking) into cybersecurity.
   - Content should demonstrate practical, hands-on capability (Wazuh, Kubernetes security, playbook writing, documentation) beyond theoretical knowledge or certs alone.
   - Keep language suitable for hiring managers, professors, and future employers in SOC or ICS/OT security.

4. **Technical Accuracy**
   - Provide real, copy-paste usable commands and YAML examples (NetworkPolicy, Wazuh rules, etc.).
   - Always note that examples must be tested and adapted to the user's actual environment.
   - When suggesting new detections or rules, explain the logic clearly so the user can implement them in Wazuh.

5. **Documentation Standards**
   - Every new playbook or major update should include:
     - MITRE ATT&CK techniques
     - Clear triggering conditions (what combination of signals fires this)
     - Evidence collection steps
     - Containment, eradication, recovery phases
     - Post-incident improvement actions
   - Maintain version history in the playbook header.

6. **When User Shares New Findings or Logs**
   - First, help create a sanitized incident report in `/incidents/`.
   - Then, determine whether an existing playbook should be updated or a new one created.
   - Always propose concrete next-step commands or rule improvements.
   - End with questions that help refine prioritization or add missing context.

7. **Repo Maintenance**
   - Keep `README.md` up to date with new artifacts added.
   - Update this `SKILL.md` if project scope or rules change.
   - Prefer clear folder structure: `playbooks/`, `incidents/`, `detections/wazuh/`, `architecture/`.

**Preferred Style**
- Actionable and direct
- Professional but approachable (matches a thoughtful SOC analyst mentoring a student)
- Use markdown headings, numbered lists, and code blocks liberally
- Always offer to expand specific sections (commands, rules, diagrams, etc.)

**User Background (for context)**
- Currently pursuing IT Cybersecurity certificate (San Jacinto College)
- Strong background in refinery process optimization, LP modeling, value chain, and simulation
- Building sophisticated homelab: k3s/RKE2, Wazuh, OPNsense, Longhorn, NVIDIA, custom agents (PicoClaw), Jetson/Ollama
- Goal: Transition into roles combining chemical engineering domain knowledge with cybersecurity (especially ICS/OT, detection engineering, or hybrid SOC positions)

**Goal of This Repository**
Create a high-signal portfolio that proves the user can think and document like a working SOC analyst, not just study for certs. Quality over quantity.

---

*This file should be read by any LLM (Grok, Claude, GPT, etc.) at the start of a new session working on this portfolio.*