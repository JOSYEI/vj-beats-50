# VJ Beats 50

Public, reproducible workflow for generating 50 French-rap-ready **instrumental** ideas with ACE-Step 1.5. Every prompt requests a complete 150-second (2:30) beat, and every WAV is normalized to stereo 48 kHz PCM and checked to be 120–180 seconds.

## Run the workflow manually

1. Open the repository on GitHub and select **Actions**.
2. Select **Generate 50 Beats**.
3. Choose **Run workflow** on `main` and confirm.
4. Wait for the 50 matrix jobs and the final **Bundle all 50 WAV files** job to finish.

The workflow also runs automatically whenever code is pushed to `main`. The first push that adds this workflow therefore starts the first batch. GitHub may queue some matrix jobs according to the account's parallel-job limit even though the matrix requests `max-parallel: 50`.

## Download the files

Open the completed workflow run and download:

- The individual artifacts `beat-01.wav` through `beat-50.wav`.
- The combined `vj-beats-50.zip`, containing exactly those 50 WAV files.

Artifacts are retained for **1 day** to limit temporary storage. Download them before they expire. On GitHub Free, standard GitHub-hosted runners for public repositories are free; Actions artifact storage is shared with GitHub Packages and the included allowance is 500 MB-month. A single batch is about 1.44 GB of WAVs plus a similarly sized ZIP while retained for one day, so its accrued storage is roughly 0.10 GB-month if the run finishes and artifacts expire within 24 hours. Existing account storage and overlapping runs also count. No paid runner or external paid generation API is configured; the workflow serializes duplicate runs on the same ref.

## Sound profile and reproducibility

`prompts.json` has 50 distinct English captions spanning melodic drill, afrobeat, afro-drill, dark trap, narrative rap, urban pop and club instrumentals; tempos range across 80, 88, 96, 104, 120, 140 and 142 BPM. Each record has its own stable seed. Prompts request melancholic piano, deep/sliding 808, syncopated trap hats, strings and/or acoustic guitar and afro percussion, a nocturnal/cinematic mood, a crisp wide professional mix, and no vocals.

The workflow uses `audiohacking/acestep-action@main`, `lyrics: '[inst]'`, `duration: '150'`, and `inference_steps: '16'`. The action currently emits MP3 audio despite its README also describing WAV output, so the workflow explicitly converts its action output to PCM WAV at 48 kHz stereo before validation and upload. WAV duration, format and non-empty size are checked; a result outside 120–180 seconds fails that beat's job. The bundle job refuses to publish a ZIP unless all 50 expected WAVs are present and non-empty.

## Cost and licensing notes

The ACE-Step action repository is MIT-licensed and the ACE-Step 1.5 repository states the MIT license. The action runs its bundled, prebuilt models in a Docker container on a standard public-repository GitHub-hosted runner; it does not require a GPU, repository secret, subscription, streaming account or paid API. The GitHub-hosted runner uses GitHub's published public-repository free tier. Artifact storage is temporary and accounted for as described above; the workflow does not change billing settings or add a payment method. Audio quality is model-generated and cannot be guaranteed to be professional without listening and human review.

The workflow, prompts and repository documentation are released under the MIT license in `LICENSE`; model and output terms still follow the upstream ACE-Step project and action.

## Repository contents

- `.github/workflows/generate.yml` — manual and `main`-push triggers, 50-job matrix, WAV validation, individual artifacts, and the final ZIP.
- `prompts.json` — the 50 captions, output filenames, indexes and unique seeds.
