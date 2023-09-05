Welcome to the User Manual for HTB-Helper. This guide will provide an overview of the tool's features and how to use them effectively.

## Overview

HTB-Helper is designed to streamline the process of penetration testing by providing a suite of tools and resources in one place.

## Features

1. **Error Handling**: Comprehensive error logging to ensure smooth operations.
2. **Nmap Scanning**: Advanced network scanning and enumeration.
3. **Payload Generation**: Create payloads tailored to specific vulnerabilities.
4. **Tool Installation**: Automated setup of essential tools.

## Using HTB-Helper

1. **Starting the Tool**:

Run the `main.py` script:

```bash
python main.py
```

2. **User Input**:

The script will prompt you for basic information like machine name, IP, and type.

3. **Directory Setup**:

HTB-Helper will create a directory structure based on the machine name provided.

4. **Tool Installation**:

The script will then proceed to install necessary tools. This step is automated, but you can monitor the progress through on-screen prompts.

5. **Scanning and Payload Generation**:

Based on the machine type and IP, HTB-Helper will run Nmap scans and generate appropriate payloads.

6. **Reviewing Results**:

All results, payloads, and logs will be saved in the directory structure created earlier.

## Advanced Features

For in-depth guides on specific features like [Nmap scanning](https://github.com/cywf/htb-helper/wiki/Guide-to-Nmap) or [payload generation](), refer to the respective Wiki pages.