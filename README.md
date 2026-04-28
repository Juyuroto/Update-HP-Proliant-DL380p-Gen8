# Guide de mise à jour du firmware

> **Outil utilisé :** HPE Service Pack for ProLiant (SPP) + HP Smart Update Manager (SUM)  
> **Serveur cible :** HP ProLiant DL360 G7 ou autre selon le SPP choisi

---

## Prérequis
 
- Une clé USB d'au moins **8 Go** (FAT32)
- Le bon fichier **SPP ISO** dans le dossier `SPP/` (voir tableau ci-dessous)
- L'outil **`bootkey.exe`** fourni dans le dossier `files/`

### Compatibilité SPP / Génération serveur
 
| Génération HP | SPP recommandé | Remarque |
|---------------|---------------|----------|
| Gen 7 (G7) | SPP 2015.10 ou antérieur | Les SPP post-2016 ne supportent plus le G7 |
| Gen 8 (G8) | SPP 2017.x ou antérieur | |
| Gen 9 (G9) | SPP 2018.x ou antérieur | |
| Gen 10+ | SPP récent (2020+) | Téléchargeable sur support.hpe.com |


---

## Étape 1 — Créer la clé USB bootable avec bootkey.exe
 
1. Brancher la clé USB sur le PC Windows
2. Ouvrir le dossier `files/` et lancer **`bootkey.exe`**
3. Sélectionner le fichier `.iso` depuis le dossier `SPP/`
4. Sélectionner la clé USB comme destination
5. Cliquer sur **Create** et attendre la fin de l'opération

> **Alternative :** Vous pouvez aussi utiliser **Rufus** en mode `DD Image` pour écrire l'ISO sur la clé.
 
---

## Étape 2 — Démarrer le serveur sur la clé USB

Au démarrage du serveur HP ProLiant, appuyez sur **F11** pour accéder au menu de boot.

![Écran POST HP ProLiant — appuyer sur F11](images/6.jpg)

Sélectionnez votre clé USB dans la liste des périphériques de démarrage.

---

## Erreur possible : "Could not find kernel image: vesamenu.c32"

Si vous voyez cet écran après le boot sur la clé USB, c'est que la clé n'a **pas été correctement créée** (ex : Rufus en mode ISO au lieu de DD, ou écriture incomplète).

![Erreur boot USB — vesamenu.c32 introuvable](images/1.jpg)

**Solution :** Recréer la clé USB en utilisant **HPE USB Key Utility** ou **Rufus en mode DD Image**.

---

## Étape 3 — Lancement du SPP : analyse du système

Lorsque la clé démarre correctement, le SPP se charge et affiche l'écran suivant pendant l'analyse matérielle du serveur.

![SPP — "Please wait, analyzing system..."](images/2.jpg)

Patientez quelques minutes, l'analyse est automatique.

---

## Étape 4 — HP Smart Update Manager : Step 1 — Inventory

Une fois l'analyse terminée, l'interface graphique **HP Smart Update Manager (SUM)** s'ouvre.

À l'étape **Step 1 — Inventory**, le SUM répertorie tous les composants du serveur et les compare avec les mises à jour disponibles dans le SPP.

![HP SUM — Step 1 Inventory en cours](images/3.jpg)

La barre de progression indique l'avancement (ex: 380/1058 composants analysés). Patientez jusqu'à la fin.

---

## Étape 5 — Step 2 — Review (Validation)

Après l'inventaire, le SUM présente la liste des composants à mettre à jour. Vous pouvez décocher des éléments si nécessaire.

> Cliquez sur **Deploy** pour lancer l'installation.

---

## Étape 6 — Step 3 — Deployment (Installation)

Le SUM installe les mises à jour composant par composant. Vous pouvez suivre la progression en temps réel.

![HP SUM — Step 3 Deployment en cours](images/4.jpg)

---

## Étape 7 — Résultats du déploiement

Une fois le déploiement terminé, un rapport s'affiche avec le statut de chaque composant :

- 🟩 **Success, reboot required** — Mise à jour réussie, redémarrage nécessaire
- 🔴 **Update returned an error** — Erreur lors de la mise à jour (cliquer sur **View Log** pour le détail)

![HP SUM — Résultats du déploiement](images/5.jpg)

> ℹ️ Dans l'exemple ci-dessus, la majorité des composants ont été mis à jour avec succès (firmware système, Smart Array, NIC QLogic, disques durs). Un composant HDD a retourné une erreur — consultez le log pour plus d'informations.

---

## Étape 8 — Redémarrage

Quittez le SUM, retirez la clé USB et redémarrez le serveur pour activer les nouvelles versions de firmware.

---

## Récapitulatif des étapes
 
| Étape | Action |
|-------|--------|
| 1 | Lancer `bootkey.exe` et sélectionner l'ISO depuis `SPP/` |
| 2 | Booter sur la clé via F11 au démarrage du serveur |
| 3 | Attendre l'analyse système du SPP |
| 4 | HP SUM — Step 1 : Inventory automatique |
| 5 | HP SUM — Step 2 : Valider les composants à mettre à jour |
| 6 | HP SUM — Step 3 : Déploiement |
| 7 | Vérifier les résultats et consulter les logs si erreur |
| 8 | Redémarrer le serveur |

---

*Document basé sur HP ProLiant DL360 G7 — Service Pack for ProLiant G7.0 — HP Smart Update Manager 7.6.2*