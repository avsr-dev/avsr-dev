<div align="center">

<img src="avatar.svg" width="120" alt="AV - Adrien Vasseur" />

# Adrien Vasseur · `avsr`

**Reverse engineer & malware analyst** - Lyon, France

Windows loaders · info-stealers · C2 protocols · YARA / Sigma

`avsr.dev` · `adrien.avsr.dev@gmail.com` · `@avsr@infosec.exchange`

</div>

---

I take Windows malware apart for a living: loaders, droppers, stealers and RATs. I unpack them statically when the obfuscation lets me, rebuild their C2 protocols, and turn what I find into detection rules and tools that other analysts can use.

### Tools

| Repo | What it does |
|---|---|
| [`pe2yara`](https://github.com/avsr-dev/pe2yara) | Generate a YARA rule from a PE; cluster samples by string/import similarity. Python, stdlib only. |
| [`loaderlens`](https://github.com/avsr-dev/loaderlens) | IDA Pro plugin: resolves hashed API imports (ROR13, FNV-1a, CRC32, djb2) and labels calls. |
| [`coldpage`](https://github.com/avsr-dev/coldpage) | Triage CLI for suspicious files: hashes, entropy, PE sections, embedded objects, indicators. Go. |
| [`yara-rules`](https://github.com/avsr-dev/yara-rules) | High-signal hunting rules with source notes. |

### Writing

- [Dumping a ROR13 import table without running the loader](https://avsr.dev/writing/dumping-a-ror13-import-table-without-running-the-loader.html)
- [StealC v3 notes: statically unpacking the DLL side](https://avsr.dev/writing/stealc-v3-static-unpacking-the-dll-side.html)
- [From a squeaky driver to a terminated process: tracing a BYOVD attempt](https://avsr.dev/writing/from-a-squeaky-driver-to-a-terminated-process.html)
- [YARA is a scalpel: 12 high-signal rules from a Pikabot sample](https://avsr.dev/writing/yara-is-a-scalpel.html)

### Stack

`IDA Pro` `Ghidra` `x64dbg` `WinDbg + TTD` `Frida` `Python` `C++` `C#` `Go` `Rust` `YARA` `Sigma` `Volatility 3`
