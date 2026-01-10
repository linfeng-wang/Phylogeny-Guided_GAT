# Decoding Positive Selection in Mycobacterium tuberculosis with Graph Attention Networks

This repository contains the full codebase and data pipeline for detecting positively selected mutations in *Mycobacterium tuberculosis* using phylogeny-guided Graph Attention Networks (GAT). The method leverages phylogenetic trees and SNP presence patterns to identify adaptive mutations under selection, especially those potentially linked to drug resistance.

---

## 🔍 Project Summary

Positive selection is a driving force behind the evolution of drug resistance in *M. tuberculosis*. While conventional phylogenetic methods provide insights into evolutionary history, they are limited in automated detection of adaptive variants. Here, we model the evolutionary structure of pathogen lineages as graphs and apply GATs to learn topologically-informed representations that can distinguish positively selected mutations from neutral ones.

- 🌲 Phylogenetic tree used as the backbone graph for all instances
- 🧬 Binary node features: presence/absence of each SNP
- 🧪 Predictions made on 182 WHO-uncertain mutations
- 🔬 Results suggest convergent evolution and novel resistance candidates

---

## 🗂️ Repository Structure
- `data_leaves_only3-1k/`: Contains data for  training set
- `data_leaves_only_uncertainSNPs/`: Contains data for unlabelled data 
- `data_leaves_only_test/`: Contains data for  test sets
- `Models`: Model training.

  - `gnn_pairedgraph_leaves_only3-edgelength.ipynb`:  
    Training model on phylogenetic edge-length cutoffs generated used during graph pruning and reducing edge length into number of internal nodes between leaf pairs. (Main training script)

  - `gnn_pairedgraph_leaves_only3-uncertain.ipynb`:  
    Applies the trained GAT model to predict positive selection for SNPs of uncertain functional relevance, producing ranked outputs and candidate lists based on predicted probabilities. (Application of model on WHO unlabelled data)

  - `gnn_pairedgraph_leaves_only3-xai.ipynb`:  
    Performs explainability analysis using edge-level attention weights to identify which phylogenetic connections the model relies on most when classifying positively selected variants. (XAI)

  - `processing_uncertain.ipynb`:  
    Prepares the WHO-uncertain SNP dataset into graph-compatible format, using the same feature construction, pruning, and encoding as the training dataset.

## Reference:
Wang, L., Campino, S., Clark, T.G. and Phelan, J.E. (2025a). A multi-stage machine learning framework for stepwise prediction of tuberculosis treatment outcomes: Integrating gradient boosted decision trees and feature-level analysis for clinical decision support. Research Square, (Preprint). doi:https://doi.org/10.21203/rs.3.rs-7558046/v1.
