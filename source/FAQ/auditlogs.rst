How can audit logs help with cryptographic discovery and inventory?
*******************************************************************

Audit logs record active cryptographic operations, lifecycle events, and handshake negotiations across your environment in real time. Rather than relying on static scans or assumptions about what a system should use, audit logs reveal what keys, certificates, and protocols are actually running in production.

By mining logs already flowing into your SIEM or centralized log storage, you can extract cryptographic inventory across five main log sources:

1. Cloud Control Plane & KMS Audit Logs
Cloud providers log every cryptographic API call, key creation, and certificate deployment.

	Key Management Service (KMS) Logs: Cloud Audit Logs identify which applications and service accounts call specific customer-managed keys (CMKs). They expose key IDs, key specs (e.g., RSA_2048, ECC_NIST_P256, SYMMETRIC_DEFAULT), and usage frequency—helping separate active keys from orphaned ones.

	Managed Certificate Logs: Control plane logs record issuance, renewal, and attachment events for managed certificates, mapping certificates directly to load balancers, API gateways, and CDNs.

2. Network, Proxy & Load Balancer Logs
Perimeter and internal traffic logs capture protocol negotiations during live connections.

	TLS Handshake & Access Logs: Reverse proxies, load balancers, and Next-Generation Firewalls can log negotiated TLS versions (TLSv1.2, TLSv1.3), cipher suites (ECDHE-RSA-AES128-GCM-SHA256), and client/server certificate metadata (Serial Number, Subject DN, Issuer).

	Network Security Monitoring (NSM) Logs: Sensors parse passive wire traffic and emit structured records containing certificate fingerprints, key lengths, signature algorithms, and SSH host key algorithms (ssh-rsa, ssh-ed25519) without requiring endpoint agents.

3. Operating System & Endpoint Audit Logs
Native OS auditing records local certificate access, SSH authentication, and cryptographic library loading.

	Windows Event Logs:

		CAPI2 Operational Logs (Microsoft-Windows-CAPI2/Operational): Record certificate chain building, validation failures, and private key usage across Windows services and IIS.

		Security & Sysmon Logs: Event ID 4624/4648 (logon protocols/Kerberos encryption types like RC4 vs. AES256) and Sysmon Event ID 7 (Image Loaded) reveal when processes load cryptographic libraries (schannel.dll, bcrypt.dll, ncrypt.dll).

	Linux Auditd & Auth Logs:

		auditd file-watch rules on /etc/ssl, /etc/pki, and /etc/ssh capture which processes read private keys or certificate bundles.

		/var/log/auth.log or /var/log/secure record SSH key exchanges, accepted public key types, and deprecated algorithm warnings.

4. Identity Provider (IdP) & Authentication Logs
Authentication logs expose the cryptography securing federated access and token signing.

	SSO & Federation Logs: Logs record SAML assertion signing algorithms (rsa-sha1 vs. rsa-sha256), OIDC/JWT signing keys (kid headers and algorithms like RS256 or ES256), and certificate rollover events.

	Active Directory & Kerberos Logs: Domain Controller security logs (Event ID 4768, 4769) display Kerberos ticket encryption types (0x17 for weak RC4-HMAC vs. 0x12 for AES256-CTS-HMAC-SHA1-96), pinpointing legacy service accounts still relying on weak symmetric cryptography.

5. PKI & Certificate Authority (CA) Audit Logs
Internal CA logs provide an authoritative ledger of internal trust issuance.

	AD CS & Vault Audit Logs: Active Directory Certificate Services audit events (Event IDs 4886, 4887, 4898) and HashiCorp Vault PKI audit devices log every Certificate Signing Request (CSR) processed—capturing requester identity, requested Subject Alternative Names (SANs), key length, and signature algorithm.