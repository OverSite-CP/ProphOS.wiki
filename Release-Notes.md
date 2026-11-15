# Release notes

Every release, with its date, what changed and the installer's SHA-256 checksum, is on the
**[Releases](../releases)** page. The whole history is in the
[change log](../blob/main/CHANGELOG.md).

## Latest

**1.0.0**: the first public release, on the Microsoft Store. See the
[release](../releases/tag/v1.0.0) for its date and what it holds.

## Which version do I have?

**Administer › About** shows the version, edition and build date.

## Getting updates

- **Microsoft Store:** the Store updates ProphOS.
- **Signed download:** ProphOS checks for updates at start and every six hours, and installs a new
  version when you quit. **Administer › Updates…** turns this off or checks now.

## Checking a download

```powershell
Get-FileHash .\ProphOS-Setup-<version>.exe -Algorithm SHA256
```

Compare the result with the `.sha256` file attached to the release.
