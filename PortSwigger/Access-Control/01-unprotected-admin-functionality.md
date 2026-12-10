# ୨୧ Unprotected Admin Functionality

[← Back to CyberDiary](../../README.md)

## Lab overview

| Field | Details |
| --- | --- |
| Platform | PortSwigger Web Security Academy |
| Learning path | Server-side vulnerabilities · Access control |
| Difficulty | Apprentice |
| Finding | Broken vertical access control · Missing authorization (CWE-862) |
| Objective | Delete the lab account `carlos` |
| Result | Solved |

![Academy lab brief with the objective and Solved status](images/01-lab-brief.png)

## Observations and evidence

I started with a hypothesis about where the admin panel might be. The first address I tried returned `Not Found`. That response only described the address I had tested, so I still had no evidence about whether the actual panel enforced access control.

![Browser response reading Not Found](images/02-not-found.png)

I found a public crawler directive that named an administrative page. The directive gave me evidence that the application advertised an administrative location. The authorization question was whether the server would require administrator privileges to view the panel or use its controls.

![Public crawler directive with the administrative path redacted](images/03-crawler-directive.png)

In this lab, the panel listed `wiener` and `carlos`, and the server accepted the deletion of `carlos` without enforcing administrator privileges. I captured the panel after completing the lab, so the screenshot shows only `wiener`.

![User list after completion, showing only wiener](images/04-panel-after-completion.png)

The Academy displayed the completion banner and marked the lab as **Solved**.

![Web Security Academy banner confirming that the lab was solved](images/05-solved.png)

## Impact

This is a vertical access control failure because deleting user accounts is an administrative operation. The result demonstrates that the flaw allowed a change to account data. In an application with real users, the same failure could remove their access and disrupt service.

## Remediation

- Require an authenticated session with the appropriate administrative permission before rendering the panel or executing an account deletion.
- Enforce authorization on the server for each administrative request and deny access by default.
- Add regression coverage for both the panel and the deletion operation. Verify that signed-out visitors and standard users are denied, that denied requests leave account data intact, and that authorized administrators can perform the intended operation.

## What I learned

I learned to distinguish a clue about where a feature lives from evidence about who can use it. A `Disallow` directive tells compliant crawlers which paths to skip. Authorization is the server's decision about whether the requester may perform the action.

## References

- [MITRE CWE-862 · Missing Authorization](https://cwe.mitre.org/data/definitions/862.html)
- [RFC 9309 · Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309.html)
