# GNN-Prop: Molecular Property Prediction via Message-Passing

A Graph Neural Network (GNN) built from scratch using PyTorch Geometric to predict 
chemical solubility (ESOL). This project demonstrates the intersection of 
Computational Chemistry and Deep Learning.

## Technical Highlights
- **Architecture**: Implemented a 3-layer Graph Convolutional Network (GCN).
- **Custom Featurization**: Engineered node features using RDKit, including Atomic Number, Degree, and Aromaticity.
- **Optimization**: Diagnosed and resolved a vanishing gradient/convergence issue by implementing Feature Scaling and Leaky ReLU activations.
- **Science Application**: Applicable to high-throughput screening in drug discovery and materials science.

## Performance
- Initial MSE Loss: 15.6 (Stuck/Non-convergent)
- Optimized MSE Loss: 2.55
- Predicted Caffeine Solubility: -3.78 Log mol/L
