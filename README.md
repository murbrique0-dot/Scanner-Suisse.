# Scanner Suisse

Application web en français pour photographier ou importer des tickets, tenter une lecture OCR, vérifier les informations, calculer une estimation de TVA suisse et exporter les tickets en CSV.

## Fonctions présentes
- Import d'une photo depuis l'appareil ou la galerie.
- Lecture OCR dans le navigateur avec Tesseract.js (résultat à vérifier).
- Champs modifiables : magasin, date, total, mode TVA, taux et catégorie.
- Calcul indicatif de la TVA.
- Enregistrement local sur l'appareil et export CSV.
- Préparation PWA avec manifeste, icône et service worker.

## Publication GitHub Pages
Dans le dépôt : **Paramètres → Pages → Déployer à partir d'une branche → main → /(racine) → Enregistrer**.

## Limites actuelles
- L'OCR peut faire des erreurs : toujours contrôler les champs.
- Les données restent dans le navigateur de l'appareil et ne sont pas synchronisées.
- L'OCR charge Tesseract.js depuis un CDN et nécessite une connexion lors du premier chargement.
- Aucun compte utilisateur, serveur, paiement ou abonnement n'est activé.
- Le calcul de TVA est une estimation à contrôler selon le ticket et la situation fiscale.

