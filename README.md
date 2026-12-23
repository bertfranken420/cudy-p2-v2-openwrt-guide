# Cudy P2 V2 (EU) — Hardware Teardown, RF Antenna Routing, 4× SMA Mod & OpenWrt 25.12.7 Guide

Complete hardware teardown, internal PCB & coax connector map, live RF proof of the **MT7981 GPIO 7** external antenna switch, **4× SMA full-band mod** instructions, **MeiG SRM810-EU (Unisoc V510)** AT command cheatsheet, and clean **OpenWrt `v25.12.7`** patches for the **Cudy P2 V2 (EU)** 5G router.

---

## 1. Hardware Summary

| Component | Specification |
|---|---|
| **Model / PCB** | Cudy P2 V2 (EU) · PCB `300100342` |
| **SoC** | MediaTek **MT7981** (`mediatek/filogic`, dual-core Cortex-A53 1.3 GHz) |
| **RAM / Flash** | 512 MB RAM / 64 MB SPI-NAND (`ubi`) |
| **Switch / Ethernet** | MediaTek MT7531 · 2× GbE (1× WAN/LAN + 1× LAN) |
| **Wi-Fi** | MT7981 2×2 DBDC Wi-Fi 6 (AX3000) · 3× internal PCB antennas (2× `South Star P4-W2` + 1× `NDX P2 WIFI 3`) |
| **5G Modem** | **MeiG Smart `SRM810-EU`** (`SRM810UEU-2XX`, Unisoc V510 / UDX710 LGA soldered on board, PCIe `pcie0`, AT port `/dev/stty_nr31`) |
| **External Ports** | 2× rear **SMA Female** (`E_JH4`, `E_JH5`) switched via **MT7981 GPIO 7** |
| **Internal Coax Plugs** | Standard **IPEX-1 (U.FL)** (2.0 mm snap-on, 1.13 mm coax) |
| **UART Header** | `J6` right next to SMA port 0 — labeled `TX`, `RX`, `GND`, `3V3` (115200 8N1 3.3V) |

---

## 2. Disassembly (Verified P2 V2 Steps)

No clips need to be forced or broken:

1. **Bottom:** Remove the bottom rubber ring/stand and undo the **2 hidden screws**.
2. **Top:** Pry off the **top** center solid plastic disc with a plastic spudger and loosen the **4 screws** → slide the outer cylindrical capsule off the internal core.
3. **Core:** Remove the **4 screws** holding the white internal plastic core together → split the core into two halves.
4. **Wi-Fi Crown:** Unclip the **3 top Wi-Fi PCB antennas** and feed them through the center hole.
5. **PCB & Heatsink:** Flip the PCB 180° to the opposite side and undo the **4 screws** to free the PCB from the heatsink/frame.

| Internal Core (`ANT2` & Rear SMA Ports) | Split Frame, Heatsink & Bottom Base |
|---|---|
| ![Core SMA](photos/02-core-overview-ant2-sma-ports.jpg) | ![Split Frame](photos/14-frame-split-pcb-with-heatsink.jpg) |

| Frame Half 1 (`ANT2`, `ANT3/5`, `ANT1/4`) | Frame Half 2 (`ANT0`, `ANT3/5`, `ANT1/4`) |
|---|---|
| ![Frame Half 1](photos/15-frame-half-ant2-ant3-ant14.jpg) | ![Frame Half 2](photos/16-frame-half-ant0-ant3-ant14.jpg) |

| Top PCB (Heatsink & Blue SMA Coax) | Rear SMA Jacks (`E_JH4`/`E_JH5`) & `J6` UART |
|---|---|
| ![Top PCB Heatsink](photos/17-pcb-top-heatsink-blue-sma-coax.jpg) | ![SMA and UART](photos/25-pcb-top-sma-uart-j6-closeup.jpg) |

---

## 3. Complete Internal RF & IPEX-1 Connector Map (`ANT0`–`ANT7` + `U70`/`U71`)

The Cudy P2 V2 uses **6 internal cellular PCB antennas** split across frequency bands plus **2× rear SMA jacks** wired through **two 6-pin SPDT RF switches (`U70` & `U71`)** controlled by **MT7981 GPIO 7**:

