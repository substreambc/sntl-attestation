# SNTL rail — verifiable reference pack

Rail v6 (`sntl-attestation`, behind `https://pop-os.tail08831d.ts.net`) signs
nothing; it is a lookup service. Its cryptographic anchor is the on-chain
Solana settlement memo (`SNTL-ID:<64-hex>`), not this endpoint.

## Free verify surface (exercise it yourself)

    GET https://pop-os.tail08831d.ts.net/attestation/verify/:identifier

`identifier` = 64-hex fingerprint or Base58 wallet. Discovery:
`GET /.well-known/agent-card.json`, `GET /api/v2/witness`.

## Fixture pack (pinned reference + expectations, written before execution)

`fixtures/fixtures.json` — 5 cases. Re-run against the live endpoint:

    jq -r '.fixtures[] | .identifier' fixtures/fixtures.json | while read -r id; do
      printf '%s -> ' "${id:0:12}"
      curl -s -w ' [%{http_code}]' "https://pop-os.tail08831d.ts.net/attestation/verify/$id"; echo
    done

Verified 2026-12-12: gifted_known 200 exists:true (tier gifted), unknown_hex
200 exists:false, malformed 400 INVALID_FORMAT, wallet_lookup 200 exists:false,
empty_identifier 404 NOT_FOUND. Results posted dated.

## Caveat

Gifted records are RAM-mortal: after a rail reboot they read exists:false
until re-minted (re-mint via `GET /attestation`, memo `SNTL-ID:<fp>`).
Immortal records (chain-hydrated) survive reboots. This is the system working
as specified.
