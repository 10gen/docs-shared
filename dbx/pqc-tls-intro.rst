Post-Quantum Cryptography and TLS
---------------------------------

Post-quantum cryptography (PQC) can help protect your data from
harvest-now-decrypt-later (HNDL) attacks, which collect data that might
be decrypted later by quantum computers. PQC uses cryptographic
algorithms designed to resist attacks from quantum computers.

TLS 1.3 supports the hybrid
`X25519MLKEM768 <https://www.rfc-editor.org/info/rfc10024/>`__ group,
which combines the classical :wikipedia:`X25519 <Curve25519>` exchange
with the post-quantum :wikipedia:`ML-KEM-768 <ML-KEM>`
(Module-Lattice-Based Key-Encapsulation Mechanism). Using this hybrid group makes it less
likely that a quantum computer can break the connection's encryption and access your data.

We recommend enabling the X25519MLKEM768 group as soon as your environment supports it.
Support for this group varies by MongoDB Server version,
deployment platform, driver version, runtime, cryptographic library,
and operating system. For supported versions and configuration, see
the following section.

If you enable TLS 1.3 but your MongoDB Server deployment or driver environment
doesn't support X25519MLKEM768, the connection uses a traditional
key-exchange group instead.

.. important::

    The X25519MLKEM768 group changes only how the connection's encryption keys are
    established. It doesn't replace certificates, provide post-quantum
    authentication, encrypt data at rest, or protect traffic that was
    recorded before it was enabled.