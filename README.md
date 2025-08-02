# Anomaly detection algorithm to detect failing servers on a network

This notebook demonstrates the implementation of an anomaly detection algorithm to identify failing or anomalous servers within a network based on their throughput and latency metrics. The problem is framed as detecting outliers in an unlabeled dataset, where the majority of the data points represent normal server behavior, and a small subset may correspond to faulty or anomalous servers. The approach models the data using a Gaussian distribution, estimating the mean and variance of each feature to calculate the probability density for each example. Low-probability points are flagged as potential anomalies.

The exercise starts with a simple two-feature dataset to visualize the detection process, then progresses to a higher-dimensional dataset that better reflects real-world server metrics. Key steps include parameter estimation of the Gaussian model, selection of an optimal threshold for anomaly classification using a cross-validation set, and evaluation of the model's performance using the F1 score.

## Results

On the initial two-dimensional dataset, the algorithm successfully estimates Gaussian parameters and identifies regions of low probability corresponding to anomalies. By tuning the threshold based on the F1 score from the cross-validation set, the model achieves a high F1 score of 0.875, demonstrating strong performance in distinguishing anomalous from normal servers. The anomalies are visually highlighted on the scatter plot, confirming the model's effectiveness in a simple setting.

When applied to the more complex, 11-feature dataset, the anomaly detection algorithm again estimates Gaussian parameters and identifies anomalies based on the learned threshold. Although the F1 score drops to approximately 0.615, reflecting the increased difficulty of the task, the model still detects a significant number of anomalies (117 instances), validating the approach's applicability to real-world, high-dimensional data. This highlights the power and flexibility of Gaussian-based anomaly detection for monitoring server health in networked environments.

<img width="409" height="281" alt="Screenshot 2025-08-02 at 10 53 23" src="https://github.com/user-attachments/assets/e49fc997-58ef-4eb0-911a-56c70dbfb16e" />
