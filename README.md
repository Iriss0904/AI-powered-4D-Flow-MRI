## Project Overview
    This capstone project aims to develop an AI-powered pipeline for pressure estimation from 4D Flow MRI data. The goal is to reconstruct a physics-consistent, high-fidelity velocity field from noisy and low-resolution MRI measurements using physics-informed neural networks (PINNs), and subsequently estimate pressure or pressure drop using robust velocity-to-pressure reconstruction methods.

    The project integrates clinical 4D Flow MRI data, physics-based modeling, and machine learning techniques.

## Pipeline
4D Flow MRI Acquisition
→ Velocity Reconstruction & Preprocessing
→ Physics-Informed Velocity Refinement (PINN)
→ Pressure / Pressure Drop Estimation (ODI / vWERP)
→ Evaluation & Visualization

## Project Roadmap
### Phase 1: Data Understanding & Preprocessing
- Understand 4D Flow MRI data format (magnitude, phase, velocity encoding)
- Implement basic preprocessing and masking
- Reproduce baseline velocity fields

### Phase 2: Physics-Informed Velocity Refinement
- Implement PINN framework for spatiotemporal velocity representation
- Enforce Navier–Stokes and incompressibility constraints
- Evaluate velocity smoothness and physical consistency

### Phase 3: Pressure Reconstruction
- Compute pressure gradients from refined velocity fields
- Implement PIV-based omnidirectional integration (ODI / OMI)
- (Optional) Compare with vWERP-based pressure estimation

### Phase 4: Evaluation & Validation
- Compare pressure estimates before and after PINN refinement
- Analyze sensitivity to noise and spatial/temporal resolution
- Visualize velocity and pressure fields

### Phase 5: Documentation & Final Presentation
- Summarize findings and limitations
- Prepare final report and presentation



