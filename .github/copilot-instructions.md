# ANLP Student — Copilot Instructions

## Cyber scans: Git and internet exposure

As part of every cyber/vulnerability scan, do not stop at network checks: begin with a read-only secret-exposure review of every Git repository under
`C:\Users\jcsch\Documents\Python`, including current files, accessible public/private remotes, available branches/tags/commit history, archived
repositories, and archived data. Check public exposure using authorized GitHub/public web sources, but never submit candidate secrets or repository
contents to search engines, third-party scanners, or LLMs. Report only repository/path/ref and fully masked evidence; distinguish verified secrets
from examples/placeholders and false positives. Do not try discovered credentials, modify repositories/devices, or revoke/rotate anything
automatically. Never access, copy, or report UM student submissions, names, emails, or grades.
