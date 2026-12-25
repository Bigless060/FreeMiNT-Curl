# FreeMiNT Curl

Native builds of modern curl and OpenSSL for Atari FreeMiNT.

## Release candidate 1

- curl 8.24.0
- OpenSSL 3.5.10
- GCC 15.2.0
- Target CPU: Motorola 68020-68060
- Native compilation on real Atari Falcon 060
- Static linking
- RPM packages for FreeMiNT

## Hardware testing

| Test | Falcon 030 | Falcon 060 |
|---|---|---|
| HTTP | PASS | PASS |
| Local HTTPS TLS 1.3 | PASS | Not tested |
| Public HTTPS TLS 1.2 | Connection reset | PASS |
| Public HTTPS TLS 1.3 | Connection reset | PASS |

Both machines tested the same native executable.

## Known limitations

- Public HTTPS requires further investigation on the 68030.
- This is an experimental release candidate.
- Not intended for Motorola 68000 systems.

## Distribution status

Binary packages have been prepared and verified.
Source and licensing materials are being prepared
before binary publication.

## Project goals

Modern networking tools for real Atari hardware
and the modernization of EasyMiNT.

## Contributors

Petr Chromec, with development and diagnostic
assistance from ChatGPT and Codex.

Community testing and feedback are welcome.