| PCB Side | Silkscreen | Coax Color | Connected To | Role / Bands | Switched by GPIO 7? |
|---|---|---|---|---|---|
| **Bottom** | **`ANT0`** (`JH0`) | Grey | Full-length (~135 mm) `P2 2.0 ANT0` PCB | **4G + 5G Low/Mid/High Main** (700–2700+ MHz) | **NO** (always internal) |
| **Bottom** | **`ANT2`** (`JH2`) | Black | Full-length (~135 mm) `P2 2.0 ANT2` PCB | **4G + 5G Low/Mid/High Diversity** (700–2700+ MHz) | **NO** (always internal) |
| **Bottom** | **`ANT4`** (`JH3`) | Black | Short (~60 mm) `P2 2.0 ANT1 ANT4` PCB | **5G n78 / High-Band MIMO** | **NO** (always internal) |
| **Top** | **`ANT5`** (`JH1`) | Grey | Compact (~40 mm) `P2-2.0 ANT3 ANT5` PCB | **5G n78 / High-Band MIMO** | **NO** (always internal) |
| **Top** | **`ANT3`** (`JH5`) | Grey | Compact (~40 mm) `P2-2.0 ANT3 ANT5` PCB | **5G n78 MIMO** ↔ switches via **`U71`** | **YES (`U71`)** |
| **Top** | **`ANT7`** | **Blue** | **Rear SMA Port `0` (`E_JH4`)** | **External SMA 0** ↔ swaps with `ANT3` via **`U71`** | **YES (`U71`)** |
| **Top** | **`ANT1`** (`JH4`) | Black | Short (~60 mm) `P2 2.0 ANT1 ANT4` PCB | **5G n78 MIMO** ↔ switches via **`U70`** | **YES (`U70`)** |
| **Top** | *(next to `ANT1`)* | **Blue** | **Rear SMA Port `1` (`E_JH5`)** | **External SMA 1** ↔ swaps with `ANT1` via **`U70`** | **YES (`U70`)** |

| Top PCB: `ANT1/3/5/7`, Blue SMA Leads & `U70`/`U71` RF Switches | Bottom PCB: `ANT0` (`JH0`), `ANT4` (`JH3`), `ANT2` (`JH2`) |
|---|---|
| ![Top RF Switches](photos/23-pcb-top-ant1-ant3-ant5-ant7-rf-switches.jpg) | ![Bottom ANT0 ANT2](photos/29-pcb-bottom-ant0-ant2-ant4-closeup-1.jpg) |

---

## 4. Software / GPIO 7 RF Switch & Live Band Routing Proof

Contrary to some online specs, the Cudy P2 V2 **does** have a software-controlled RF switch on **MT7981 GPIO 7** (`gpio-519`, active high):

```sh
# Enable external rear SMA ports (persistent in OpenWrt)
uci set system.ant.value='1'
uci commit system
echo 1 > /sys/class/gpio/ant/value

# Switch back to internal antennas
uci set system.ant.value='0'
uci commit system
echo 0 > /sys/class/gpio/ant/value
```

### Live RF Sweep (`ant=0` Internal vs. `ant=1` Bare/Empty SMA Ports)
Tested live on OpenWrt using `AT+SPENGMD=0,6,0` (0.01 dBm per-chain LTE RX0/RX1 RSRP/RSSI) and `AT+SPENGMD=0,14,1` (5G NR RSRP/RSSI/SINR). Any band routed to the SMA jacks drops sharply when switched to bare/open SMA ports; any band hardwired to internal antennas stays flat:

| Band (Frequency) | Metric / Chain | Internal (`ant=0`) | Empty SMA (`ant=1`) | Restored (`ant=0`) | Verdict |
|---|---|---:|---:|---:|---|
| **LTE B20 (800 MHz)** | RX0 / RX1 RSRP | `-69.3 / -79.7 dBm` | `-69.0 / -80.0 dBm` | `-69.1 / -79.7 dBm` | **0 dB — Internal only** |
| | RX0 / RX1 RSSI | `-46.0 / -55.0 dBm` | `-47.0 / -56.0 dBm` | `-47.0 / -57.0 dBm` | No change |
| **LTE B8 (900 MHz)** | RX0 / RX1 RSRP | `-80.2 / -69.8 dBm` | `-77.1 / -69.3 dBm` | `-80.7 / -69.9 dBm` | **0 dB — Internal only** |
| | RX0 / RX1 RSSI | `-57.0 / -49.0 dBm` | `-56.0 / -48.0 dBm` | `-57.0 / -49.0 dBm` | No change |
| **LTE B3 (1800 MHz)** | RX0 / RX1 RSRP | `-92.5 / -88.2 dBm` | `-91.7 / -88.1 dBm` | `-92.1 / -88.0 dBm` | **0 dB — Internal only** |
| | RX0 / RX1 RSSI | `-64.0 / -62.0 dBm` | `-63.0 / -62.0 dBm` | `-63.0 / -61.0 dBm` | No change |
| **5G NR n78 (3500 MHz)** *(Run 1)* | **NR RSSI** | **`-71.5 dBm`** | **`-80.5 dBm`** | **`-71.6 dBm`** | **`-9.0 dB` instant drop** |
| | NR RSRP | `-89.4 dBm` | `-92.2 dBm` | `-92.3 dBm` | `-2.8 dB` |
| **5G NR n78 (3500 MHz)** *(Run 2)* | **NR RSSI** | **`-72.3 dBm`** | **`-81.8 dBm`** | **`-71.3 dBm`** | **`-9.5 dB` instant drop** |
| | NR RSRP | `-90.2 dBm` | `-92.8 dBm` | `-91.9 dBm` | `-2.6 dB` |

