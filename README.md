# HMS Medico Bug Bounty Finding

This repository contains a reproduced report about the public HMS Medico deployment. It does not contain or modify the HMS application source code.

## Verified issue

The Patients list labels its first page **Page 0**. After selecting **Next**, it labels the following page **Page 1**. The expected user-facing numbering starts at **Page 1**.

## Reproduce

1. Open [HMS Medico](https://hms-medico-77w5.vercel.app/) in an InPrivate browser window.
2. Select **Patients**.
3. Observe **676 records · Page 0** with Previous disabled.
4. Select **Next** and observe the label change to **Page 1**.

The full 223-word report, including expected and actual behavior, is in [report.md](report.md).

## Screenshot

Add the screenshot of the Codex reproduction here. Suggested filename: `hms-medico-pagination.png`. After adding it, embed it below:

```markdown
![Codex output showing the reproduced pagination issue](hms-medico-pagination.png)
```

No patient names or contact details are included in the report.
