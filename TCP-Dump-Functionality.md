The TCPDump functionality of the Network Monitoring Utility provides a streamlined interface for capturing and analyzing network packets without requiring command-line expertise. Users can configure packet captures by selecting the network interface (such as eth0, wlan0, or lo), specifying a packet count limit or choosing unlimited capture, and applying filters based on protocol (TCP, UDP, ICMP, or ARP), port number, or host IP address. When initiated, captures run asynchronously with real-time status updates and command output displayed in the browser. The application securely stores the packet data in standard PCAP format files, which users can download for detailed analysis in tools like Wireshark. The capture history interface allows users to view all previous captures, access detailed information about each one, and manage their data by stopping active captures or deleting unwanted files. This feature effectively bridges the gap between TCPDump's powerful packet capture capabilities and the accessibility needs of users who may not be familiar with command-line utilities, while maintaining the full analytical potential of the captured network data.

**TCP Dump Setup Page**
<img width="1126" alt="tcp_dump_view" src="https://github.com/user-attachments/assets/5f977d74-8442-49b1-a736-8019574714d6" />

**TCP Dump Active Capture**
![tcp_dump_active](https://github.com/user-attachments/assets/6b1964a6-5b91-4f4d-971a-bc0577cf5d87)

**TCP Dump Historical Captures**
<img width="1124" alt="tcp_dump_history" src="https://github.com/user-attachments/assets/c57817b4-014a-40d7-ae46-e07f3eace2ff" />
