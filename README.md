# SVT-AV1 #3613: native macOS arm64 paired comparison

This standalone benchmark branch contains no encoder source, sample media or upstream workflows. It does not change the PR. Only a push to `bench/svt3613-m1` of the specified public fork runs the single macOS job. No repository checkout, secrets, writes to repository contents or PR comments. No workflow_dispatch or scheduled runs.

- A: `9f3f47ce4a714263232f4a05b0293a03888b597e`, B: `553780e3eaa69f1129704c7f0828509e00eb18ab` ([PR #3613](https://github.com/AOMediaCodec/SVT-AV1/pull/3613)). Verify both official source tarballs by SHA-256. Build both with identical Release options and default SIMD; separately build an instrumented B to verify the new NEON function is exercised. The traced binary is not timed.
- Hardware: GitHub's standard public `macos-15` arm64 runner. Consult host.json for actual CPU and compiler. Not a claim about other systems or a dedicated bare-metal host.
- [Google Objectron](https://github.com/google-research-datasets/Objectron) shoe, laptop and bottle, for computational use under [C-UDA 1.0](https://github.com/google-research-datasets/Objectron/blob/master/LICENSE). Verify every downloaded MOV by SHA-256. Use the initial 48 frames of each, 720×960 8-bit and converted 10-bit, plus the 360×480 8-bit shoe control. Do not redistribute the media.
- TPL preset 4, CRF 49; each warmed-up input receives 12 pairs in six balanced AB/BA blocks. Compare complete IVF hashes on every run. Check raw AV1 payload, decoded hash, frame count and separate NEON dispatch in the untimed validation pass. A failure stops the job.
- A positive time saving is 100 × (1 − geometric mean of paired B/A wall-time ratios). Exclude the zero-hit control from all_active. Bootstrap complete blocks 10,000 times, not individual frames. Intervals describe repeat-run variation for this VM and fixed samples. Use the job summary to check control drift. When the effect is near noise, do not claim a speedup.
- Only host metadata, per-input checks, raw elapsed/CPU pairs, summary results and SHA-256 checksums are retained in the seven-day artifact. The same records also appear in the workflow log; normal GitHub log retention applies.

The reported speed is for complete executable invocations, not a kernel microbenchmark or a change in compression efficiency. The 10-bit samples are derived from 8-bit sources.
