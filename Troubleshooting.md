## Simulator

| Symptom | First check |
| --- | --- |
| Python cannot find the script | Run the command in the folder containing both `skny_sar_scanner.py` and `requirements.txt`. |
| Missing NumPy, SciPy or Matplotlib | Use the same virtual environment interpreter for installation and execution. See the [setup commands](https://github.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-/wiki/Simulator). |
| No plot window appears | Open `sar_sim_demo_output.png` in the working directory or check the path printed in the terminal. |
| Reconstruction reports a missing scan key | Use a trusted scanner NPZ archive containing `scan`. A PNG is an image, not a scan archive. |

## Printed rail

- **Sled catches at the joint** — Check that the dovetail is fully seated and the rail tops are level. Test the sled on each half separately to isolate the problem.
- **Badge pins bind** — Remove brim material and test the coupon before changing scale. Record the measured pin diameter and socket size.
- **Dimensions look wrong** — Check millimeter units and 100% scale. Compare the assembled beam length without stands (314 mm) to the length with stands (342 mm).

## Get help

[Ask a question](https://github.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-/discussions) or [choose an issue template](https://github.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-/issues/new/choose). Include the revision and the smallest example that reproduces the problem. For a print issue, include material, layer height and measurements. Remove personal paths and device addresses. Follow the [security policy](https://github.com/SknyP3t3/SKNY-LABS-Microwave-SAR-Scanner-Rail-sknyRF-/security/policy) for sensitive reports.
