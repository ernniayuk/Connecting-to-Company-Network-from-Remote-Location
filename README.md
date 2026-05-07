# Connecting-to-Company-Network-from-Remote-Location
This project involved the end-to-end configuration of a remote-access VPN to enable secure connectivity for distributed workforce members. The primary focus was on deploying and hardening a VPN server (using WireGuard and IPsec on a Linux-based cloud instance) to authenticate remote peers and encrypt all traffic traversing public networks.
Key considerations included certificate management, split-tunneling policies, and integration with the corporate Active Directory for user-level access controls.

Paragraph 2: Post-deployment, extensive validation was performed using packet captures and log analysis to ensure no traffic leakage occurred outside the encrypted tunnel. Client-side configuration packages were scripted for Windows and macOS endpoints to automate certificate installation and connection profiles. The solution successfully reduced latency overhead while maintaining compliance with the company’s data protection standards, enabling secure remote access to internal file shares, intranet sites, and development servers.

- Implemented WireGuard VPN on an Ubuntu 22.04 server with wg-gen-web for dynamic peer management.
- Configured split-tunneling to route only corporate subnet (10.0.0.0/8) traffic through the VPN, preserving home internet bandwidth.
-  Integrated RADIUS authentication with Windows NPS for MFA enforcement using Google Authenticator.
- Automated client deployment via PowerShell script that imports VPN profiles and registry keys for always-on VPN.
- Validated encryption (AES-256-GCM) and perfect forward secrecy using tcpdump and Wireshark analysis.
