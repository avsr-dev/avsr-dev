Static analysis of Windows malware: loaders, info-stealers and the tricks they use to hide their imports.

**Tools**

- [loaderlens](https://github.com/avsr-dev/loaderlens) names hashed WinAPI imports inside IDA. There is [a version in the browser](https://site.avsr.dev/) too.
- [pe2yara](https://github.com/avsr-dev/pe2yara) drafts a YARA rule from a PE and groups similar samples.
- [coldpage](https://github.com/avsr-dev/coldpage) describes a suspicious file without running it.
- [yara-rules](https://github.com/avsr-dev/yara-rules) is a small set of hunting rules that say what they miss.

Longer notes are at [site.avsr.dev](https://site.avsr.dev/writing/). Mail: adrien.avsr.dev@gmail.com
