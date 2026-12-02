---
name: shuttle-signoff
description: End-to-end 10-gate sign-off execution, telemetry verification, and Pattern B bundle packaging for OpenSUSI Aggregation Site submission.
tool: shuttle-signoff
tool_version: "1.0"
---

# Shuttle Sign-Off & Pattern B Bundle Submission Skill

## Full End-to-End Command
```bash
bash flow/run_all.sh
```

This executes in order:
1. `flow/synth.sh` — `validate.py --stage pre` → RTL Sim → Yosys Synth → Gate-Level Sim
2. `flow/floorplan.sh` — TR-1um 11-row placement, 4 `TAP2` columns, `FILL3`/`FILL2` decap fill (`FILL1=0`)
3. `flow/place_route.sh` — OpenROAD GRT → Guide Expansion → DRT (`0` DRC) → Full-Chip GDSII + LVS SPICE
4. `flow/signoff.sh` — Precheck → KLayout DRC → Strict LVS → MDP & IP62 DRC → OpenSTA → `output/reports/summary.json`
5. `scripts/validate.py --stage post` + `scripts/package.py` — Generates `output/package/<top_cell>_mpw_bundle.tar.gz`, `output/package/submission.json`, `output/package/manifest.json`, and `output/package/SHA256SUMS.txt`

## Mandatory Exit Criteria (Pattern B Bundle Ready)
Inspect `output/reports/summary.json` and `output/package/submission.json`:
- `"overall_status": "PASS"`
- All 10 gates `"PASS"`: `rtl_sim`, `synth`, `gl_sim`, `floorplan`, `route`, `precheck`, `drc`, `lvs`, `mdp_ip62`, `sta`
- `openroad_drc == 0`, `klayout_drc_errors == 0`, `lvs_match == true`, `ip62_drc_errors == 0`
- `sta_wns_ns >= 0.0`, `fill1_count == 0`
- `output/package/submission.json` contains valid SHA256 digests for `gds`, `spice`, `mdp_gds`, `bundle`, and `summary`
- Designer workspace (`design.yaml`, `docs/design-spec.md`, `rtl/`, `constraints/`, `verification/testbench/`) remains 1:1 compatible with `designs/<project_id>/` on the Aggregation Site.

## Submitting to `OpenSUSI/TR-1um_MPW_2027TEST` (Pattern B)
1. Tag a release (e.g., `git tag v1.0.0 && git push origin v1.0.0`) so `design-ci.yml` publishes `<top_cell>_mpw_bundle.tar.gz`, `submission.json`, `summary.json`, and `SHA256SUMS.txt` as GitHub Release assets.
2. Open a `Template Bundle Submission` Issue on `OpenSUSI/TR-1um_MPW_2027TEST` with your `project_id`, Release `bundle_url`, and `bundle_sha256` from `SHA256SUMS.txt`.
