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
(Module-Lattice-Based Key-Encapsulation Mechanism). Using this hybrid group makes it less
likely that a quantum computer can break the connection's encryption and access your data.

We recommend enabling the X25519MLKEM768 group as soon as your environment supports it.
Support for this group varies by MongoDB Server version,
deployment platform, driver version, runtime, cryptographic library,
and operating system. For supported versions and configuration, see
your driver's documentation.

If you enable TLS 1.3 but your MongoDB Server deployment or driver environment
doesn't support X25519MLKEM768, the connection uses a traditional
key-exchange group instead.

.. important::

    The X25519MLKEM768 group changes only how the connection's encryption keys are
    established. It doesn't replace certificates, provide post-quantum
    authentication, encrypt data at rest, or protect traffic that was
    recorded before it was enabled.