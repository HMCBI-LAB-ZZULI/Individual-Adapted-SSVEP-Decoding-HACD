# Individual-Adapted-SSVEP-Decoding-HACD
## Project Overview
This project addresses the three core challenges of Steady-State Visual Evoked Potential (SSVEP)-based Brain-Computer Interfaces (BCIs): data scarcity, individual variability, and temporal instability. An individual-adapted SSVEP decoding model is proposed, which integrates hybrid augmentation, collaborative discrimination, and a Double-Area network into an ensemble learning framework, covering three core aspects: data expansion, feature discrimination, and multi-band harmonic extraction:
- The hybrid augmentation strategy based on SAME and PLTS expands the training dataset to alleviate the problem of data scarcity;
- The collaborative discrimination method combining eTRCA-K and TDCA improves feature robustness and class separability;
- The Double-Area network based on multi-reference least-squares transformations effectively captures multi-band harmonic features to adapt to temporal instability.

## Usage Instructions
### 1. Environment Preparation
Install Python and the project's dependent libraries ( NumPy, SciPy, PyTorch/TensorFlow, scikit-learn). It is recommended to install them through a virtual environment:

### 2. Data Preparation
- Download the SSVEP Benchmark dataset（https://bci.med.tsinghua.edu.cn/download.html） and unzip it to the specified directory of the project (e.g., `./data/`);
- Ensure that the dataset format matches the code preprocessing logic
### 3. Model Running
Execute the main script to complete data augmentation, feature extraction, model training and testing:
（python main.py）
Key parameters (such as data length, augmentation strategy switch, network hyperparameters, etc.) can be adjusted through the command line or configuration file.
