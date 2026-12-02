# Satellite vs Radar Nowcasting: Texas Hill Country Flood (July 2025)

Nowcasting storms with pySTEPS Lucas-Kanade optical flow, using satellite and radar data, scored with the Fractions Skill Score (FSS).

## 1. What you need

- Python 3.11 with conda (Miniforge or Anaconda)
- A free NASA Earthdata account: https://urs.earthdata.nasa.gov
- About 2 GB of free disk space

## 2. Set up the environment

```bash
conda create -n nowcast -c conda-forge python=3.11 pysteps opencv xarray netcdf4 h5netcdf h5py \
    earthaccess matplotlib pandas requests bottleneck cfgrib jupyterlab ipykernel -y
conda activate nowcast
```

## 3. Set up the NASA login

1. Log in at https://urs.earthdata.nasa.gov.
2. Go to **Applications → Authorized Apps** and approve **NASA GESDISC DATA ARCHIVE**.
3. The first notebook asks for your username and password once.

The radar data is public and needs no login.

## 4. Set the project folder

Each notebook has a globals cell near the top. Change `PROJECT` to the folder that holds the notebooks:

```python
PROJECT = Path("/your/path/to/Project")
```

## 5. Run the notebooks in this order

```bash
jupyter lab
```

Open each notebook and choose **Kernel → Restart Kernel and Run All Cells**.

| Order | Notebook | What it does |
|---|---|---|
| 1 | `Satellite_To_Radar.ipynb` | Pulls NASA satellite data, cleans it, and converts it to radar-like input |
| 2 | `Radar.ipynb` | Pulls NOAA MRMS radar data and puts it on the same grid as the satellite data |
| 3 | `Nowcast.ipynb` | Runs the nowcasts, scores them, and makes the result figures |

Notebook 2 needs the output of notebook 1. Notebook 3 needs the output of both.

## 6. What gets created

```
Project/
├── data_in/       raw downloaded files
├── data_parsed/   merged files (checkpoints)
├── data_ready/    final inputs for the nowcast notebook
├── results/       FSS scores (CSV)
└── figures/       all figures (PNG)
```

## Notes

- The first run takes a while because of the downloads (roughly 10 to 30 minutes in total). Later runs reuse the saved files and take a few minutes.
- If a download stops on a network error, run the cell again. It picks up where it left off.
- To rebuild a step from scratch, set its switch in the globals cell to `True` (`REPARSE`, `REMAKE_READY`, or `RERUN_SWEEP`).

## References

1. N. M. Roberts and H. W. Lean, "Scale-selective verification of rainfall accumulations from high-resolution forecasts of convective events," *Mon. Weather Rev.*, 2008.
2. S. Pulkkinen et al., "Pysteps: An open-source Python library for probabilistic precipitation nowcasting (v1.0)," *Geosci. Model Dev.*, 2019.
3. R. R. Burton et al., "Satellite-based nowcasting of West African mesoscale storms has skill at up to 4-h lead time," *Weather Forecast.*, 2022.
4. J. Smith et al., "Evaluating pySTEPS optical flow algorithms for convection nowcasting over the Maritime Continent using satellite data," *Nat. Hazards Earth Syst. Sci.*, 2024.
5. G. A. Vicente, R. A. Scofield, and W. P. Menzel, "The operational GOES infrared rainfall estimation technique," *Bull. Amer. Meteor. Soc.*, 1998.
