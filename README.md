# Votonmaton — Présidentielle 2027

Application civique 100 % locale pour l'élection présidentielle française de 2027 (zéro candidat, zéro IA dans le test, zéro traceur).

## Structure du dépôt
- `index.html` : application autonome (moteur de calcul Votonmaton + rotation persistante sur les 5 corpus).
- `manifest.json` : métadonnées PWA.
- `data/corpus_1.json` à `data/corpus_5.json` : 5 corpus distincts de 12 questions uniques chacun (60 questions au total, **exactement 1 marotte ★ par parti dans chaque corpus**).

## Mise en ligne gratuite (GitHub Pages)
1. Créez un dépôt public `votonmaton` sur GitHub.
2. Importez tous les fichiers de cette archive (`index.html`, `manifest.json`, `README.md` et le dossier `data/`).
3. Allez dans **Settings** > **Pages** > choisissez `main` et `/ (root)` puis **Save**.
