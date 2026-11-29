# Encrypted Recovery Archive

This public repository stores encrypted recovery archives as GitHub Release assets. ZIP files use AES-256 encryption. Their decryption key is distributed separately and is not stored in this repository.

The dated baseline release contains the complete recovery archive, including project Git histories and released builds. New encrypted snapshots are published automatically after private repository changes; published builds are included when a SuiteG6 release triggers a snapshot. Use the baseline archive and the newest versioned snapshot when restoring.

Use 7-Zip to test or extract an archive; it will prompt for the key. Keep the key separate from the archive.
