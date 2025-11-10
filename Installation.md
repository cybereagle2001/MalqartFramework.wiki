#### Prerequisites

*   **Python 3.6+**
*   **Git**
*   **Netcat** (`nc`) for shell listener modules.

#### Steps

1.  **Clone the Framework:**
    ```bash
    git clone https://github.com/cybereagle2001/MalqartFramework.git
    cd MalqartFramework
    ```

2.  **Clone Individual Module Repositories:**
    ```bash
    # Clone each module into the MalqartFramework directory
    git clone https://github.com/cybereagle2001/Malqart_shell_module.git
    git clone https://github.com/cybereagle2001/Malqart-Clickjacker-Module.git
    git clone https://github.com/cybereagle2001/Malqart_403_Forbidden_Module.git
    git clone https://github.com/cybereagle2001/Malqart_CVSS_Module.git
    git clone https://github.com/cybereagle2001/Malqart_nvdscanner.git
    git clone https://github.com/cybereagle2001/Malqart-Subdomain-Enumerator.git
    git clone https://github.com/cybereagle2001/Malqart-Android-Data-Exporter.git
    git clone https://github.com/cybereagle2001/Malqart_Bruteforcer_Module.git
    # Add more as needed
    ```

3.  **Install Dependencies & Download SecLists:**
    *   Run the integrated setup from the main directory:
        ```bash
        python3 MalqartDatabase_config.py
        ```
        Then, uncomment the setup lines in `MalqartDatabase_config.py` and run it again:
        ```python
        # Inside MalqartDatabase_config.py, uncomment these lines:
        # if __name__ == "__main__":
        #     setup_framework()
        ```
        ```bash
        python3 MalqartDatabase_config.py
        ```
    *   *Alternatively*, install dependencies manually for each module as specified in their individual READMEs (e.g., `pip3 install requests cvss paramiko`).

4.  **Launch the Framework:**
    ```bash
    chmod +x malqart.py
    ./malqart.py
    # Or
    python3 malqart.py
    ```

