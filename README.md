# A Hybrid Quantum-Classical Machine Learning Framework for Legal Petition Screening

This repository contains the Jupyter notebook (`Classical_and_Quantum_Classifiers_updated.ipynb`) used to reproduce all classical and quantum experiments reported in our paper.

## Dataset
This study uses the `single_dev` split (`single_dev-00000-of-00001.parquet`, 2,511 records) of the Court Judgment Prediction and Explanation (CJPE) task from the **Indian Legal Documents Corpus (ILDC)** (Malik et al., ACL-IJCNLP 2021). Due to dataset access terms, the raw Parquet file is not redistributed here. Place `single_dev-00000-of-00001.parquet` in the same directory as the notebook before running.

## Environment & Usage
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Run all cells top-to-bottom. The first code cell installs the required pinned dependencies:
   - `pyarrow`
   - `qiskit==2.5.2`
   - `qiskit-machine-learning==0.9.1`
3. Random seed is fixed to `42` across all splits, classical baselines (Logistic Regression, Linear SVM), the 4-qubit VQC, and the 4-/8-qubit Quantum-Kernel SVM.
