# ୨୧ File Path Traversal — Simple Case

[← Back to CyberDiary](../../README.md)

![PortSwigger](https://img.shields.io/badge/PortSwigger-Web%20Security%20Academy-E75480)
![Difficulty](https://img.shields.io/badge/Difficulty-Apprentice-9B79B0)
![Status](https://img.shields.io/badge/Status-Solved-B65B84)

## Lab overview

| Field | Details |
| --- | --- |
| Platform | PortSwigger Web Security Academy |
| Lab | [File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple) |
| Vulnerability | Directory traversal (CWE-22) |
| Scope | Intentionally vulnerable Academy lab instance |
| Objective | Retrieve the lab server's `/etc/passwd` file |
| Result | Solved |

## 1. Understanding the vulnerability

Path traversal occurs when an application uses untrusted input to resolve a filesystem path without properly restricting the resulting location. The sequence `../` refers to the parent directory. If an application accepts it in a file request, the resulting path may escape the directory intended by the developer.

The Academy lab provides a product page whose image-loading functionality accepts a filename parameter. That is the point of interest.

## 2. My methodology

### Observation

I started by examining how the page loaded its images, rather than trying random inputs. I identified the image request as a place where the application needed to retrieve a file.

### Hypothesis

I reasoned that if the filename was passed directly to the filesystem, parent-directory references might allow me to move beyond the images directory and reach a system file.

### Testing

I understood that each `../` moves up one directory level, but I did not know how deeply nested the image directory was. I started with a small number of parent-directory references and gradually increased them.

The official lab's illustrative successful parameter value is:

```text
filename=../../../etc/passwd
```

This is a reference example from the Academy, not a reconstruction of the exact number of repetitions in my original request. My approach was to increase the depth until the lab returned the target file.

### Validation

The modified request did not display the expected product image. A missing image alone is not proof of a vulnerability, so the important step was to inspect the returned data.

During the exercise, I received a Base64-encoded representation of the response content and used my own [Decoder](https://github.com/Scarlletti/Decoder) tool to interpret it. The decoded content contained entries consistent with a Unix account file, including a root account entry.

A typical account record has this structure:

```text
username:password-placeholder:UID:GID:description:home:shell
```

The lab marked the challenge as solved. I did not retain the original request or screenshots in this repository, so I am documenting the reasoning and reported outcome rather than presenting reconstructed evidence as original evidence.

## 3. Impact

In this lab, the vulnerability allowed unintended access to a system file. In a real application, the impact would depend on the files available to the application process and could include the disclosure of configuration files, source code or sensitive information.

Reading `/etc/passwd` alone does not demonstrate password compromise, code execution, or full server compromise.

## 4. Remediation

- Use server-controlled file identifiers rather than accepting arbitrary filesystem paths whenever possible.
- Validate file identifiers against an allowlist.
- Resolve and canonicalize paths, including symbolic links where applicable, and require that the result stays within the intended directory using a path-aware containment check.
- Restrict the application's filesystem permissions to the minimum needed.
- Use regression tests that confirm traversal attempts cannot escape permitted directories.

## 5. What I learned

- A query parameter can define how an application accesses files on the server.
- Parent-directory references have meaning at the filesystem level.
- The correct traversal depth can be tested incrementally in an authorized environment.
- A broken image is an observation, not sufficient evidence by itself.
- Base64 is an encoding, not encryption; it can make binary or textual data easier to transport.
- Understanding and validating an outcome is more valuable than memorizing a payload.

## References

- [PortSwigger — File path traversal, simple case](https://portswigger.net/web-security/file-path-traversal/lab-simple)
- [PortSwigger — Path traversal and prevention](https://portswigger.net/web-security/file-path-traversal)
- [Decoder — my CTF utility](https://github.com/Scarlletti/Decoder)

---

*This write-up documents a deliberately vulnerable learning environment. ♡*
