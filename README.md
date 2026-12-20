# Beacon Biosignals Arousal Detection Challenge 2026

Détection d'arousals pendant le sommeil, à la seconde, à partir de signaux de polysomnographie.

## Notebooks

- `arousals-walkthrough-notebook.ipynb` : baselines de départ (aléatoire et Random Forest).
- `unet2d_spectrogram_arousal.ipynb` : U-Net 2D sur spectrogrammes, validation croisée par nuit, puis mélange avec LightGBM.
- `unet2d_full10_seeds.ipynb` : même recette entraînée sur les 10 nuits avec plusieurs graines, et soumissions.

## Données

Les données du challenge ne sont pas incluses. Il faut placer les fichiers de la compétition Kaggle dans le dossier des notebooks.
