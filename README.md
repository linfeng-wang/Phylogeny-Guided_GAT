# Decoding Positive Selection in Mycobacterium tuberculosis with Graph Attention Networks

This repository contains the full codebase and data pipeline for detecting positively selected mutations in *Mycobacterium tuberculosis* using phylogeny-guided Graph Attention Networks (GAT). The method leverages phylogenetic trees and SNP presence patterns to identify adaptive mutations under selection, especially those potentially linked to drug resistance.

---

## 🔍 Project Summary

Positive selection is a driving force behind the evolution of drug resistance in *M. tuberculosis*. While conventional phylogenetic methods provide insights into evolutionary history, they are limited in automated detection of adaptive variants. Here, we model the evolutionary structure of pathogen lineages as graphs and apply GATs to learn topologically-informed representations that can distinguish positively selected mutations from neutral ones.

- ✅ 249 SNPs modeled as individual graphs
- 🌲 Phylogenetic tree used as the backbone graph for all instances
- 🧬 Binary node features: presence/absence of each SNP
- 📈 Accuracy: 88% | AUC: 0.89 | F1 Score: 0.81 | Sensitivity: 0.76 | Specificity: 0.94
- 🧪 Predictions made on 182 WHO-uncertain mutations
- 🔬 Results suggest convergent evolution and novel resistance candidates

---

## 🗂️ Repository Structure
- `data_leaves_only3/`: Contains data and data dictionary for clinical features.
- `data_leaves_only_uncertainSNPs/`: Contains data and data dictionary for genomic features.
- `Models`: Model training.

  - `gnn_pairedgraph_leaves_only3-edgelength.ipynb`:  
    Training model on phylogenetic edge-length cutoffs generated used during graph pruning, evaluating their impact on classification accuracy and model robustness.

  - `gnn_pairedgraph_leaves_only3-uncertain.ipynb`:  
    Applies the trained GAT model to predict positive selection for SNPs of uncertain functional relevance, producing ranked outputs and candidate lists based on predicted probabilities.

  - `gnn_pairedgraph_leaves_only3-xai.ipynb`:  
    Performs explainability analysis using edge-level attention weights to identify which phylogenetic connections the model relies on most when classifying positively selected variants.

  - `processing_uncertain.ipynb`:  
    Prepares the WHO-uncertain SNP dataset into graph-compatible format, using the same feature construction, pruning, and encoding as the training dataset.