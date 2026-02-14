# log-anomaly-detection-ml
This project applies unsupervised machine learning techniques to detect anomalies in system log data. It is designed to help identify unusual patterns, potential failures, or security issues in infrastructure environments by analyzing large-scale log datasets.

Modern cloud and DevOps systems generate massive volumes of logs. Manually monitoring these logs is inefficient and error-prone.

This project uses Isolation Forest, an anomaly detection algorithm, to automatically identify abnormal patterns in log data such as:

Sudden spikes in CPU or memory

Unusual request patterns

Latency anomalies

Error-rate spikes


Machine Learning Approach

Algorithm Used: Isolation Forest (Unsupervised Learning)

Why Isolation Forest?

Efficient for large datasets

Works well without labeled data

Detects rare and unusual behavior patterns

Language: Python

Libraries:

pandas

scikit-learn

numpy

matplotlib (optional for visualization)
