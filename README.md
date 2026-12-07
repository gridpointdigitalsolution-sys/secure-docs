# secure-docs

Static host for passphrase-protected documents.

Every file here is encrypted client-side with AES-256-GCM, using a key derived by
PBKDF2-SHA256 (310,000 iterations). No plaintext and no passphrase is stored in this
repository. Decryption happens entirely in the reader's browser; nothing is
transmitted anywhere.

Indexing is disabled via `robots.txt` and per-page `noindex` directives.
