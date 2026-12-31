# PixelPlay ’27 · Original challenge

**Anant Kumar / vibecoder** · [Competition](https://www.kaggle.com/competitions/vlg-pixel-play-27) · [Report](PixelPlay27_Report.pdf)

The best public entry scored **0.83680**. It used V3, eight transformed views per tile and a luminance adjustment with strength 0.15 and a 5 × 5 window.

| File | Purpose |
|---|---|
| [solution_v3.ipynb](solution_v3.ipynb) | Train the submission model, compare checkpoints and export the refined CSV |
| [v3_history.csv](v3_history.csv) | 67 completed epochs from the logged continuation segment |
| [experiment_v4.ipynb](experiment_v4.ipynb) | Separate experiment on variation between training and test inputs |
| [v4_history.csv](v4_history.csv) | 70 completed epochs, with the balanced validation score where measured |

## Run V3

1. Import the V3 notebook into a fresh Kaggle GPU session with the original competition data attached. The input root is set in section 01. The dependencies are listed in [requirements.txt](requirements.txt).
2. Run sections 01–08 to train. The schedule allows up to 120 epochs. Keep copies of the checkpoints in `/kaggle/working/pixelplay_v3` outside the session. To continue after interruption in the same session, run section 07 before 08.
3. Run sections 09–13 in order. Section 10 exports the earlier comparison and defines the image encoder. Section 13 uses the recorded refinement settings and checks each PNG before saving `/kaggle/working/submission_v3_refined.csv`. Section 14 is exploratory.
4. Use a separate session for V4 if desired. Its run produced validation results only.

## Reading the evidence

The CSV logs preserve the precision printed by the original notebook. Blank scores mark epochs without metric evaluation. V3 resumed with reset epoch numbering. V4 uses a different validation subset. Neither history represents public leaderboard scores.

This edition separates the experiments, consolidates dataset discovery, moves the single-process loader fix before validation and removes session diagnostics, failed backup attempts and embedded dataset examples. Archived summaries are separate from new execution output. The original weights are unavailable, so retraining can produce different scores. No data or checkpoints are distributed here.
