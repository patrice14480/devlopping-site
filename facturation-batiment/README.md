# GestiBâton — Facturation & Pointage Bâtiment

Application web locale de facturation pour entreprise de maçonnerie / bâtiment, avec pointage des ouvriers et suivi de l'avancement des chantiers.

## Lancement

Aucune installation : ouvrez simplement `index.html` dans un navigateur (double-clic). Tout fonctionne hors ligne.

## Fonctionnalités

- **Chantiers** : nom, client, adresse, montant du marché (€ HT)
- **Ouvriers** : nom, qualification, taux horaire
- **Pointage** : heures par ouvrier et par chantier, chaque jour, avec filtres et coût main d'œuvre calculé
- **Avancement** : pourcentage d'avancement par chantier, avec suivi du reste à facturer
- **Facturation** avec 3 modes :
  - *Heures pointées* : valorise les heures de la période choisie au taux horaire de chaque ouvrier (une ligne par ouvrier)
  - *Avancement (situation)* : facture un pourcentage du marché, en tenant compte des situations déjà facturées
  - *Forfait libre* : montant libre
- TVA paramétrable (20 % par défaut), numérotation automatique des factures (F-ANNÉE-0001)
- **Impression / PDF** de chaque facture (bouton « Imprimer / PDF » puis « Enregistrer au format PDF »)
- **Sauvegarde / restauration** : les données sont stockées dans le navigateur ; bouton « Sauvegarder » pour télécharger un fichier `.json`, « Restaurer » pour le recharger

## Paramètres de l'entreprise

Onglet ⚙️ Paramètres : nom, SIRET, adresse, téléphone, email, taux de TVA et prochain numéro de facture. Ces informations apparaissent sur les factures imprimées.
