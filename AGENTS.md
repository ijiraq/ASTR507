# AGENTS.md

## Cursor Cloud specific instructions

### Overview
This is a UBC ASTR-507a graduate astrophysics course repository containing Jupyter notebooks for N-body orbital simulations using the REBOUND library. The main notebook (`Churyumov–Gerasimenko.ipynb`) simulates the comet 67P's orbit and close encounter with Jupiter.

### Key dependencies
- Python 3, numpy, matplotlib, rebound (pinned to 3.14.0 in `requirements.txt`), jupyter
- `requirements.txt` pins `numpy==1.19.0` which is incompatible with Python 3.12+. Install without version pins: `pip install numpy rebound==3.14.0 matplotlib jupyter`

### Running the application
- **Jupyter server**: `jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser --NotebookApp.token='' --NotebookApp.password=''` from `/workspace`
- **Execute notebook headlessly**: `jupyter nbconvert --to notebook --execute "Churyumov–Gerasimenko.ipynb" --output /tmp/output.ipynb --ExecutePreprocessor.timeout=300`
- **Run hello.py**: `python3 hello.py`

### Gotchas
- The `requirements.txt` pins `numpy==1.19.0` which will NOT install on Python 3.12+. The update script installs compatible versions without version pins for numpy.
- `rebound==3.14.0` must be used (not latest rebound 4.x) because the notebook uses `sim.calculate_orbits()` which was removed in rebound 4.x.
- The notebook filename contains a Unicode en-dash (`–`) character. Use proper quoting when referencing it in shell commands.
- No lint, test framework, or build system exists in this repo. Validation is done by executing the notebook successfully.
- `~/.local/bin` must be on `PATH` for jupyter commands to work (the update script handles this).
