This section explains how the code components interact.

The Sniffer Module
Built using the Scapy library, this module listens to a specific network interface (e.g., eth0 or wlan0). It dissects the OSI model layers to extract relevant metadata.

 The Detection Engine
The engine uses a Random Forest Classifier. Why?

Quality Control: It reduces variance and prevents overfitting compared to a single decision tree.

Speed: It allows for parallel processing, which is essential for high-traffic environments.