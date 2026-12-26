Citri aims for the best performance on each combination of model and
hardware: an engine for one combination, developed by people who have that
hardware and specialized for it.

* The speed of an engine can be maintained only by people who have access to
  the real devices.
* Supporting multiple devices leads to abstractions, which hinder
  hardware-specific optimizations.

| Engine | Hardware | OS | Model | Developer | Install | Notes |
|---|---|---|---|---|---|---|
| [Muse Glimmer 1.5 on RX 7900 XTX / XT](https://github.com/kazuho/citri-museglimmer15-rx7900xtx) | Radeon RX 7900 XTX (24 GB) or XT (20 GB) | Linux | Meta's Muse Glimmer 1.5 30B INT4; unsloth's smaller quantizations | @kazuho | `gem install citri-museglimmer15-rx7900xtx` | 256K-token context, DFlash2 and image input by default; 143 tokens/s decode with DFlash2 on a 65K-token Python prompt |
| [Muse Glimmer 1.5 on R9700](https://github.com/tamayanaohito/citri-museglimmer15-r9700) | Radeon AI PRO R9700 (32 GB) | Linux (Mesa RADV) | Meta's Muse Glimmer 1.5 30B INT4 | @tamayanaohito | [Install the source gem from GitHub](https://github.com/tamayanaohito/citri-museglimmer15-r9700#install) | DFlash2, tested with text input and a 73,728-token context on Ubuntu 24.04 |
| [Muse Glimmer 1.5 on RX 7900 XTX, Windows](https://github.com/mldixdev/citri-museglimmer15-rx7900xtx-windows) | Radeon RX 7900 XTX (24 GB) | Windows 11 | Meta's Muse Glimmer 1.5 30B INT4 | @mldixdev, from @kazuho's engine | [Download the zip](https://github.com/mldixdev/citri-museglimmer15-rx7900xtx-windows/releases) and open `start.cmd` | 256K-token context, DFlash2 and image input by default; 186 tokens/s decode with DFlash2 on a 65K-token Python prompt with the card at 400 W; tested with Adrenalin 26.11.2 |
| [Qwen4 on Mac](https://github.com/kazuho/citri-qwen4-mac) | MacBook Pro, M4 Pro (24 GB) | macOS | Qwen4-35B-A3B-UD-IQ1_S | @kazuho | Not yet on RubyGems; [build from source](https://github.com/kazuho/citri-qwen4-mac/blob/main/benchmark-macbook.md#build-and-use) | About 10 GiB memory footprint; up to 107 tokens/s decode with MTP |
| [Qwen4 on RX 7900 XTX](https://github.com/kazuho/citri-qwen4-rx7900xtx) | Radeon RX 7900 XTX (24 GB) | Linux | Qwen4-35B-A3B GSQ-RCO-IQ3_XXS | @kazuho | `gem install citri-qwen4-rx7900xtx` | 256K-token context, DFlash2 and image input by default; 304 tokens/s decode with DFlash2 on a 65K-token Python prompt |
| [Qwen4 on RX 9070 XT](https://github.com/ikegam/citri-qwen4-rx9070xt) | Radeon RX 9070 XT (16 GB, RDNA4) | Linux (Mesa RADV) | Qwen4-35B-A3B GSQ-RCO-IQ3_XXS | @ikegam, with @gdexkarma's RDNA4 layout and 4-bit attention cache | Not yet on RubyGems; [build from source](https://github.com/ikegam/citri-qwen4-rx9070xt#install) | The RX 7900 XTX engine for a 16 GB RDNA4 card: 262,144-token context, DFlash2 and image input in 15.5 GiB of VRAM; 208–258 tokens/s decode with DFlash2; a 244,762-token prompt read in 64 s; `reasoning_budget_tokens` |

If you maintain an engine, add it to this table. Ports of Citron, the
predecessor of the Qwen4 engines, are listed on the legacy
[wiki of the Qwen4 on RX 7900 XTX engine](https://github.com/kazuho/citri-qwen4-rx7900xtx/wiki).