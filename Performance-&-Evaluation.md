In alignment with Quality Control standards, we evaluate the system using more than just "Accuracy."

_**Key Metrics**_
We measure success using the following:

Precision: The ratio of correctly identified attacks to the total flagged attacks.

Recall (Sensitivity): The ability to find all actual attacks.

F1-Score: The harmonic mean of Precision and Recall.

Confusion Matrix: A table used to describe the performance of the classification model.

_Known Limitations_
Encrypted Traffic: The current version cannot inspect the payload of HTTPS packets.

Hardware Constraints: Live sniffing at Gigabit speeds may result in packet drops without specialized hardware (like a dedicated NIC).