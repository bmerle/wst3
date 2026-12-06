# Deformation Geometry Toolbox for Materials Scientists & Engineers

This repository contains a set of Jupyter notebooks for studying **stress tensors**, **coordinate transformations**, **anisotropic elasticity** and **activation of slip systems** in **cubic single crystals** and **polycrystals**, for teaching materials science and solid mechanics.

It was developed for the WST3 materials science lecture at Kassel University.

Each notebook is designed to be self-contained, combining theoretical explanations with numerical computation and visualization.


## Repository Content

### 1. `stress_tensor_rotation.ipynb`
**Purpose:**  
Compute and visualize how a 3D **stress tensor** transforms when the **coordinate system** is rotated.

**Features:**
- User-defined stress tensor  
- Applies arbitrary rotations around the x, y, and z axes. 
- Computes the new stress tensor using tensor transformation laws
- Visualizes the original and rotated coordinate axes in 3D

**Key Concepts:**
- Passive coordinate transformations
- Rotation matrices and their order effects 

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=stress_tensor_rotation.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/stress_tensor_rotation.ipynb)

---

### 2. `find_principal_stresses.ipynb`
**Purpose:**  
Given a general (non-diagonal) stress tensor, find the **principal stresses and principal directions**.

**Features:**
- Uses eigen-decomposition (`np.linalg.eigh`) to find principal stresses  
- Constructs an orthonormal rotation matrix to diagonalize the tensor
- Prints and interprets direction cosines and principal stress values

**Key Concepts:**
- Eigenvalues ↔ principal stresses
- Eigenvectors ↔ principal directions
- Symmetry and degeneracy of stress tensors (handling repeated eigenvalues)

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=find_principal_stresses.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/find_principal_stresses.ipynb)

---

### 3. `anisotropic_young_modulus.ipynb`

![Young's modulus of copper](images/Youngs_Modulus_Cu.png)

**Purpose:**  
Compute and visualize the **directional dependence of Young’s modulus** for an **anisotropic material** (with cubic or orthotropic symmetry).

**Features:**
- Defines stiffness/compliance matrices for anisotropic materials
- Calculates the effective Young’s modulus for arbitrary directions
- Visualizes the results using 3D polar plots or surface maps

**Key Concepts:**
- Anisotropy and compliance tensor <i>S<sub>ijkl</sub></i>
- Direction-dependent elastic properties
- Material symmetry and mechanical anisotropy

#### Formula

For cubic crystals, the directional Young’s modulus is given by:

<p align="center">
1/<i>E</i>(<b>n</b>) = <i>S</i><sub>11</sub> − 2 (<i>S</i><sub>11</sub> − <i>S</i><sub>12</sub> − ½ <i>S</i><sub>44</sub>) (<i>n</i><sub>1</sub><sup>2</sup><i>n</i><sub>2</sub><sup>2</sup> + <i>n</i><sub>2</sub><sup>2</sup><i>n</i><sub>3</sub><sup>2</sup> + <i>n</i><sub>3</sub><sup>2</sup><i>n</i><sub>1</sub><sup>2</sup>)
</p>

where <b>n</b> = (<i>n</i><sub>1</sub>, <i>n</i><sub>2</sub>, <i>n</i><sub>3</sub>) is the unit vector along the direction considered. The script evaluates this on a uniform grid over the unit sphere and returns <i>E</i> in GPa, provided the compliances <i>S<sub>ij</sub></i> are given in GPa<sup>−1</sup>.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=anisotropic_young_modulus.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/anisotropic_young_modulus.ipynb)

---

### 3b. Standalone Python script `anisotropic-young-modulus_cubic-materials_from_compliance_colored.py`
Alternative to the Jupyter Notebook - faster way to generate figures for multiple materials

Run the script with your compliances (in GPa<sup>−1</sup>), for instance:

```bash
python anisotropic-young-modulus_cubic-materials_from_compliance_colored.py --S11 0.014928 --S12 -0.006259 --S44 0.013280 --material Cu
```

| Argument | Type | Required | Description |
|-----------|------|-----------|--------------|
| `--S11` | float | ✓ | Compliance <i>S</i><sub>11</sub> in GPa<sup>−1</sup> |
| `--S12` | float | ✓ | Compliance <i>S</i><sub>12</sub> in GPa<sup>−1</sup> |
| `--S44` | float | ✓ | Compliance <i>S</i><sub>44</sub> in GPa<sup>−1</sup> |
| `--material` | str | ✗ | Material name (used in plot title & filename) |
| `--samples` | int | ✗ | Angular grid resolution (default: 200) |
| `--cmap` | str | ✗ | Colormap name (default: turbo) |

- Output image will be saved as: {material} - Young's Modulus (GPa).png
- Input <i>S<sub>ij</sub></i> in GPa<sup>−1</sup> → output <i>E</i> in GPa
- Increase `--samples` for smoother surfaces (higher runtime)

---

### 5. `fcc_schmid.ipynb`
**Purpose:**  
Compute the **Schmid factors** for the 12 slip systems in a **face-centered cubic (FCC)** single crystal under uniaxial loading

**Features:**
- User-defined loading direction `[u v w]`  
- Computes Schmid factors for all **{111}⟨110⟩** slip systems  
- Prints a sorted table including <i>φ</i>, <i>λ</i>, their cosines, and the Schmid factor <i>m</i>  
- Produces a 3D visualization of the strongest slip systems

