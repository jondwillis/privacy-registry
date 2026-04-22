# privacy-registry

A community-maintainable registry of companies and their consumer privacy request methods. Used by the [`privacy-rights-plugin`](https://github.com/jondwillis/privacy-rights-plugin) to exercise CCPA/GDPR rights at scale.

## What this is

A structured, machine-readable database answering: **"If I want to delete my data at Company X, who do I contact and how?"**

Each entry describes one company with:
- Privacy contact methods (email, web form, API)
- Laws that apply to them (CCPA, GDPR, LGPD, etc.)
- Domain mappings for email-based discovery
- Verification date (how recently was this confirmed?)

## Layout

```
brokers/     — Data brokers (seeded from PrivacyBot's list)
services/    — Consumer services (Google, Meta, Amazon, etc.)
domains/     — domain → company slug mapping for email discovery
schema.yaml  — Schema definition for entries
```

## Contributing

Each entry is one YAML file. See [`schema.yaml`](schema.yaml) for the required and optional fields. To add a company:

1. Pick a slug (kebab-case, unique across brokers + services)
2. Create `brokers/<slug>.yaml` or `services/<slug>.yaml`
3. Add the company's sender domains to `domains/domain-map.yaml`
4. Submit a PR with evidence (link to their privacy policy, screenshot of the form, etc.)

## Verification freshness

Entries get stale fast — privacy URLs change, companies add/remove contact methods, new laws apply. The `verified_date` field tracks when each entry was last confirmed. The plugin warns when using entries older than 180 days.

## License

Registry data is CC0 (public domain). See [LICENSE](LICENSE).
