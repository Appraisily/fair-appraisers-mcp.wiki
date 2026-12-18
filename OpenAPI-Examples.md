# OpenAPI 3.1 REST Examples (Zero Key)

Base specification: [https://fairappraisers.org/openapi.json](https://fairappraisers.org/openapi.json)

```bash
# Search NY personal-property appraisers
curl -s "https://fairappraisers.org/api/fair/directory/search?state=NY&limit=5"

# Search published non-contingent fee-term profiles
curl -s "https://fairappraisers.org/api/fair/directory/search?feeTerms=published&limit=10"

# Fetch canonical 2026 Fee Benchmark JSON (CC BY 4.0)
curl -s "https://fairappraisers.org/fee-transparency-index/fee-report-2026.json"
```
