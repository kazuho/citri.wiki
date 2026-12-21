The original developer (@kazuho) does not intend to support hardware he does
not have access to, for two reasons:

* The speed of an engine can be maintained only by people who have access to
  the real devices.
* Supporting multiple devices leads to abstractions, which hinder
  hardware-specific optimizations.

Each Citri engine runs one model family on one kind of hardware. He maintains
the following engines:

| Engine | Hardware | OS | Model | Install | Notes |
|---|---|---|---|---|---|
| [Muse Glimmer 1.5 on RX 7900 XTX](https://github.com/kazuho/citri-museglimmer15-rx7900xtx) | Radeon RX 7900 XTX (24 GB) | Linux | Meta's Muse Glimmer 1.5 30B INT4; unsloth's smaller quantizations | `gem install citri-museglimmer15-rx7900xtx` | 256K-token context, DFlash2 and image input by default; 143 tokens/s decode with DFlash2 on a 65K-token Python prompt |
| [Qwen4 on Mac](https://github.com/kazuho/citri-qwen4-mac) | MacBook Pro, M4 Pro (24 GB) | macOS | Qwen4-35B-A3B-UD-IQ1_S | Not yet on RubyGems; [build from source](https://github.com/kazuho/citri-qwen4-mac/blob/main/benchmark-macbook.md#build-and-use) | About 10 GiB memory footprint; up to 107 tokens/s decode with MTP |
| Qwen4 on RX 7900 XTX (coming soon) | Radeon RX 7900 XTX (24 GB) | Linux | Qwen4-35B-A3B GSQ-RCO-IQ3_XXS | | Until then, [Citron](https://github.com/kazuho/citron) |

## Engines by others

| Engine | Hardware | Author | Install | Notes |
|---|---|---|---|---|

If you maintain an engine, add it to this table. Ports of Citron, the
predecessor of the Qwen4 engines, are listed on the
[Citron wiki](https://github.com/kazuho/citron/wiki).
