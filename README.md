# Speech Models

This folder contains the Vosk `.tar.gz` archives served by the app for the `Parole` activity.

Expected files:

- `vosk-fr-small.tar.gz`
- `vosk-nl-small.tar.gz`
- `vosk-en-small.tar.gz`

To regenerate them from the official Vosk ZIP downloads:

```bash
scripts/prepare-vosk-models.sh
```
