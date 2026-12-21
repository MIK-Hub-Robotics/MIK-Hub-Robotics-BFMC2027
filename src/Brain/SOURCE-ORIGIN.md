# Bosch Brain source copy

This directory contains a copy of the Bosch Future Mobility Challenge Brain repository.

- Upstream: https://github.com/ECC-BFMC/Brain
- Upstream revision: 437a4890b500d190679aa03167cf7c32a3e7a469
- Shared data source: https://github.com/ECC-BFMC/Shared/tree/data
- Shared source copied into src/data; generated __pycache__ files were not included.
- The upstream .gitmodules file was removed because its src/data dependency has been copied into this directory.

The original Bosch license is retained in LICENSE. Keep Bosch copyright and license notices when modifying or redistributing this code.

## Dashboard security note

The frontend source currently contains a hard-coded MD5 password hash. Because this repository is public and the check runs in client-side code, treat the value as exposed and do not rely on it as server-side authentication. Before using the dashboard on an untrusted network, replace the check with server-side authentication and rotate any real password represented by the hash.
