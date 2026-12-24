# Lab 6 Git : Automatisation des tests dans un pipeline CI avec GitHub Actions

Dépôt : `https://github.com/lahsainiyassine/lab6-git`

Calculatrice Node.js (`add`, `subtract`, `multiply`) testée via **Jest**, génération de rapport **JUnit** (`reports/junit.xml`), seuils de couverture stricts (80% minimum) et upload d'artefacts dans `.github/workflows/ci.yml`.

## Commandes principales

```bash
npm install
npm test
npm run test:coverage
```

## Captures d'écran d'exécution
<img width="983" height="399" alt="03-rapport-junit-et-ci" src="https://github.com/user-attachments/assets/55844217-3827-432a-a527-4820fc8e2040" />
<img width="1280" height="820" alt="02-rapport-couverture-html" src="https://github.com/user-attachments/assets/1191da14-844f-48ea-8757-51490b5b12b1" />
<img width="983" height="399" alt="01-tests-jest-verbose" src="https://github.com/user-attachments/assets/55d1f130-b606-4472-bdf5-ef0d6bead8c9" />

