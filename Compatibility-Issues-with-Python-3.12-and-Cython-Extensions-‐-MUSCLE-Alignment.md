**aPhyloGeo** (and dependencies like `pymuscle5`) may fail to install in environments with **Python 3.12** or newer, showing errors related to `use_tracing` and `_PyCFrame`.  
This happens because some Cython extensions are not yet compatible with Python 3.12.

## Recommended Solution

### 1. Use Python 3.11

On Ubuntu 20.04 (focal) or GitHub Codespaces, install Python 3.11 with:

```bash
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt-get update
sudo apt-get install python3.11 python3.11-venv python3.11-dev
```

### 2. Configure Poetry to Use Python 3.11

From your project root directory:

```bash
poetry env use python3.11
poetry install
```

### 3. Verify the Python Version

```bash
python --version
```
It should display `Python 3.11.x`.

---

**Note:**  
If you are using another operating system or distribution, make sure Python 3.11 is installed and selected as the interpreter for your virtual environment.
