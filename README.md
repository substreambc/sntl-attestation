# SNTL verify check

Free endpoint that checks whether an ID exists:

    GET https://pop-os.tail08831d.ts.net/attestation/verify/<id>

Run the 5 pinned checks and compare:

    jq -r '.fixtures[] | .identifier' fixtures/fixtures.json | while read -r id; do
      printf '%s -> ' "${id:0:12}"
      curl -s -w ' [%{http_code}]' "https://pop-os.tail08831d.ts.net/attestation/verify/$id"; echo
    done

Expected answers are in `fixtures/fixtures.json`. Last live run 2026-12-12: all 5 matched.
