# Verify this record

The initial import is commit `926bfc564e7210c23280de482163500ca209de9f`. Later commits add editorial events and timestamp evidence. An event records when the work happened. The Git commit date records when the event entered this archive.

The Uncanny News signing key has ED25519 fingerprint `SHA256:oBfJJIS+m/mZbjkipVGsmlFP5IsX77y/BY3CEWkigds`. Compare it with a copy obtained independently from the publisher. From the repository root, verify a commit and the checked-out files with these commands.

```sh
git -c gpg.format=ssh -c gpg.ssh.allowedSignersFile=verification/signers verify-commit HEAD
sha256sum --quiet -c manifest.sha256
```

Each release JSON in `releases/` has a detached proof in `timestamps/`. The timestamp index gives the target file, its SHA-256 and the latest verification result. A pending receipt means a calendar accepted a commitment. An anchored entry identifies the Bitcoin block whose Merkle root matches the proof. Its block time establishes that the file existed by then. Release manifests separately record publication verification times.

For example, with the OpenTimestamps client and a synchronized Bitcoin node, run the following command for edition main-46.

```sh
ots verify -f releases/main-46.json timestamps/main-46.json.ots
```

A pending receipt may need time before independent verification succeeds. The publisher periodically upgrades and verifies these proofs.

From edition main-125 on, page and site manifest digests are keyed: `html_hmac`, `manifest_hmac`, `siteManifestHMAC` and `verifiedStoryHTML[].hmac` are HMAC-SHA256 values under the publisher's private key, named by `digestKeyId`. They cannot be recomputed from public files. Earlier editions keep their plain SHA-256 values. The record's own files, their lists and the timestamp proofs use plain SHA-256 and verify as above.
