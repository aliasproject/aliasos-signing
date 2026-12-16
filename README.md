# aliasos-signing

Signs aliasOS's Secure Boot files: the `linux-aliasos` kernel and the
`systemd-boot-aliasos-signed` boot loader. Nothing else.

The private key never leaves Google Cloud's hardware security module. This
repository holds no secrets: the workflow signs in with a short-lived token
GitHub issues for one approved run from `main`.

## How a file is signed

1. The package build publishes the unsigned file at
   `https://pkgs.aliasos.org/efi-unsigned/<sha256>.efi` and prints its package,
   version and SHA-256. Those files are public software, signed or not.
2. Someone with write access starts the [Sign workflow](.github/workflows/sign.yml)
   with those three values.
3. The `check` job downloads the file and refuses it unless `bin/check-efi`
   recognises it: the right SHA-256, unsigned, and our kernel or boot loader at
   that version.
4. The run waits for approval. Its title and summary show the package, version
   and SHA-256. **Approve only if the SHA-256 matches the one the build
   printed.** A forged file could copy our names; it can't copy the SHA-256.
5. The `sign` job checks the file again, signs it, and checks the signature
   against `certs/root.pem`.
6. The `publish` job adds `<sha256>.sig` to the
   [signatures release](https://github.com/aliasproject/aliasos-signing/releases/tag/signatures).
   The package build attaches it and checks it against its own copy of the root
   certificate before it publishes anything.

## What it needs

- The Google Cloud provider has to accept only the approved job. Any job here
  can ask GitHub for a token, so the provider's condition is what limits
  signing to this one:

  ```
  assertion.repository_id == '1499861843'
  && assertion.environment == 'secure-boot-signing'
  && assertion.ref == 'refs/heads/main'
  && assertion.job_workflow_ref == 'aliasproject/aliasos-signing/.github/workflows/sign.yml@refs/heads/main'
  ```

  `test/check-workflows` checks that only that job asks for a token.
- `certs/root.pem` and `certs/signing.pem`, the public certificates. Until they
  exist, a run stops before it asks for approval.
- Two variables on the `secure-boot-signing` environment:
  - `GOOGLE_PROVIDER`: the workload identity provider's full name
  - `KMS_KEY`: the full name of version 2 of the key (RSA-4096)

  They aren't secrets, but they show in the public run logs.

## Tests

`test/run` makes throwaway keys, stands in for Google's key service, and signs
two stand-in files with the real `bin/sign-efi`. Never commit a key or a test
certificate.

```bash
bin/get-jsign /tmp/jsign.jar
JSIGN=/tmp/jsign.jar test/run   # python3, openssl, java, sbsigntools
test/check-workflows            # python3-yaml
```
