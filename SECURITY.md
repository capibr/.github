# Security policy

This policy covers every repository and package of the Capibr organization.

## Supported versions

The latest minor of each package's current major gets security fixes. After a new major
comes out, the previous major still gets security fixes for 12 months.

## Reporting a vulnerability

Report privately through GitHub: open the repository's **Security** tab and choose
**Report a vulnerability**. Do not open a public issue.

Please include what is affected (package, language and version), how to reproduce it and
what an attacker could do with it.

## What to expect

- A first answer within **3 days**.
- For a confirmed vulnerability, a fixed release within **7 days**, published with an advisory
  and a CVE when one applies.
- Coordinated disclosure: please keep the details private until the fix is released.

## In scope

- Code execution, injection or path traversal while parsing or reading data.
- Denial of service: input that makes a parser use excessive time or memory, or crash.
- A validator that accepts a document it should reject in a way that matters for security
  (for example, a crafted input that bypasses a check digit).
- Data exposure, including values that a redaction function should have hidden.

## Out of scope

- Wrong results with no security impact: open a normal issue.
- Vulnerabilities only in development dependencies.
