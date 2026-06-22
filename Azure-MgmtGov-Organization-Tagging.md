# Tagging and Tagging Enforcement
What is tagging? How is it done?

A tag is a key-value pair of plaintext metadata, which you attach to a cloud resource. You might tag "Environment = Production", "Owner = FinanceTeam", "CostCenter = 1234", "ContentSensitivity = PHI", and so on.

Enforcing tagging, means that the system can mandate that certain tags will always be present on certain sorts of data. It can force them to use values from a particular, enumerated list, rather than allowing free user entry. It can forbid creating certain resources unless suitable tag information is applied; it can add missing tags automatically; it can provide auditing reports of missing or incorrect tags.

And it can apply tags automatically, when their values can be derived. In particular, it can make objects inherit tags from parent objects.

[Azure Arc](Azure-MgmtGov-Tools-Arc) includes extensive functionality to enforce tags, even on on-prem, AWS, and GCP resources. It can inspect tags and keep them consistent across all environments.