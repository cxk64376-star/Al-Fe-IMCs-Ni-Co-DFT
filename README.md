# Research data and calculation inputs

**Bulk mechanical response and interfacial adhesion of θ-Al₁₃Fe₄ and η-Al₅Fe₂ with Ni and Co on Fe sites: A first-principles study**

This archive supports the comparison of Fe-site substitution in two bulk intermetallic compounds and at their respective interfaces with Al and Fe. Throughout this guide, **θ** denotes Al₁₃Fe₄ and **η** denotes Al₅Fe₂.

[Downloading the data](#downloading-the-data) · [Directory guide](#directory-guide) · [Main figures](#main-figures) · [Tables and supplementary material](#tables-and-supplementary-material) · [Model key](#model-key) · [Verification examples](#verification-examples) · [License](LICENSE)

Use the [main figure index](#main-figures) to locate the data for Figs. 1–10. The [plotting workbook](figure_data/data.xlsx) contains the numerical series for Figs. 3, 4 and 9. All links are relative to the archive root.

## Downloading the data

For Figs. 3, 4 and 9, open the [plotting workbook](figure_data/data.xlsx) directly. The tables, structures, DOS spectra and COHP results can also be downloaded individually from the links below.

[Git LFS](https://git-lfs.com/) stores the 21 charge-density difference grids for Figs. 7 and 10 and two additional `CHGCAR` files. The full set is approximately 6.94 GiB. If a downloaded file begins with `version https://git-lfs.github.com/spec/v1`, it is a pointer to the data.

To retrieve a single grid, install Git LFS and run the following commands in Git Bash or a compatible shell. This example selects the θ model with nine Ni and three Co atoms in Fig. 7(a).

```bash
git lfs install
GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1 https://github.com/cxk64376-star/Al-Fe-IMCs-Ni-Co-DFT.git
cd Al-Fe-IMCs-Ni-Co-DFT
git lfs pull --include="electronic_structure/chg/Al13Fe4/CHGDIFF_3co9ni.vasp"
```

For a different grid, replace the path in the last command. To retrieve all 23 large files from an existing clone, run `git lfs pull` at the repository root.

## Directory guide

| Directory | Manuscript sections | Figures and tables | Contents |
| --- | --- | --- | --- |
| [structure/](structure/) | 2.1, 3.1, 3.2 | Figs. 1(a,b), 2 and 5 (initial structures), Tables 1 and S1 | Parent and substituted bulk supercells before and after relaxation |
| [formation_energy/](formation_energy/) | 2.2, 3.1 | Table 2 | Supercell energies and formation energies per atom |
| [elastic_properties/](elastic_properties/) | 2.2, 3.2 | Fig. 3, Table S3 | Selected elastic constants, moduli, Poisson’s ratio and B/G in [data.docx](elastic_properties/data.docx) |
| [tensile_properties/](tensile_properties/) | 2.2, 3.2 | Figs. 4 and 5 | Axial stress–strain data and selected atomic configurations under tension |
| [electronic_structure/](electronic_structure/) | 2.2, 2.3, 3.3, 3.4 | Figs. 6–8 and 10, Fig. S1, Table S4 | [Densities of states](electronic_structure/dos/), [charge-density differences](electronic_structure/chg/) and [bonding spectra and integrals](electronic_structure/cohp/) |
| [interface_properties/](interface_properties/) | 2.3, 3.4 | Figs. 1(c,d), 9 and 10, Fig. S1, Table S2 | Interface structures, joined and separated slab energies, bulk references and energies per unit area |
| [calculation_inputs/](calculation_inputs/) | 2.2–2.4 | Figs. 1–10, Fig. S1, Tables 2, S3 and S4 (methods) | VASP input examples and a LOBSTER projection example |
| [figure_data/](figure_data/) | 3.2, 3.4 | Figs. 3, 4 and 9 | Worksheets `Figure3`, `Figure4` and `Figure9` |

## Main figures

### Structures and mechanical response

| Panel | Source | Reading guide |
| --- | --- | --- |
| Fig. 1(a,b) | [θ parent](structure/Al13Fe4/Al13Fe4/) · [η parent](structure/Al5Fe2/Al5Fe2/) | Inspect the Henley cluster in θ and the pentagonal framework and Al channels in η. |
| Fig. 1(c,d) | [θ/Al](interface_properties/structures/al13fe4/) · [η/Fe](interface_properties/structures/al5fe2/) | Compare `POSCAR-pure` and `CONTCAR-pure` for the initial and relaxed interface geometries. |
| Fig. 2(a–c) | [θ models](structure/Al13Fe4/) · [η models](structure/Al5Fe2/) | Compare `POSCAR_beforerelax` with `POSCAR_relaxed` within one composition. Panels (a,b) show the parent compounds and (c) shows a mixed Ni/Co η model. |
| Fig. 3(a,c) | [Elastic data](elastic_properties/data.docx) · [Figure3](figure_data/data.xlsx) | For each composition in Table S3, calculate Poisson’s ratio ν = (3B − 2G) / [2(3B + G)] and B/G. Columns B and C contain these indicators. |
| Fig. 3(b,d) | [Figure3](figure_data/data.xlsx) | Columns A and D give the composition and estimated Vickers hardness in GPa. For all four panels, rows 4–9 cover θ and rows 11–16 cover η. |
| Fig. 4(a,b) | [Tensile data](tensile_properties/data.xlsx) · [Figure4](figure_data/data.xlsx) | In `Sheet1`, use `B4:H25` for θ and `B29:H47` for η, including headers. The corresponding plotting ranges are `B3:H24` and `B28:H46`. Column B is strain and columns C–H are axial stresses in GPa. |
| Fig. 4(c,d) | [Figure4](figure_data/data.xlsx) | `K12:L17` and `K32:L37` hold the θ and η peak summaries. K gives stress in GPa and L gives fractional strain. Models 1–6 follow the order of the curves in panels (a,b). |
| Fig. 5 | [Fe-centered](tensile_properties/henley-cluster/Fe/) · [Ni-centered](tensile_properties/henley-cluster/Ni/) · [Co-centered](tensile_properties/henley-cluster/Co/) | The rows show Henley clusters in 102-atom θ supercells. From top to bottom, the relaxed starting structures are [Al₁₃Fe₄](structure/Al13Fe4/Al13Fe4/POSCAR_relaxed), [Al₁₃Fe₂Ni₂](structure/Al13Fe4/Al13Fe2Ni2/POSCAR_relaxed) and [Al₁₃Fe₂Co₂](structure/Al13Fe4/Al13Fe2Co2/POSCAR_relaxed). |

The loading axis is normal to the parent (001) plane. Multiply fractional strains by 100 for the percent scale in Fig. 4. Use only populated cells when locating the maximum of each stress series.

Each [Henley cluster directory](tensile_properties/henley-cluster/) contains three configurations. The files `CONTCAR-0.05`, `CONTCAR-0.1` and `CONTCAR-0.15` correspond to 5%, 10% and 15% tensile strain, respectively. To compare the right-hand column of Fig. 5 at 15% strain, open the [Fe](tensile_properties/henley-cluster/Fe/CONTCAR-0.15), [Ni](tensile_properties/henley-cluster/Ni/CONTCAR-0.15) and [Co](tensile_properties/henley-cluster/Co/CONTCAR-0.15) configurations.

### Electronic structure and interfaces

The [electronic structure data](electronic_structure/) are organized by analysis. Use the [model key](#model-key) to match each bulk composition across the three directories.

| Directory | Data in the archive | Manuscript figures and tables |
| --- | --- | --- |
| [dos/](electronic_structure/dos/) | Total and projected densities of states for 12 bulk models and orbital projections for 12 interface configurations | Fig. 6 and Fig. S1 |
| [chg/](electronic_structure/chg/) | Charge-density difference grids for 12 bulk models and 9 interface configurations | Fig. 7 and Fig. 10 |
| [cohp/](electronic_structure/cohp/) | Energy-resolved COHP spectra and integrated bond lists for 12 bulk models | Fig. 8 and Table S4 |

| Panel | Source | Reading guide |
| --- | --- | --- |
| Fig. 6(a,b) | [θ DOS](electronic_structure/dos/Al13Fe4/) · [η DOS](electronic_structure/dos/Al5Fe2/) | `TDOS*.dat` contains the total density of states. In `PDOS_*.dat`, use the energy column and the orbital header to select Al p and transition-metal d states. The figure reports total DOS per atom and projected DOS per contributing atom. |
| Fig. 7(a,b) | [θ grids](electronic_structure/chg/Al13Fe4/) · [η grids](electronic_structure/chg/Al5Fe2/) | `CHGDIFF*.vasp` contains the bulk charge-density difference defined in Eq. (2). The reference is the sum of the elemental subsystems at the same atomic positions. |
| Fig. 8(a,b) | [θ COHP](electronic_structure/cohp/Al13Fe4/) · [η COHP](electronic_structure/cohp/Al5Fe2/) | Select Al–Fe, Al–Co or Al–Ni by the atom labels in `COHPCAR*.lobster`. Plot −COHP against energy. Positive values denote bonding and negative values denote antibonding. |
| Fig. 9(a) | [θ/Al energies](interface_properties/interfacial_energy%20and%20work_of_adhesion/data.xlsx) · [Figure9](figure_data/data.xlsx) | Match `Sheet1!A5:I10` to `Figure9!A14:C19`. |
| Fig. 9(b) | [η/Fe energies](interface_properties/interfacial_energy%20and%20work_of_adhesion/data.xlsx) · [Figure9](figure_data/data.xlsx) | Match `Sheet1!A16:I21` to `Figure9!A5:C10`. |
| Fig. 10(a,b) | [θ/Al grids](electronic_structure/chg/interface/Al13Fe4-Al/) · [η/Fe grids](electronic_structure/chg/interface/Al5Fe2-Fe/) | From left to right, select the pristine, 1Ni and 1Co grids. Eq. (6) uses the two separated slabs at the atomic positions of the joined interface. |

In Figs. 6, 8 and S1, the Fermi level defines zero energy. In Figs. 7 and 10, blue indicates electron accumulation and red indicates depletion.

## Tables and supplementary material

| Item | Source | Reading guide |
| --- | --- | --- |
| Table 1 | [θ structures](structure/Al13Fe4/) · [η structures](structure/Al5Fe2/) | Check the species names and counts on lines 6 and 7 of each POSCAR against the [model key](#model-key). |
| Table 2 | [Formation energies](formation_energy/data.xlsx) | In `Sheet1`, read `B5:G7` for θ and `B11:G13` for η. Each block lists compositions, total energies in eV per supercell and formation energies in eV per atom, in that order. |
| Fig. S1(a) | [θ/Al projections](electronic_structure/dos/Interface/Al13Fe4-Al/) | Select Al 3p on the Al side and Fe, Co or Ni 3d on the θ side. The column header identifies the projected sites. |
| Fig. S1(b) | [η/Fe projections](electronic_structure/dos/Interface/Al5Fe2-Fe/) | Select Fe 3d on the Fe side and Al 3p, Ni 3d or Co 3d on the η side. |
| Table S1 | [θ parent](structure/Al13Fe4/Al13Fe4/) · [η parent](structure/Al5Fe2/Al5Fe2/) | Table S1 gives the crystallographic references and site occupancies. The initial POSCARs give the explicit supercells used in Section 2.1. |
| Table S2 | [Interface structures](interface_properties/structures/) | Compare the in-plane cell vectors with the lattice dimensions and mismatch of the constituent slabs in Table S2. |
| Table S3(a,b) | [Elastic data](elastic_properties/data.docx) | The first and second blocks list θ and η, respectively. Read C₁₁, C₁₂, C₄₄, bulk modulus B, Young’s modulus E and shear modulus G in GPa. |
| Table S4(a,b) | [θ bond lists](electronic_structure/cohp/Al13Fe4/) · [η bond lists](electronic_structure/cohp/Al5Fe2/) | Read the atom pairs and integrated values at the Fermi level from `ICOHPLIST*`. Calculate mean −ICOHP in eV/bond for each bond type. For the overall mean, pool the selected bonds so that each bond carries equal weight. |

## Model key

**Bulk models.** The θ parent contains 78 Al and 24 Fe atoms. The η parent contains 80 Al and 32 Fe atoms. Substitution replaces half the Fe sites, giving 12 solute atoms in θ and 16 in η. In Table 1, *r* = N(Ni) / [N(Ni) + N(Co)]. The links below open the structure, density of states (DOS) and crystal orbital Hamilton population (COHP) directories for each composition.

| Substitution | *r* | Structures | θ DOS | θ COHP | η DOS | η COHP |
| --- | --- | --- | --- | --- | --- | --- |
| Parent | — | [θ](structure/Al13Fe4/Al13Fe4/) · [η](structure/Al5Fe2/Al5Fe2/) | [24fe](electronic_structure/dos/Al13Fe4/24fe/) | [24fe](electronic_structure/cohp/Al13Fe4/24fe/) | [32fe](electronic_structure/dos/Al5Fe2/32fe/) | [32fe](electronic_structure/cohp/Al5Fe2/32fe/0/) |
| Co only | 0 | [θ](structure/Al13Fe4/Al13Fe2Co2/) · [η](structure/Al5Fe2/Al5FeCo/) | [12fe12co](electronic_structure/dos/Al13Fe4/12fe12co/) | [12fe12co](electronic_structure/cohp/Al13Fe4/12fe12co/) | [16fe16co](electronic_structure/dos/Al5Fe2/16fe16co/) | [16fe16co](electronic_structure/cohp/Al5Fe2/16fe16co/) |
| 3 Co to 1 Ni | 0.25 | [θ](structure/Al13Fe4/Al13Fe2%28Ni0.25Co0.75%292/) · [η](structure/Al5Fe2/Al5Fe%28Ni0.25Co0.75%29/) | [3ni9co](electronic_structure/dos/Al13Fe4/3ni9co/) | [9co3ni](electronic_structure/cohp/Al13Fe4/9co3ni/) | [12co4ni](electronic_structure/dos/Al5Fe2/12co4ni/) | [12co4ni](electronic_structure/cohp/Al5Fe2/12co4ni/) |
| 1 Co to 1 Ni | 0.50 | [θ](structure/Al13Fe4/Al13Fe2%28Ni0.5Co0.5%292/) · [η](structure/Al5Fe2/Al5Fe%28Ni0.5Co0.5%29/) | [6ni6co](electronic_structure/dos/Al13Fe4/6ni6co/) | [6co6ni](electronic_structure/cohp/Al13Fe4/6co6ni/) | [8co8ni](electronic_structure/dos/Al5Fe2/8co8ni/) | [8co8ni](electronic_structure/cohp/Al5Fe2/8co8ni/) |
| 1 Co to 3 Ni | 0.75 | [θ](structure/Al13Fe4/Al13Fe2%28Ni0.75Co0.25%292/) · [η](structure/Al5Fe2/Al5Fe%28Ni0.75Co0.25%29/) | [9ni3co](electronic_structure/dos/Al13Fe4/9ni3co/) | [3co9ni](electronic_structure/cohp/Al13Fe4/3co9ni/) | [4co12ni](electronic_structure/dos/Al5Fe2/4co12ni/) | [4co12ni](electronic_structure/cohp/Al5Fe2/4co12ni/) |
| Ni only | 1 | [θ](structure/Al13Fe4/Al13Fe2Ni2/) · [η](structure/Al5Fe2/Al5FeNi/) | [12fe12ni](electronic_structure/dos/Al13Fe4/12fe12ni/) | [12fe12ni](electronic_structure/cohp/Al13Fe4/12fe12ni/) | [16fe16ni](electronic_structure/dos/Al5Fe2/16fe16ni/) | [16fe16ni](electronic_structure/cohp/Al5Fe2/16fe16ni/) |

The numbers in the electronic-structure paths are atom counts. For example, the θ cell with nine Ni and three Co atoms appears as `9ni3co` in DOS, `3co9ni` in COHP and [CHGDIFF_3co9ni.vasp](electronic_structure/chg/Al13Fe4/CHGDIFF_3co9ni.vasp) in the charge-density data. For the η parent, the [integrated bond list](electronic_structure/cohp/Al5Fe2/32fe/0/ICOHPLIST.txt) is in the `32fe/0/` subdirectory.

**Interface models.** The suffixes `pure`, `1ni`, `2ni`, `1co`, `2co` and `nico` identify the pristine model and the five near-interface substitutions in each family. The `nico` model contains one Ni and one Co. All substitutions are on Fe sites in the intermetallic phase. Use `POSCAR-*` for initial geometries and `CONTCAR-*` for relaxed geometries. The projected spectra are under `dos/Interface/` and the charge-density grids under `chg/interface/`.

## Verification examples

1. **Table 2, mixing energy.** Within one host at fixed Fe content, compute ΔE<sub>mix</sub>(*r*) = E<sub>f</sub>(*r*) − [(1 − *r*)E<sub>f</sub>(Co) + *r*E<sub>f</sub>(Ni)]. For θ at *r* = 0.5, `Sheet1!E7` minus the mean of `C7` and `G7` gives −0.00305 eV/atom.
2. **Fig. 4(a,c), parent θ.** In the [tensile workbook](tensile_properties/data.xlsx), the largest value in `Sheet1!C5:C25` is 13.4383 GPa at `C17`. The paired strain in `B17` is 0.12, or 12%. Compare with `Figure4!K12:L12`.
3. **Fig. 9(b), η/Fe with two Co atoms.** In the [interface workbook](interface_properties/interfacial_energy%20and%20work_of_adhesion/data.xlsx), row 20 contains the joined energy in B, separated slab energies in C and D, and bulk reference energies in G and H. Column I gives the interfacial energy γ from Eq. (4). Column E gives the work of adhesion from Eq. (5). These appear in `Figure9!B9:C9` as 2.8895 and 3.3584 J/m², respectively. For energies in eV and the in-plane area A in Å², calculate the work of adhesion as `16.021766 × (C20 + D20 − B20) / A`. Obtain A from the magnitude of the cross product of the first two scaled lattice vectors in [CONTCAR-2co](interface_properties/structures/al5fe2/CONTCAR-2co).

## Calculation inputs and access

The [input directory](calculation_inputs/) contains VASP input examples for [relaxation](calculation_inputs/INCAR_relax), [self-consistent calculations](calculation_inputs/INCAR_scf), [elasticity](calculation_inputs/INCAR_elastic), [tension](calculation_inputs/INCAR_tensile) and [DOS](calculation_inputs/INCAR_dos). The [LOBSTER input](calculation_inputs/lobsterin) specifies the projection basis and the Al–Fe pair selection for COHP analysis. Sections 2.1–2.4 describe model construction and calculation settings.

The [LICENSE](LICENSE) permits confidential editorial review and verification by authorized recipients. Obtain third-party software and PAW datasets separately under the applicable licenses.
The [LICENSE](LICENSE) permits confidential editorial review and verification by authorized recipients. Obtain third-party software and PAW datasets separately under the applicable licenses.
