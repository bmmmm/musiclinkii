# Spike 2026-09-06: local-feature verification and pressing disambiguation

Developer-only remains of the experiments whose results are in
`docs/vinyl-index-plan.md` ("Prüfstufe mit lokalen Merkmalen"). Nothing here is
loaded by the application.

- `data/candidates.json` lists real 12" pressings by MusicBrainz release id;
  `"used": true` marks the 24 whose Cover Art Archive front
  (`https://coverartarchive.org/release/<mbid>/front-500`) the spike compared.
  Images are third-party cover art and are not committed.
- `dino/extract.py` writes the DINOv2-small q4 ONNX patch tokens of every image
  in an `index.json` (rows with `name` and `original`). It reads that index and
  its images from `verify/` next to the script's own directory. Python via
  `uv venv --python 3.12` with numpy, pillow, onnxruntime, transformers.

The other scripts (OpenCV keypoints, pressing tests, synthetic variants) and the
raw results were removed; `git show 8c7a323:benchmarks/vinyl/spikes/2026-09-06-local-features/<file>` brings them back.
