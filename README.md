# dca1000_lite

Minimal Python-only DCA1000 live UDP capture tool for TI IWR1843BOOST + DCA1000EVM.

No TI CLI.  
No `mmwavecapture`.  
No `uv`.  
No external Python packages.

Only Python stdlib sockets.

---

## What this does

`dca1000_lite.py` does two things:

1. Sends basic UDP control commands to DCA1000:
   - read FPGA version
   - system connection
   - reset FPGA
   - configure FPGA
   - configure packet delay
   - start record
   - stop record

2. Opens UDP port `4098` and receives live ADC packets from DCA1000.

---

## Network setup

Default DCA1000 setup:

```text
Laptop / host IP : 192.168.33.30
DCA1000 IP       : 192.168.33.180
Control port     : 4096
Data port        : 4098
```

Set Ethernet IP:

```bash
sudo ip addr flush dev enp2s0
sudo ip addr add 192.168.33.30/24 dev enp2s0
sudo ip link set enp2s0 up
```

Check:

```bash
ip -br addr show enp2s0
```

Expected:

```text
enp2s0 UP 192.168.33.30/24
```

---

## Setup

Create folder:

```bash
mkdir -p ~/Devstuff/PhD/mmwave_fpga/dca1000_lite
cd ~/Devstuff/PhD/mmwave_fpga/dca1000_lite
```

Create virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

No packages need to be installed.

---

## Increase UDP receive buffer

Run once before capture:

```bash
sudo sysctl -w net.core.rmem_max=134217728
sudo sysctl -w net.core.rmem_default=134217728
```

Why: DCA1000 sends fast UDP packets. Small buffers may drop packets.

---

## Normal capture flow

### 1. Configure radar in mmWave Studio

In mmWave Studio, configure IWR1843 normally:

```text
Connect
Load BSS/MSS firmware
RF Power Up
StaticConfig
DataConfig
SensorConfig
```

Use **software trigger** unless you have an external hardware trigger pulse.

Stop after `SensorConfig`.

---

### 2. Start DCA1000 live capture on Linux

```bash
cd ~/Devstuff/PhD/mmwave_fpga/dca1000_lite
source .venv/bin/activate
python dca1000_lite.py live
```

Wait until it says:

```text
Now press Trigger Frame in mmWave Studio.
Listening for UDP ADC packets on port 4098
```

---

### 3. Trigger frame in mmWave Studio

Click:

```text
Trigger Frame / Start Frame
```

Expected output:

```text
pkts=1000 last_seq=999 lost=0 rate=...
pkts=2000 last_seq=1999 lost=0 rate=...
```

That means live UDP ADC packet interception is working.

---

## Stop capture

Press:

```text
Ctrl+C
```

The script will send DCA1000 `stop_record`.

---

## Useful commands

Only initialize DCA1000:

```bash
python dca1000_lite.py init
```

Only start recording:

```bash
python dca1000_lite.py start
```

Only stop recording:

```bash
python dca1000_lite.py stop
```

Live capture:

```bash
python dca1000_lite.py live
```

---

## Hardware trigger note

If radar is set to hardware trigger mode:

```text
DCA1000 cannot trigger the radar by itself.
```

Hardware trigger mode needs a physical `SYNC_IN` pulse:

```text
3.3 V pulse
common GND
input to radar SYNC_IN pin
```

Without that pulse:

```text
no frames
no LVDS
no UDP ADC packets
```

For now, use software trigger.

---

## Packet format

Each DCA1000 ADC UDP packet starts with:

```text
bytes 0:4   sequence number, little-endian uint32
bytes 4:10  byte counter, little-endian 48-bit
bytes 10:   raw ADC payload
```

The script currently prints:

```text
packet count
last sequence number
estimated lost packets
packet rate
last packet size
```

It does not yet decode ADC samples.

---

## Debug checklist

### No UDP packets

Check:

```bash
sudo tcpdump -i enp2s0 -nn udp
```

If no packets:

```text
wrong Ethernet interface
wrong IP
DCA1000 not configured
radar not triggered
LVDS not enabled
```

---

### LVDS_PATH_ERR LED

Means DCA1000 started capture but valid LVDS data is not arriving.

Common causes:

```text
radar not configured till SensorConfig
wrong trigger mode
hardware trigger selected but no SYNC_IN pulse
DCA started too early
radar LVDS streaming not enabled
```

---

### HDR_ERR LED

Usually means bad/invalid LVDS packet/header stream.

Power cycle both boards and restart:

```text
1. configure radar till SensorConfig
2. run dca1000_lite.py live
3. trigger frame
```

---

## Intended next step

Current script only intercepts packets.

Next stages:

```text
UDP packet stream
→ remove 10-byte DCA header
→ reorder/check sequence numbers
→ convert ADC bytes to int16 IQ samples
→ reshape by chirp / RX / sample
→ range FFT
→ Doppler FFT
→ angle processing
```

For RFSoC use:

```text
Python socket prototype on ARM PS
then move hot path to PL / DMA / AXI-stream
```
