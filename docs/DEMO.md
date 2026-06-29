# Demo

```bash
node bin/status-page-doctor.js examples/good.md --profile strict
```

Expected result: grade A.

```bash
node bin/status-page-doctor.js examples/bad.md --format markdown
```

Expected result: findings for vague status, impact scope, missing timestamps, missing next update, and missing mitigation details.
