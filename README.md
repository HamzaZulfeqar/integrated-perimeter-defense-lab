# Integrated Perimeter Defense and Host Resiliency Lab

A documentation project for a controlled pfSense and Wazuh security lab, combining perimeter visibility with host monitoring.

## Published status

The original public repository contains a project description, not deployable source, firewall configuration, Wazuh rules or validated test results. This consolidation preserves that description and its complete published commit history. It does not establish that the described infrastructure is currently running.

## Intended lab scope

- pfSense firewall policies and network event visibility
- Wazuh monitoring for Windows and Linux endpoints
- Correlation between network and host observations
- Reproducible setup notes, authorized test cases and evidence

HAProxy traffic management, custom Wazuh decoders, file-integrity monitoring and VirusTotal integration were mentioned in the earlier profile. Their configurations and working evidence have not been published in this repository.

## Materials to recover before claiming a working deployment

- Sanitized topology and setup instructions
- Sanitized pfSense configuration and representative logs
- Wazuh rules/decoders and agent configuration templates
- Authorized test cases, genuine screenshots and reproducible results
- Clear version, dependency and operational limitations

Keep credentials, API keys, live firewall backups, endpoint identifiers, raw sensitive logs and VM disks outside this public repository. Do not install or activate collection merely from this document.

## Provenance

The original four commits are preserved as ancestors of this repository's current branch. The earlier account/repository remains intact:

[Original pfSense/Wazuh project](https://github.com/Hamzisticcs/Hamzisticcs---Integrated-Perimeter-Defense-Host-Resiliency-pfSense-Wazuh-)

Main account: [HamzaZulfeqar](https://github.com/HamzaZulfeqar). No new license grant or production-readiness claim is introduced by this consolidation.
