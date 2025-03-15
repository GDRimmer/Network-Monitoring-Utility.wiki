The NMAP scanning functionality of the Network Monitoring Utility provides a user-friendly interface for executing and analyzing network scans using the NMAP package. Users can select from several preconfigured scan types, including simple scans for common ports, comprehensive scans across full port ranges with OS detection, targeted OS detection scans, service version scans, or create custom scans with specific NMAP arguments. When initiating a scan, the application validates the target input (supporting single IPs, CIDR notation, or IP ranges) and sanitizes any custom arguments to prevent command injection. Scans run asynchronously in background threads, with real-time status updates and command output displayed to the user. Results are parsed and presented in an organized manner, showing discovered hosts with their IP addresses, hostnames, operating systems, and open ports with associated services. The system maintains a complete scan history, allowing users to review past results, generate network visualizations, access detailed host information, and manage their scan data by deleting old or failed scans. This functionality effectively wraps NMAP's powerful capabilities in an accessible web interface that requires no direct command-line interaction.

**NMAP Scan Setup Page**
<img width="1127" alt="nmap_scan" src="https://github.com/user-attachments/assets/52e0c054-e6e0-4af5-8cc8-6a39786e5087" />

**NMAP Active Scan Page**
<img width="1127" alt="nmap_active_scan" src="https://github.com/user-attachments/assets/3c0502dd-a2c1-41ef-aaec-c0ce6f772fc9" />

**Completed NMAP Scan**
<img width="1123" alt="nmap_completed_scan" src="https://github.com/user-attachments/assets/78ef406c-88ac-471c-934c-e5157f57b89d" />

**NMAP Results Host View**
<img width="1127" alt="host_detail_view" src="https://github.com/user-attachments/assets/008bdc3b-4835-4b54-9f6e-b4cd35547694" />

**NMAP Scan History**
<img width="1127" alt="nmap_scan_history" src="https://github.com/user-attachments/assets/3469680b-15e2-44ce-b991-c23991754ac3" />
