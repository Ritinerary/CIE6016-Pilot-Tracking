# Pilot-Efficient Tracking for Radio-Map-Aided RIS–UAV Links via Uncertainty-Triggered Scheduling

[Read the eight-page report](CIE6016_Final_Report.pdf) · [Edit the manuscript](report.tex) · [References](references.bib)

For group review, open an issue with the page and section number or propose edits on a branch and open a pull request. Keep the compiled PDF in sync with the source when merging.

Figure 2 compares the complete system with the historical B4 configuration (59.1% fewer pilot slots). The matched-count ablation compares two schedules using the same Bayesian tracker (13.5% lower error).

## Build

Download the repository ZIP from Code and import it as a new Overleaf project. Set report.tex as the main document and select pdfLaTeX. For a local build, run pdflatex report, bibtex report, then pdflatex report twice. The eight figure PDFs, bibliography and IEEEtran files are included.

## Evidence map

The separate experiment archive bayes_loc_tradeoff_delivery_2026-12-09(1).zip is unnecessary for typesetting. Paths below are relative to its workspace directory.

- System configuration: project report dated 2026-12-06, system model. The map and channel inputs are inherited. The project description places the surfaces at the ground stations.
- Baseline check: full_a_20261202, historical log dated December 2. Figure 2 (B4) and the burst comparison in Section I: online_bayes_20261206/allocation_summary.csv, 15 dB, pooled route_class=0, capture=0 and 12.
- Remaining records: bayes_loc_tradeoff_20261206. See run_tradeoff_worker.m, CSI_tracking_bayes_loc_RIS.m, probe_filter_dev.m and dev_filter_calibration.csv. Fresh simulation needs the separate One_Road inputs.
- Figure 2 (grid tracker) and Table I: stage1_paired_vs_matched.csv. Table II: pair adaptive and matched_uniform within tradeoff_g*_n*.csv at prior_hops=1, snr_db=15, param=9.2. Check equal pilots, subtract adaptive mmse_error from matched mmse_error and average over noise replicates before counting groups with positive gains. Sensitivity check excludes noise_rep=1. The nine-pilot illustration uses trace_g04.csv at 9.2 m. Figure 4 uses 10.2 m.
- Table III: eff_q1 and eff_q7 at the same setting. Bootstrap trajectory groups within class, preserving paired observations and all replicates, 10000 draws with NumPy seed 20261210.
- Replays and likelihood sensitivity: analyze_and_replay.py, check_snr_lookup.py and summarize_eta_ablation.py. The source package contains the rendered figures, not the simulation inputs or execution environment.
