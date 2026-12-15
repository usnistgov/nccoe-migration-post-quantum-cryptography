What is an approach for inventorying where cryptography is currently used?**************************************************************************

Prioritize completing the identification of where algorithms are used that need to be replaced or hardened. This inventory gives every subsequent action a target list and helps prioritize the broadest-reach systems first.

	• Enumerate internet-facing and internal systems that use cryptography, including TLS, IPsec, SSH, PKI/certificates, code signing, Wi-Fi, and identity credentials.
	• Record which algorithms each system uses for key establishment, signatures, and certificates, particularly checking for algorithms not approved in CNSA 2.0 or CNSA 1.0 (e.g., DSA, elliptic curves other than P-384 or P-521 for ECDH or ECDSA, EdDSA, deprecated Diffie-Hellman groups, pairing-based cryptography).
	• Flag systems with data needing long term protection that are mission critical, internet-facing, or widely depended on by others.
	• Produce a simple list of products (make/model/patch level), owners, and where the algorithms are operationally used. 
	• Use this inventory to prioritize remediation of the flagged systems first.

Source: `Immediate Actions to Push Toward Post-Quantum <https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF>`_