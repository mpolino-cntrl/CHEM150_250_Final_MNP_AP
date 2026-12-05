# CHEM150_250_Final_MNP_AP
Final Project for Computation Chemistry 150_250

##Breaking the Hydrogen molecule
###Authors: Angel Pluma and Matthew Polino

---

### Research Question
What happens to electronic-structure approximations when a chemical bond breaks?

### Methods
- We calculated the potential energy curves of H2 using four different computational methods:
- Restricted Hartree-Fock(RHF)
- Unresrtricted Hartree-Fock(UHF)
- Second-order Møller–Plesset perturbation theory(MP2)
- Full Configuration Interaction(FCI)
- Unrestricted Density Functional Theory (DFT)

### Software
- Python
- Google Colab
- PySCF
- NumPy
- Matplotlib

### Reproducing the Results
- Open the Jupyter notebook CHM150_250Final_MNP_AP.ipynb
- Install PySCF using !pip install pyscf
- Run all code cells in order
- The notebook will generate the potential energy curves, spin expectation values, natural orbital occupancies, and energy errors relative to FCI

###Main Findings
- RHF performs reasonably well near equilibrium but fails to describe bond dissociation
- UHF improves the dissociation energy through symmetry breaking but introduces spin contamination
- MP2 improves near-equilibrium accuracy but breaks down at large bond distances
- FCI captures both static and dynamic electron correlation with the chosen basis set
