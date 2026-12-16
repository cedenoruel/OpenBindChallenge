# OpenBind Blind Challenge 1
Team name: `nova`
## Summary

**Pooled-consensus pose selection** over several co-folding model families.

## Prediction tools (the candidate pool)

| Family | Description |
|---|---|
| OB0  | OpenFold3-based OpenBind model (OB0), plain | 
| Templated OB0  | OB0 with the protein structure given as a template | 
| Protenix v2  | Plain Protenix v2 co-folding | 
| Fine-tuned Protenix v2  | Protenix v2 with the trunk frozen, fine-tuned for 300 steps on public protein-ligand complexes |
| Protenix v1  | Plain Protenix v1.0.0 co-folding | 
| Forward SoupFold  | SoupFold: fine-tuned Protenix anchor with the OpenDDE v2 trunk representation blended in |
| Reverse SoupFold  | SoupFold with an OpenDDE v2 anchor and a Protenix-based peer | 

SoupFold blends the pair representations of two co-folding models (`z' = (anchor + sum of mapped peers) / (1 + P)`) and feeds the result to the anchor's diffusion head. The linear maps between model representations were fitted without labels on the 400 blind complexes themselves.

## Selection strategy

1. **Base pose:** start from an earlier, already stereo-checked consensus pick, built mostly from the fine-tuned Protenix v2 samples.
2. **Candidate filter:** a sample is eligible only if the ligand sits in the pocket (centre within 10 Å of the catalytic serine), its stereochemistry matches the input SMILES (checked from the 3D coordinates), and it passes PoseBusters.
3. **Score:** `0.5 * literature support + 0.5 * pooled mass`.
   - Literature support: the fraction of known-ligand donors (PDB structures of related ligands in the same pocket, with at least half the heavy atoms in common) whose placement the sample matches within 1.5 Å RMSD.
   - Pooled mass: the share of samples within 1.5 Å of it, averaged over families so no family dominates.
4. **Swap rule:** replace the base pose with the best-scoring candidate when its score is at least 0.02 higher. A few extra swaps are allowed for the soup families when the score is within 0.02 of the base and the literature donors favor the new pose.
5. **Safety checks:** every swap goes through PoseBusters with the internal-energy ratio limit set to 7.0, computed on the heavy-atom ligand. If a swap fails, the base pose is kept. The final zip is checked for stereochemistry and with the official validator.
