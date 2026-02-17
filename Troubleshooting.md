# Troubleshooting

## Common Issues

### "API not reachable"
- Make sure the API is running: `uvicorn api.main:app --port 8000`
- Check http://localhost:8000/health
- If using Docker, ensure port 8000 is mapped

### "No anomalies found"
- Run Batch Analyze in the Discovery panel to scan existing images
- The adaptive threshold marks the top 10% as anomalies
- More images = better calibration

### "MPS not available" (Apple Silicon)
- Requires Apple Silicon (M1/M2/M3/M4) and macOS 14+
- AstroLens probes MPS directly to work around PyTorch detection bugs
- Verify: `python -c "import torch; t = torch.tensor([1.0], device='mps'); print('MPS works')"`

### "YOLO model not found"
- Pre-trained models are in `models/` via Git LFS
- If missing after clone, run: `git lfs pull`
- Or train a new model via the Transient pipeline

### "Cross-reference returns no results"
- Requires internet access (queries SIMBAD/NED servers)
- Images need RA/Dec coordinates in filenames or metadata
- Default search radius: 120 arcsec

### "PyInstaller build fails"
- Install: `pip install pyinstaller`
- macOS: Allow app in System Preferences > Security
- Windows: Temporarily disable antivirus during build

### "Streaming discovery stuck"
- Check `discovery_state.json` for last update timestamp
- Run with `--reset` to start fresh
- Check disk space (streaming downloads many images)

### "Git LFS issues on push/pull"
- Ensure Git LFS is installed: `git lfs install`
- For TLS errors: `git config lfs.locksverify false`

## Log Files

Test logs are saved to `astrolens_artifacts/test_logs/` with timestamps.

Streaming logs are in `astrolens_artifacts/streaming_reports/`.

## Getting Help

- [GitHub Issues](https://github.com/samantaba/astroLens/issues)
- [GitHub Discussions](https://github.com/samantaba/astroLens/discussions)
