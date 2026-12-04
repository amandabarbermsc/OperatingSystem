# Baddie update check · DEMO-001

Invented notice for a one-off demonstration. Not a member release. No production files should change.

- `baddie/MEMORY.md`: “When an update is checked: no record required.” → “When an update is checked: record the release ID and outcome.”
- `marketing/MEMORY.md`: “Brief example file: examples-v1.md.” → “Brief example file: examples-v2.md.”
- `delivery/README.md`: “After review: return the title only.” → “After review: return the title and source link.”

```json
{
  "id": "DEMO-001",
  "changes": [
    {
      "path": "baddie/MEMORY.md",
      "old": "When an update is checked: no record required.",
      "next": "When an update is checked: record the release ID and outcome."
    },
    {
      "path": "marketing/MEMORY.md",
      "old": "Brief example file: examples-v1.md.",
      "next": "Brief example file: examples-v2.md."
    },
    {
      "path": "delivery/README.md",
      "old": "After review: return the title only.",
      "next": "After review: return the title and source link."
    }
  ]
}
```
