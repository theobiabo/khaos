# khaos

Physical observations become additional cryptographic entropy through a small Rust core and a TypeScript-first API.

## Generate from changing signals

khaos explores the same idea behind Cloudflare’s Wall of Entropy at an accessible scale. Your application records a changing physical process, passes the bytes to khaos, and receives random output mixed with operating-system randomness.

## One pipeline, visible boundaries

raw bytes → unbias → BLAKE3 → keyed pool → ChaCha20 → rekey

- **Observe**. Capture bytes from a camera, microphone, sensor, recording, or another changing source.
- **Unbias**. Discard matching bit pairs with the Von Neumann method.
- **Extract**. Compress the surviving bits into a 32-byte BLAKE3 digest.
- **Mix**. Combine the digest with a private pool initialized from operating-system randomness.
- **Generate**. Expand the pool state with ChaCha20, return the requested bytes, and rekey.

## Current surface

| Capability                    | Status    | Entry point           |
| ----------------------------- | --------- | --------------------- |
| Entropy sample analysis       | Available | `inspectEntropy`      |
| Random byte generation        | Available | `generateBytes`       |
| Deterministic replay          | Available | `replayBytes`         |
| TypeScript wrapper            | Available | `packages/typescript` |
| Rust core                     | Available | `crates/khaos_core`   |
| Rust terminal interface       | Available | `crates/khaos_cli`    |
| Webcam and microphone drivers | Planned   | Pending               |
| Local daemon and REST API     | Planned   | Pending               |
| Dieharder and NIST suites     | Planned   | Pending               |

## Start with TypeScript

```typescript
import { generateBytes, inspectEntropy } from "@khaos/typescript";

const sample = new Uint8Array([0b01100110, 0b10011001]);
const report = inspectEntropy(sample);
const bytes = generateBytes(sample, 32);

console.log(report);
console.log(Buffer.from(bytes).toString("hex"));
```

The TypeScript package calls the NAPI-rs binding, which delegates all entropy processing to the Rust core. The binding does not maintain a second cryptographic implementation.

- [Set up the workspace](getting_started.md)
- [Use the TypeScript API](node_bindings.md)
- [Integrate khaos into an application](production_usage.md)
- [Follow the entropy pipeline](architecture.md)
- [Use the Rust TUI](cli.md)
- [Add another language binding](binding_guide.md)
- [Read the API reference](api_reference.md)
- [Understand the security boundary](security.md)

> **Experimental cryptography**
>
> khaos has not received a security audit. Do not use it as the only entropy source for production keys, credentials, tokens, or other secrets.
