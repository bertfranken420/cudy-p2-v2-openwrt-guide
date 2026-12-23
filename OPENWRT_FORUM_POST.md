# Cudy P2 V2 (EU) — Full Teardown Photos, GPIO 7 RF Switch Proof, 4× SMA Mod & OpenWrt 25.12.7 Patches

Hi everyone,

Since there weren't any internal PCB teardown photos or verified antenna-routing measurements for the **Cudy P2 V2 (EU)** (MT7981 + MeiG SRM810-EU) yet, I tore mine down, mapped every internal coax connector (`ANT0`–`ANT7`) and RF switch (`U70`/`U71`), ran a live per-band RF sweep on **OpenWrt 25.12.7 (Linux 6.12.122)**, and published everything cleanly on GitHub:

**GitHub Repo (14 hi-res teardown photos, full guide & clean `v25.12.7` patches):**
`https://github.com/bertfranken420/cudy-p2-v2-openwrt-guide`

### Key Findings
1. **Verified P2 V2 Disassembly (no broken clips):**
   - Bottom rubber ring + 2 screws → pry off **top** center plastic circle + 4 screws → slide outer cylinder off → 4 screws to split internal plastic core → unclip 3 top Wi-Fi antennas → flip PCB 180° + 4 screws for heatsink/mount.
2. **Hardware RF Switch Confirmed (`MT7981 GPIO 7`):**
   - `/sys/class/gpio/ant/value` (`0` = Internal, `1` = External SMA) drives two 6-pin SPDT RF switches (`U70` & `U71`) right above the `SRM810-EU` shield.
3. **Live RF Proof — Stock 2× Rear SMA Ports Are 5G n78-Only!**
   - Toggling `GPIO 7` (`0 → 1`) with empty SMA jacks produces **0 dB change** on **LTE B20 (800), B8 (900), and B3 (1800)** (both RX0 & RX1 stay on internal `ANT0`/`ANT2`), and an instant, repeatable **`-9.0` to `-9.5 dB` drop in 5G NR n78 (3500 MHz) RSSI** (2 of the 4 n78 chains switch to the rear SMA ports; `ANT4`/`ANT5` stay internal).
4. **4× SMA Full-Band Mod:**
   - All 8 internal cellular connectors are standard **IPEX-1 (U.FL)**. Unplug **`ANT0` (`JH0`)** and **`ANT2` (`JH2`)** on the **bottom of the PCB** and connect 2× `IPEX-1 → SMA Female` pigtails (`1.13 mm`, `15–20 cm`) to get full-band 700–2700+ MHz external ports alongside the stock n78 SMA ports.
5. **Clean OpenWrt `v25.12.7` Patches Included:**
   - Includes `0001` & `0002` clean `git format-patch` files (DTS, GPIO 7 `ant`, `kmod-sprd-pcie` building cleanly on Linux `6.12.122`) with zero personal configs, plus a MeiG SRM810-EU AT command cheatsheet (`AT+SPENGMD=0,6,0` / `0,14,1`).

Hope this saves other Cudy P2 V2 owners a bunch of guesswork!
