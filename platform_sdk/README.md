![](https://i.imgur.com/waxVImv.png)
### [View all Roadmaps](https://github.com/nholuongut/all-roadmaps) &nbsp;&middot;&nbsp; [Best Practices](https://github.com/nholuongut/all-roadmaps/blob/main/public/best-practices/) &nbsp;&middot;&nbsp; [Questions](https://www.linkedin.com/in/nholuong/)
<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=24&pause=1000&color=F7931E&width=435&lines=Hello%2C+I'm+Nho+Luong🇻🇳🇻🇳🇻🇳🇻🇳🇻)](https://git.io/typing-svg)

# **About Me🇻**
- ✍️ Blogger
- ⚽ Football Player
- ♾️ DevOps Engineer
- ⭐ Open-source Contributor
- 😄 Pronouns: Mr. Nho Luong
- 📚 Lifelong Learner | Always exploring something new
- 📫 How to reach me: luongutnho@hotmail.com

![GitHub Grade](https://img.shields.io/badge/GitHub%20Grade-A%2B-brightgreen?style=for-the-badge&logo=github)
<p align="left"> <img src="https://komarev.com/ghpvc/?username=amanpathak-devops&label=Profile%20views&color=0e75b6&style=flat" alt="amanpathak-devops" /> </p>


### README.md

# NTG SDK

## Overview

The NTG SDK provides a command-line tool to interact with the Hello Next Gate Tech Cloud Function. This SDK allows you to send POST requests with JSON payloads and verify the responses against expected outputs dynamically.

## Features

- **Send POST Requests**: Easily send POST requests to the Cloud Function with a specified JSON payload.
- **Sanity Check**: Automatically compare the function's response to the expected output.
- **Dynamic Expected Response**: Generate expected response dynamically by simulating the function call in `main.py`.

## Installation

1. **Install the SDK**:
   ```sh
   pip install -e platform_sdk/
   ```

## Usage

1. **Prepare JSON payload**:
   - Create a JSON file (e.g., `message.json`) with your message:
     ```json
     {
         "message": "Nho Luong Here."
     }
     ```

2. **Run the SDK command**:
   ```sh
   ntg-sdk <URL> <JSON_FILE>
   ```
   - Example:
     ```sh
     ntg-sdk https://europe-west2-next-gate-tech-project.cloudfunctions.net/prod-hello_next_gate_tech message.json
     ```

   **Expected Output**
   ```
   Debug: Generated expected response: Hello, Next Gate Tech! Mark Here!
   +-----------------------------------+
   | Expected response from main.py:   |
   | Hello, Next Gate Tech! Mark Here! |
   +-----------------------------------+
   +-----------------------------------------------------------------------------------------+
   | Calling the Cloud Function at:                                                          |
   | https://europe-west2-next-gate-tech-project.cloudfunctions.net/dev-hello_next_gate_tech |
   +-----------------------------------------------------------------------------------------+
   +-----------------------------------+
   | Function response:                |
   | Hello, Next Gate Tech! Mark Here! |
   +-----------------------------------+
   +-------------------------------------------------------------------------+
   | Sanity check passed: The function response matches the expected output. |
   +-------------------------------------------------------------------------+
   ```

## Command-Line Tool

- **Installation**: The `ntg-sdk` command-line tool is installed via the `setup.py` script.
- **Entry Point**: Defined in `setup.py` under `entry_points` as `ntg-sdk=platform_sdk.sdk:main`.

## Requirements

- **Python 3.6+**
- **Requests Library**

![](https://i.imgur.com/waxVImv.png)
# I'm are always open to your feedback🚀
# **[Contact Me🇻]**
* [Name: Nho Luong]
* [Telegram](+84983630781)
* [WhatsApp](+84983630781)
* [PayPal.Me](https://www.paypal.com/paypalme/nholuongut)
* [Linkedin](https://www.linkedin.com/in/nholuong/)

![](https://i.imgur.com/waxVImv.png)
![](Donate.png)
[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/nholuong)

# License🇻
* Nho Luong (c). All Rights Reserved.🌟
