Post-Quantum Cryptography and TLS
---------------------------------

In a harvest-now-decrypt-later (HNDL) attack, an attacker records
encrypted traffic with the intention of using a quantum computer to
decrypt it. In-transit data protected with only traditional
cryptography is vulnerable to this attack.

Defending against HNDL attacks requires post-quantum cryptography
(PQC), cryptographic algorithms designed to resist attacks from
quantum computers. TLS 1.3 supports the hybrid
`X25519MLKEM768 <https://www.rfc-editor.org/info/rfc10024/>`__ group,
which combines the classical :wikipedia:`X25519 <Curve25519>` exchange
with the post-quantum :wikipedia:`ML-KEM-768 <ML-KEM>`
(Module-Lattice-Based Key-Encapsulation Mechanism).

Support for ``X25519MLKEM768`` varies by MongoDB Server version,
deployment platform, driver version, runtime, cryptographic library,
and operating system. For supported versions and configuration, see
your driver's documentation. We recommend enabling TLS 1.3 with this
group when your environment supports it.
