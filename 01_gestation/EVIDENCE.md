# Published study evidence: gestation and mammalian lifespan

Source: [bioRxiv version 1, DOI 10.64898/2026.12.22.776006](https://doi.org/10.64898/2026.12.22.776006). Zilong Wu and Senyan Zhang. The following values are transcribed from the corresponding manuscript sections; not re-estimated for this index.

## LON-GEST-001 — Section 2

Gestation adds predictive information for mammalian maximum lifespan beyond adult mass.

Population: Eutherian mammals. Source: AnAge release 15.

gestation_log_log_slope = 0.194, ci_low = 0.103, ci_high = 0.285, predicted_increase_pct_per_doubling = 14, mass_only_mae_log10 = 0.1736, mass_gestation_mae_log10 = 0.1467.

Maximum recorded lifespan is species-level; not a causal estimate.

## LON-DEV-002 — Section 8.1

Total developmental duration and prenatal fraction predict maximum lifespan comparably to gestation and age at maturity.

Population: Eutherian mammals. Source: AnAge release 15.

mass_gestation_maturity_mae_log10 = 0.1364, mass_D_F_mae_log10 = 0.1361, D_slope = 0.305, F_slope = 0.129, mass_slope = 0.094, intercept = 0.172.

D/F and gestation/maturity are related parameterizations; neither is proof of mechanism.

## LON-RES-003 — Section 3

Guinea pigs and naked mole-rats have similar gestation but different lifespan; the naked mole-rat remains underpredicted.

Population: Two rodents; Rodentia held out. Source: AnAge release 15.

guinea_pig_gestation_days = 68, naked_mole_rat_gestation_days = 70, guinea_pig_lifespan_years = 12, naked_mole_rat_lifespan_years = 31, naked_mole_rat_prediction_years = 9.8.

Two species are a motivating contrast, not independent validation.

## LON-DEV-004 — Section 5.2, Table 3

Adding prenatal fraction improves held-out prediction of birth mass and eye-opening time; almost no improvement for weaning mass.

Population: 225 birth/weaning-mass species; 218 eye-opening species. Source: AnAge release 15, PanTHERIA.

birth_mass_mae_before = 0.2324, birth_mass_mae_after = 0.1553, weaning_mass_mae_before = 0.2143, weaning_mass_mae_after = 0.2142, eye_opening_n = 218, eye_opening_mae_before = 0.4591, eye_opening_mae_after = 0.3239.

Eye opening after birth is mechanically affected by timing of birth; sample reuse.

## LON-CELL-005 — Section 5.1

Segmentation-clock period tracks timing of organogenesis in a small matched species set.

Population: Species with organogenesis data. Source: Lázaro et al., reference 12 of preprint.

linear_r_squared = 0.985.

Oscillator measures are not independent; small sample.

## LON-MUT-006 — Section 6.1

Developmental duration is negatively associated with annual somatic mutation rate before adjustment for lifespan.

Population: Exact species matches. Source: Cagan et al., reference 10 of preprint.

D_slope = -0.947, ci_low = -1.385, ci_high = -0.509, slope_adjusted_for_lifespan = -0.151, adjusted_ci_low = -0.729, adjusted_ci_high = 0.426.

Not independent of lifespan; phylogenetic sensitivity.

## LON-PROT-007 — Section 6.2

Longer developmental duration is associated with slower fibroblast protein degradation.

Population: Seven species with 671 common gene names. Source: Swovick et al., reference 11 of preprint.

common_gene_names = 671, D_slope = -0.159, ci_low = -0.294, ci_high = -0.025.

Shared gene names are not verified one-to-one orthology; seven species.

## LON-MORT-008 — Section 7.2

Developmental duration is positively associated with age-dependent mortality doubling time in wild mammals.

Population: 46 species, 62 female populations, 21 families. Source: Lemaître et al., supplementary dataset S3.

populations = 62, families = 21, D_slope_mass_F = 0.972, ci_low = 0.554, ci_high = 1.389, doubling_D_fold_H = 1.98, mass_A_mae = 0.1763, mass_D_mae = 0.1769.

Age at maturity performs comparably; life-table uncertainty not propagated.

## LON-ALLOC-009 — Section 7.2

The paired mortality analysis does not establish different associations of prenatal fraction with median death age and mortality doubling time.

Population: Same 46 wild species. Source: Lemaître et al., supplementary dataset S3.

F_slope_S = 0.33, F_slope_H = -0.017, F_slope_log_ratio = 0.348, ci_low = -0.082, ci_high = 0.778.

Cannot infer equal effects or a causal route.
