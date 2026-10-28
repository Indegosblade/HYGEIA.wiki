# Rule profiles and compliance reporting

`--compliance hipaa`, `gdpr`, `ccpa`, and `all` select additional rules and report
coverage evidence. The option names do not certify legal compliance or establish
that a dataset is anonymous.

Inspect `identifiers_covered`, `gaps`, and `limitations` from
`generate_compliance_report()`. The CLI prints covered identifiers and gaps.
Positive action evidence supports a covered category; lack of evidence remains a gap.

Current boundaries include column-name-based special-category processing, no general
free-text date/ZIP transformation, no blanket deletion of arbitrary user content,
and no removal of faces or other identifying image pixels by metadata stripping.

[Implementation limits](https://github.com/Indegosblade/HYGEIA/blob/main/docs/VERIFICATION.md#rule-profile-reports)
· [Profile API](https://github.com/Indegosblade/HYGEIA/blob/main/docs/API.md#rule-profiles)
