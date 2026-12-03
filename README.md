# TLX Studio releases

This repository hosts approved Windows updates for the TLX Studio updater. Each GitHub Release contains the installer, release notes, and signed update manifest.

The manifest identifies the exact version, byte count, and SHA-256 checksum of the final installer. Calculate these values after packaging and any Windows code signing. TLX Studio verifies the manifest signature and installer checksum before installing.
