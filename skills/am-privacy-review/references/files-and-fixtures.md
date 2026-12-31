# Exports, files and committed data

## Exports, temp files, buckets

- **Leaks:** exports with more columns than the requester needs, or rows outside their scope; files left in a shared temp dir; exports in a public-read bucket or behind a long-lived public link; uploads on a public path; crash dumps and core files.
- **Control:** a column list per export; a scope filter on the query; private buckets with short-lived signed URLs; `tempfile` with automatic removal; cleanup in `finally`.
- **Grep:** `to_csv\|csv\.writer\|DictWriter\|export\|NamedTemporaryFile\|mkstemp\|os\.CreateTemp\|/tmp/\|public-read\|ACL\|signed_url\|presign\|expires`

## Committed data

- **Where:** fixtures, seeds, snapshots, HTTP cassettes (VCR, Polly, nock; often real customer records), notebooks with outputs, SQL dumps, example configs.
- **Fake:** reserved example domains and test TLDs (RFC 2606), reserved fictional phone ranges, placeholder names, Faker or factory output, sequential values.
- **Real:** real email providers and company domains, varied realistic names, ids or card numbers passing a checksum, many rows with production-like spread, names like `prod_dump` or `export_2024`.
- **Control:** generated fake data; cassette filters (`filter_headers`, `before_record_response`); `.gitignore` for dumps.
- **Grep** the changed files: `fixtures\|seeds\|cassettes\|\.yaml\|\.json\|\.sql\|\.csv\|\.ipynb\|before_record\|filter_headers`, then read them.
