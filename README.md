# Encrypted Recovery Archive

This public repository stores encrypted recovery archives as GitHub Release assets. The ZIP files use AES-256 encryption. Their decryption key is distributed separately and is not stored in this repository.

The dated release contains the complete baseline archive. The `latest-snapshot` release is updated automatically with newer encrypted source snapshots; when a project build is published, that snapshot also includes the new build assets. Use the baseline archive together with the latest snapshot when restoring.

Use 7-Zip to test or extract an archive; it will prompt for the key. Keep the key separate from the archive.