**Takeaway:**
- **Stock 2× rear SMA ports ONLY carry 2 of the 4 chains of 5G n78 (3.3–4.2 GHz).**
- **4G LTE (B20 / B8 / B3)** stays 100% on internal `ANT0` + `ANT2`. Buying a wideband 700–4200 MHz antenna for the stock SMA ports gives **0 dB** on 4G!

---

## 5. 4× SMA Full-Band Mod (External 4G + 5G Everywhere)

To bring **700–2700+ MHz (4G + low/mid 5G)** outside as well (essential for 5G NSA anchors and remote/vanlife areas):

1. Order **2× `IPEX-1 (U.FL) to SMA Female bulkhead` pigtails** (`1.13 mm` or `RG178`, `15–20 cm`, `50 Ω` — **not** MHF4 and **not** RP-SMA).
2. Unplug the internal grey (`ANT0` / `JH0`) and black (`ANT2` / `JH2`) coax leads on the **bottom of the PCB** ([photo](photos/29-pcb-bottom-ant0-ant2-ant4-closeup-1.jpg)).
3. Snap in the 2× new IPEX-1 pigtails, mount the 2× SMA bulkheads in `6.5 mm` holes on the rear shell, and pair all 4 SMA ports with a **4×4 MIMO wideband antenna** (e.g. Poynting MIMO-4-4 / Teltonika 4×4) or **2×2 wideband (700–2700 MHz) + 2×2 3.5 GHz n78**.

---

## 6. Clean OpenWrt `v25.12.7` Build Patches

The [`patches/`](patches/) directory contains clean, stripped patches (zero personal configs, keys, or credentials) adding **Cudy P2 V2** DTS, GPIO 7 `ant` switch, and `kmod-sprd-pcie` (`Linux 6.12.122`) cleanly on top of upstream **`OpenWrt v25.12.7`**:

```sh
git clone --depth 1 --branch v25.12.7 https://git.openwrt.org/openwrt/openwrt.git
cd openwrt
git am /path/to/patches/0001-*.patch /path/to/patches/0002-*.patch
./scripts/feeds update -a && ./scripts/feeds install -a
# Select Target: MediaTek ARM -> Filogic 8x0 -> Cudy P2 v2
make menuconfig
make -j$(nproc)
```

---

## 7. MeiG SRM810-EU (Unisoc V510) AT Command Cheatsheet

Useful engineering & band-locking AT commands on `/dev/stty_nr31`:
- `AT+SGCELLINFOEX` — Full LTE + 5G NR EN-DC serving cell summary
- `AT+SPENGMD=0,6,0` — LTE engineering dump with **0.01 dBm per-chain RX0/RX1 RSRP & RSSI**
- `AT+SPENGMD=0,14,1` — 5G NR engineering dump with **0.01 dBm NR RSRP, RSRQ, SINR & instantaneous NR RSSI**
- `AT^CELLINFO=2` — Intra/inter-frequency neighbor cells
- `AT^SYSCFGEX="00",all,0,2,<lte_hex_mask>,0,all,all,1` — LTE band lock (`B1=1`, `B3=4`, `B7=40`, `B8=80`, `B20=80000`, `B28=8000000`; use `all,all` to restore)
- `AT^NWCFG="nr5g_disable_mode",<0|1|2>` — `0` = Auto SA+NSA, `1` = 5G NSA + LTE, `2` = 5G SA

---

## 8. Bonus Tool: `tools/cell-guard`

[`tools/cell-guard`](tools/cell-guard) is a lightweight, zero-flash-wear passive cellular wardriving logger & IMSI-catcher anomaly detector for OpenWrt (flags unexpected 2G/3G downgrades, abnormally strong unknown towers, unknown TACs, and 0-neighbor cells).
