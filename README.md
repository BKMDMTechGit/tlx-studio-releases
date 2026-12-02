# TLX Studio releases

Private distribution repository for approved Windows releases. Keep the source code in the private TLX Studio source repository.

Use a GitHub Release for each approved version. Attach the installer, release notes, and signed update manifest. The manifest should identify the exact version and contain the final installer's byte count and SHA-256 checksum. Calculate the checksum after any Windows signing or packaging step has finished.

Limit update service access to this repository using a read-only GitHub App. The service checks device authorization before serving an update, and the installed Studio app checks the manifest signature and the package checksum before installing.
