## First run without hardware

Install Git and Python 3, then open a terminal in a folder where you can create a new project. If you already have the files, open the folder containing `requirements.txt` and skip the clone step.

```sh
git clone https://github.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-.git skny-sar-rail
cd skny-sar-rail
```

### Windows PowerShell

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe skny_sar_scanner.py --sim
```

### macOS or Linux

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python skny_sar_scanner.py --sim
```

## Check the result

Open `sar_sim_demo_output.png` in the project folder. The terminal reports the distance from each known target to its nearest reconstructed peak. [Read the heatmap](https://github.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-/wiki/Reading-the-heatmap) to interpret those distances.

To compare runs without overwriting the first image, repeat the last command with `--freq 10.0 --out-png sim-10ghz.png` appended. This changes the simulated frequency only.

## Reconstruct a saved scan

For a trusted project archive, replace `--sim` with `--reconstruct sar_live_scan.npz --out-png reconstruction.png`. The archive needs a `scan` array. The script uses `background` and `center_ghz` when present. If frequency metadata is missing, pass the recorded frequency in GHz with `--freq`.
