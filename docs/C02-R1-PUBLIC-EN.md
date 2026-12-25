# FreeMiNT Curl Native - C02-R1

Validation completed: December 25, 2026
Status: VERIFIED / REFERENCE

## 1. Build information

- curl 8.24.0
- OpenSSL 3.5.10
- GCC 15.2.0 with our ABI fixes
- Native compilation on real Atari Falcon 060 hardware
- Target platform: m68k-atari-mint

Binary: CURL.PRG
Size: 6297811 bytes

SHA256:
25e4abf0f13c179f1f796988f64ca0aa8ea3a5c597478b7cf2b2a2c164230b50

## 2. Falcon 030 validation

Hardware:
- MC68030 at 15.6 MHz
- MC68882 FPU
- 14 MB ST-RAM
- No FastRAM

Results:
- Local TLS 1.2: 48.730 seconds, PASS
- Local TLS 1.2 repeat: 48.900 seconds, PASS
- Local TLS 1.3: 54.665 seconds, PASS

The difference between the two TLS 1.2
measurements was only 0.170 seconds (0.35%).

## 3. Falcon 060 validation

Hardware:
- MC68060 at 88.8 MHz
- CT63e accelerator

Results:
- Local TLS 1.2: 1.970 seconds, PASS
- Local TLS 1.3: 2.100 seconds, PASS
- Public HTTPS: PASS

## 4. Performance comparison

| Protocol | Falcon 030 | Falcon 060 | Speedup |
|----------|------------|------------|---------|
| TLS 1.2 | 48.730 s | 1.970 s | 24.74x |
| TLS 1.3 | 54.665 s | 2.100 s | 26.03x |

The same executable was used on both machines.
Its SHA256 checksum was verified on both systems.

The performance difference reflects the complete
hardware configurations, not only CPU frequency.

## 5. TLS and network validation

All local HTTPS tests completed successfully:

- Return code: 0
- Full TLS handshake
- RSA 2048-bit certificate verification
- IP address validation
- X25519 key exchange
- RSASSA-PSS signature
- AES-256-GCM encryption
- HTTP 200 response
- TLS close notify
- Orderly TCP termination from both endpoints
- No TCP resets in the verified packet captures
- No system freezes

No insecure certificate verification options
were used.

Packet captures for both TLS versions on both
Falcon machines were preserved and verified.

## 6. Open issues and limitations

Public HTTPS connections on the Falcon 030
remain problematic.

Slow cryptographic processing and remote server
timeouts are possible explanations, but the
actual cause has not yet been established.

Successful local HTTPS tests demonstrate that
both TLS versions work under the tested conditions.

The exact GCC and ABI patch revision used for
this build should be confirmed from the original
compilation logs.

A separate server log for the Falcon 060 TLS 1.2
test is unavailable. The successful client output
and verified packet capture document this test.

## 7. Preserved evidence

Four packet captures covering our local TLS 1.2
and TLS 1.3 tests on both Falcon machines were
preserved and verified.

Build logs, checksums and test evidence are
retained in our internal project archive.

## 8. Release decision

C02-R1 is retained as a verified reference build
for the tested hardware and functionality.

Further changes must use a separate revision.
The original binary and validation evidence
must remain unchanged.

This milestone demonstrates the practical
feasibility of running modern curl and OpenSSL
on real MC68030 and MC68060 Atari hardware.

It also provides an important validation point
for our ongoing GCC 15.2.0 ABI and native
FreeMiNT toolchain development.

Petr / Bigless060
December 25, 2026
