This page details how the model "learns" to distinguish between a regular user and an attacker.

_** Dataset Selection**_
We primarily utilize the NSL-KDD dataset, which addresses several inherent problems in the original KDD’99 dataset (like redundant records).

Features: 41 attributes including duration, protocol type, service, and flag.

Labels: 5 main classes (Normal, DoS, Probe, R2L, U2R).

⚙️ Feature Engineering
To improve model accuracy, we apply:

One-Hot Encoding: For categorical variables like protocol_type.

Min-Max Scaling: Ensuring numerical values (like src_bytes) are normalized.

Correlation Analysis: Removing redundant features to reduce computational overhead—applying principles from Linear Algebra to ensure our feature matrix is well-conditioned.

Page 3: System Architecture