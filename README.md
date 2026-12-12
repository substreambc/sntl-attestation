
# SNTL verify check

The rail answers one free question: does this ID exist?
(`GET /attestation/verify/<id>` on the rail host.)

Five pinned cases, answers recorded live on 2026-12-12, 5/5 matched:

| case | input | recorded answer |
| --- | --- | --- |
| known ID (freshly minted) | 3509ad8b1f0c491d1c19c1db279de54e60b1da6d969886509a59a1eb0a630c61 | 200, exists:true, tier gifted |
| unknown ID | 09dc71c12d06442d020ad96760ef9dba8aa380171ac76ebd441e5be51a3df4bc | 200, exists:false |
| malformed input | not-a-fingerprint!! | 400, INVALID_FORMAT |
| wallet address, no record | 5eykt4UsFv8P8NJdTREpY1vzqKqZKvdp | 200, exists:false |
| empty path | (none) | 404, NOT_FOUND |
