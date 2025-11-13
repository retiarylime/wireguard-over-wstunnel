# Wireguard over wstunnel (TCP)


## About The Project

This is a python script that quickly and easily enables the use of wireguard over TCP using [wstunnel](https://github.com/erebe/wstunnel)

Use cases:
- Obfuscate wireguard as http traffic
- Bypass firewalls


## Getting Started

### Prerequisites 
This script require the following software to be installed / downloaded:
  - [python3](https://www.python.org/downloads/)
  - [wstunnel](https://github.com/erebe/wstunnel/releases)
  - [wireguard](https://www.wireguard.com/install/)

### Installation 

_Using source code_

1. Download latest [release](https://github.com/klementng/wireguard-over-wstunnel/releases/) source code
2. Extract zip file
3. Install required packages
   ```sh
   pip install -r requirements.txt 
   ```
4. **Configure the application**
   ```sh
   # Copy sample configuration files
   cp config.yml.sample config.yml
   cp wg0.conf.sample wg0.conf
   
   # Edit config.yml - REQUIRED: Set your wstunnel server endpoint
   # Edit wg0.conf - REQUIRED: Add your WireGuard private key and server details
   ```
   
   ⚠️ **Security Notice:** Never commit `config.yml`, `wg0.conf`, or `dns.json` to version control as they contain sensitive information (private keys, server IPs, credentials).

5. Start the program
   ```sh
   python main.py
   ```

 _Using pyinstaller precomplied binaries_
1. Download latest [release](https://github.com/klementng/wireguard-over-wstunnel/releases/) binary
2. Change permissions (for linux systems)
    ```sh
    chmod +x ./main 
    ```
3. **Configure the application**
   ```sh
   # Copy sample configuration files
   cp config.yml.sample config.yml
   cp wg0.conf.sample wg0.conf
   
   # Edit configuration files with your settings
   ```
4. Start the program (double click on windows)
    ```sh
    ./main 
    ```
<p align="right">(<a href="#readme-top">back to top</a>)</p>


## Usage
Additional Options:

```sh
usage: main.py [-h] [--config CONFIG] [--clean]

Wireguard over wstunnel

optional arguments:
  -h, --help            show this help message and exit
  --config CONFIG, -c CONFIG
                        Path to program config
  --clean               Clean wireguard tunnel that are not properly stopped
  --log_level LOG_LEVEL
                        Set logging level

```

### Configuration Files

**config.yml** - Main application configuration
- Set wstunnel server endpoint (required)
- Configure executable paths
- Enable/disable health checks
- See [config.yml.sample](./config.yml.sample) for all options

**wg0.conf** - WireGuard VPN configuration
- Contains your private key and peer settings
- Generate keys with: `wg genkey` (private) and `wg genpsk` (preshared)
- See [wg0.conf.sample](./wg0.conf.sample) for structure

⚠️ **Important:** Keep these files secure and never share them publicly. They are automatically excluded from git via `.gitignore`.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


## License

Distributed under the MIT License. See `LICENSE.txt` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