**Key Concepts:**
- FCC slip geometry: 4 {111} planes × 3 in-plane ⟨110⟩ directions = 12 slip systems  
- Schmid’s law: <i>m</i> = cos <i>φ</i> · cos <i>λ</i>

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=fcc_schmid.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/fcc_schmid.ipynb)

---

### 6. `bcc_schmid.ipynb`
**Purpose:**  
Compute the **Schmid factors** for the primary 12 slip systems in a **body-centered cubic (BCC)** single crystal under uniaxial loading
(additional high-temperature slip systems are not considered)

**Features:**
- User-defined loading direction `[u v w]`  
- Computes Schmid factors for all **{110}⟨111⟩** slip systems  
- Prints a sorted table including <i>φ</i>, <i>λ</i>, their cosines, and the Schmid factor <i>m</i>  
- Produces a 3D visualization of the strongest slip systems

**Key Concepts:**
- BCC slip geometry: 6 {110} planes × 2 independent ⟨111⟩ directions = 12 systems  
- Schmid’s law: <i>m</i> = cos <i>φ</i> · cos <i>λ</i>

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=bcc_schmid.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/bcc_schmid.ipynb)

---

### 7. `fcc_taylor_uniaxial.ipynb`

![Taylor Factor for FCC polycrystal with 1000 grains](images/Taylor_Factor_fcc.png)

**Purpose:**  
Compute the **Taylor factor <i>M</i>** for **face-centered cubic (FCC)** crystals under uniaxial loading, for both single crystals and random polycrystals.

**Features:**
- Computes <i>M</i> for a single crystal with user-defined Euler angles in Bunge convention (<i>φ</i><sub>1</sub>, <i>Φ</i>, <i>φ</i><sub>2</sub>), e.g. single crystal with [100] ∥ loading direction
- Solves for slip shear on a minimal set of slip systems via L1 minimization (linear programming)
- Generates many random grain orientations (uniform on SO(3)) to model a random polycrystal
- Computes and plots the distribution of Taylor factors <i>M</i> for the polycrystal

**Key Concepts:**
- FCC slip geometry: 4 {111} planes × 3 in-plane ⟨110⟩ directions = 12 slip systems  
- Taylor factor: <i>M</i> = Σ<sub><i>s</i></sub> |<i>γ<sub>s</sub></i>| / <i>ε</i>

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=fcc_taylor_uniaxial.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/fcc_taylor_uniaxial.ipynb)

---

### 8. `bcc_taylor_uniaxial.ipynb`
**Purpose:**  
Compute the **Taylor factor <i>M</i>** for **body-centered cubic (BCC)** crystals under uniaxial loading, for both single crystals and random polycrystals.

**Features:**
- Generates BCC slip systems from {110}⟨111⟩ (default, room temperature), optionally {112}⟨111⟩ and {123}⟨111⟩ for higher temperatures
- Computes <i>M</i> for a single crystal with user-defined Euler angles in Bunge convention (<i>φ</i><sub>1</sub>, <i>Φ</i>, <i>φ</i><sub>2</sub>), e.g. single crystal with [100] ∥ loading direction
- Solves for slip shear on a minimal set of slip systems via L1 minimization (linear programming)
- Generates many random grain orientations (uniform on SO(3)) to model a random polycrystal
- Computes and plots the distribution of Taylor factors <i>M</i> for the polycrystal

**Key Concepts:**
- BCC slip geometry: 6 {110} planes × 2 independent ⟨111⟩ directions = 12 systems at room temperature (48 at elevated temperatures)
- Taylor factor: <i>M</i> = Σ<sub><i>s</i></sub> |<i>γ<sub>s</sub></i>| / <i>ε</i>

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=bcc_taylor_uniaxial.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/bcc_taylor_uniaxial.ipynb)

## Requirements

- Python 3.9+
- NumPy
- Matplotlib 3.7+

## Author

- B. Merle, Chair of Mechanical Behavior of Materials, Kassel University, 2025-2026
- GNU General Public License v3.0

## Run the notebooks online

| Binder | Google Colab | Notebook |
|:---:|:---:|---|
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3) | Repository overview |
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=anisotropic_young_modulus.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/anisotropic_young_modulus.ipynb) | Anisotropic Young's modulus calculation |
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=stress_tensor_rotation.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/stress_tensor_rotation.ipynb) | Rotate stress tensor |
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=find_principal_stresses.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/find_principal_stresses.ipynb) | Find principal stresses from tensor |
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=fcc_schmid.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/fcc_schmid.ipynb) | Calculate Schmid factors from uniaxially loaded fcc crystal |
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=bcc_schmid.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/bcc_schmid.ipynb) | Calculate Schmid factors from uniaxially loaded bcc crystal |
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=fcc_taylor_uniaxial.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/fcc_taylor_uniaxial.ipynb) | Calculate Taylor factor from uniaxially loaded fcc polycrystal |
| [![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/bmerle/wst3/main?filepath=bcc_taylor_uniaxial.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bmerle/wst3/blob/main/bcc_taylor_uniaxial.ipynb) | Calculate Taylor factor from uniaxially loaded bcc polycrystal |

*Use Ctrl+click (Cmd+click on Mac) a badge to open it in a new tab.*
