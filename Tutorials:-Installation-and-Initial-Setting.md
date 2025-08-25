# Φ-Down Tutorials

Welcome to the phidown wiki! This section provides step-by-step tutorials on how to use **Φ-Down** for different tasks. Each tutorial is organized as a dedicated page.

---

# Step 1: Installation

## Install from PyPI (Recommended)
```bash
pip install phidown
```


Or Install from Source with PDM or pip 

```
git clone https://github.com/ESA-PhiLab/phidown.git
cd phidown
pip install pdm
pdm install # or pip install .
```

# Configure Credentials

To authenticate with the **Copernicus Data Space Ecosystem (CDSE)**, you must provide S3 access credentials. These can be configured using a `.s5cfg` file or passed directly via the command line. 



---

## Option 1: Configure with `.s5cfg` File

Create a file named `.s5cfg` in the working directory and add the following content:

Manage S3 Credentials: https://eodata-s3keysmanager.dataspace.copernicus.eu/panel/s3-credentials

```ini
[default]
aws_access_key_id = your_access_key
aws_secret_access_key = your_secret_key
aws_region = eu-central-1
host_base = eodata.dataspace.copernicus.eu
host_bucket = eodata.dataspace.copernicus.eu
use_https = true
check_ssl_certificate = true

