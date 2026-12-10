# ACP Runner Self-Serve Evaluation Releases

**[Download ACP Runner Self-Serve Evaluation v0.1.1](https://github.com/Viaprime/acp-runner-evaluation-releases/releases/tag/v0.1.1)**

Run the evaluation offline on Linux or WSL with synthetic inputs. The 30-day evaluation period starts at first acquisition. Read the included `LICENSE-NOTICE.md` for the terms.

## Quickstart

1. Download all five files under **Assets** into one new directory: the evaluation ZIP, `INSTALL.md`, `release-manifest.json`, `release-file-index.json` and `SHA256SUMS`.
2. From that directory, use a shell on Linux or WSL with Python 3.10+ and `sha256sum`. Verify the checksum file and downloads, then extract and validate the package:

   ```sh
   set -e
   printf '%s  %s\n' c26a8c97115af940880ea7fb9a10ce9936a3949f31031fa56a3cc153e1d673dc SHA256SUMS | sha256sum -c -
   sha256sum -c SHA256SUMS
   mkdir ../package-v0.1.1
   python3 -m zipfile -e acp-runner-self-serve-evaluation-v0.1.1.zip ../package-v0.1.1
   cd ../package-v0.1.1
   python3 bin/validate-release
   ```

3. Read `docs/STATUS.md`, open `viewer/index.html` in a local browser, then follow `docs/EVALUATION.md` to run the synthetic workflow and verify its output. Keep results in the sibling `evaluation-v0.1.1` directory as instructed.

[Historical v0.1.0 release](https://github.com/Viaprime/acp-runner-evaluation-releases/releases/tag/v0.1.0)
