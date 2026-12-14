# Data from MD simulations of mixed DMPC/DMPG/cholesterol simulations

This is the repository for our study *"Ordered and Splayed Phospholipids Favor Different Sides of Cholesterol in Rippled and Planar Bilayers"* by Heinonen, Davies, Koivuniemi, Bunker, Karttunen. 

The study uses MD simulations of 1:9 DMPG:DMPC bilayers containing 0, 4, 11, 20, 25, 33 and 50 mol% cholesterol (4096 lipids and about 5.15 µs per system) at 297 K, near the experimental main transition of the cholesterol-free mixture. It examines how increasing cholesterol takes the bilayer from rippled to planar and how individual phospholipids arrange around the sterol. 

![Motifs around cholesterol](./img/motifs.png)

Phospholipid conformations are classified by unsupervised clustering: three-body (g<sub>3</sub>) distributions are compared by structural similarity (SSIM), embedded with t-SNE and clustered with HDBSCAN, giving five motifs (L<sub>o</sub>, L<sub>d</sub>, L<sub>o,s</sub>, L<sub>d,s</sub> and L<sub>d,c</sub>). The bilayers are rippled at 0–20 mol% cholesterol, nearly planar at 25 mol% and planar at 33 and 50 mol%, and cholesterol is enriched in the thick regions of the rippled bilayers. Around the sterol, ordered (L<sub>o</sub>) lipids are most often found at its smooth α face and splayed (L<sub>d,s</sub>) lipids at its B,D edge (at 11–50 mol%), while constrained disordered (L<sub>d,c</sub>) lipids show no conserved preference.

Trajectory data will be available upon acceptance of the manuscript.

- **Preprint:**
- **Movies**
    - [Movie 1](./movies/Ld_splayed-CHOL_interaction.mp4)
    - [Movie 2](./movies/Ldc-CHOL_interaction.mp4)
    - [Movie 3:](./movies/Lo-CHOL_interactin.mp4)

**See also:** 

- The ML-based classification methods was introduced in [Elucidating Lipid Conformations in the Ripple Phase: Machine Learning Reveals Four Lipid Populations.](https://doi.org/10.1016/j.bpj.2022.11.024.) Davies, Matthew; Reyes-Figueroa, A. D.; Gurtovenko, Andrey A.; Frankel, Daniel; Karttunen, Mikko.
Biophys. J. 122, P442-450 (2023).

- The ML method has also been applied to different lipids: [Combination of molecular dynamics simulations and machine learning reveals structural characteristics of stereochemistry-specific interdigitation of synthetic monomycoloyl glycerol analogs.](https://doi.org/10.1021/acs.jcim.5c00615) Heinonen, Suvi; Koivuniemi, Artturi; Davies, Matt; Karttunen, Mikko; Foged, Camilla; Bunker, Alex. Journal of Chemical Information and Modeling 65, 7605-7618 (2025).
