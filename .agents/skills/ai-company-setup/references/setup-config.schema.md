# Setup Config Schema

`init-ai-company.sh --config <file.json>`

```json
{
  "workspaceName": "shimizu-nozomu-ai-company",
  "destinationRoot": "/Users/shimizunozomu/ai-company",
  "companySlug": "shimizu-nozomu",
  "businessSlug": "consulting",
  "ownerName": "清水望",
  "ownerEmail": "未設定",
  "migrationMode": "COPY_ONLY",
  "language": "ja",
  "sourcePaths": []
}
```

## Fields

- `workspaceName`: human-readable workspace label
- `destinationRoot`: absolute path for DESTINATION_ROOT (required)
- `companySlug`: folder name under `02-company_knowledge/`
- `businessSlug`: folder name under `01-Business content/`
- `ownerName`, `ownerEmail`: written into `USER.md`
- `migrationMode`: `PLAN_ONLY | COPY_ONLY | APPLY_AFTER_CONFIRMATION`
- `language`: `ja` only for now
- `sourcePaths`: optional list of folders to stage later with `stage-raw-data.sh`
