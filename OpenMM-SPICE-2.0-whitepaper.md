# OpenMM SPICE 2.0 whitepaper

The purpose of this document is to collect information about the datasets we intend to include in the OpenMM SPICE 2.0 dataset.

## Dataset metadata

We propose to collect for each dataset the following information (to later be pulled into `README.md` files for each dataset):
* **Dataset Name:**
* **Location:** https://github.com/openmm/spice-dataset/tree/main/water
* **Rationale:**
* **Molecular composition:**
* **Structure generation strategy:**
* **QCFractal dataset type:** 
* **Level(s) of theory used:**
* **Properties computed:**
* **Priority:**
* **Owner:**

## Accepted datasets

### Water clusters

* **Dataset Name:** 300K 1atm bulk water clusters
* **Location:** https://github.com/openmm/spice-dataset/tree/main/water
* **Rationale:** To capture interactions representative of bulk water, we need samples of compact water clusters carved out of snapshots of bulk water at ambient temperature and pressure.
* **Molecular composition:** Water molecules only
* **Structure generation strategy:** This collection contains 1000 conformations for a cluster of 30 water molecules extracted from bulk water simulations at 300 K and 1 atm.
* **QCFractal dataset type:** SinglePointDataset
* **Level(s) of theory used:** `mp2/cc-pv[tq]z + D:ccsd(t)/cc-pvdz` (high level) ; `ωB97M-D3BJ/def2-TZVPPD` (SPICE default) ; `B3LYP-D3BJ/DZVP` (OpenFF default) ; `GFN2-xTB` (pretraining default)
* **Properties computed:** energy, gradient
* **Priority:** High
* **Owner:** Peter Eastman (@peastman)

## Proposed Datasets

