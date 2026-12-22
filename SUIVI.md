# Suivi du rapport – où on en est

Fichier à lire en premier par tout agent qui reprend le travail. **Le mettre à jour à la fin de chaque séance, puis commit + push** (Fernand travaille sur plusieurs ordinateurs).

Dernière mise à jour : 22/12/2026, fin de séance.

## Où on en est

- **Tous les tickets du rapport sont rédigés** à partir des vrais tickets Gitea et des diffs : 4 tickets phares (276, 80, 101, 152) et 11 secondaires (57, 272, 301, 282, 198, 197, 270, 263, 195, 286, 120). Les tickets OCA 269 et 280 étaient déjà faits.
- Chapitre 2 complété : intitulé de la convention, 4 approches pour les modules, conventions Git de BibLibre, formation sécurité.
- Logos sur la page de titre (`images/utc.png`, `images/biblibre.jpg`).
- Dernier PDF compilé (sur l'autre ordinateur) : 31 pages, 22 de corps. Il date d'avant les derniers changements → **recompiler**.

## Reste à faire (passages en rouge)

Liste exacte : `grep -n "acompleter\|averifier" rapport_Fernand_TOVIGNONNOU.tex`

| Priorité | Quoi | Qui |
|---|---|---|
| 1 | **Conclusion** : points positifs, points négatifs, place du stage dans le parcours GI et le projet professionnel | Fernand seul |
| 2 | **Tickets les plus difficiles** et pourquoi (chapitre 2, Planning et déroulement) | Fernand |
| 3 | **État de la migration à l'arrivée** (qui l'avait commencée, ce qui existait) | Fernand / tuteur |
| 4 | **Développements déjà en production** ou en attente de la bascule ? | Fernand / tuteur |
| 5 | **Chapitre BibLibre** : pôles de l'entreprise, 2-3 éditeurs propriétaires concurrents, marché AMU 2024, historique à vérifier (`\averifier`) | tuteur/gérant + recherche web |
| 6 | **Capture d'écran avant/après** de la fiche contact | Fernand, sur le PC de BibLibre |
| 7 | **Deux dates de consultation** en bibliographie | l'agent (sites publics) |
| 8 | **Nombre exact de tickets** (« plus de trente », 6 occurrences), **liste complète en annexe**, suite du stage (conclusion) | **à la fin du stage**, Fernand y reviendra |
| – | Formation sécurité : Fernand ajoutera peut-être ce qu'il en a retenu (paragraphe + une phrase en conclusion) | Fernand |

## Règles de travail (demandées par Fernand)

- **Rester simple, précis et clair.** Ne pas soulever de subtilités techniques secondaires ; ne poser une question que si elle bloque le rapport.
- **Ne pas alourdir le rapport** avec du code ou des noms techniques peu utiles. Extraits de code : **5 seulement** (276 vue XML, 80 et 152 surcharges Python, 280 OCA une ligne, 269 JavaScript OCA). Pas d'extrait pour les tickets secondaires ; celui du 101 a été retiré.
- **Ne rien répéter** : un mécanisme est expliqué une fois au premier ticket concerné (ex. installation OCA via Gitman au 286), puis on y renvoie. Ne pas écrire « le gérant a validé » à chaque ticket (déjà dit au chapitre 2).
- **Rédiger uniquement à partir des pièces** (captures du ticket et du diff que Fernand colle). Ce qui n'y figure pas n'est pas inventé : on le retire ou on le laisse en rouge.
- Ne jamais copier de code de BibLibre dans ce dépôt, hormis les courts extraits cités dans le rapport.
- Anonymiser : pas de noms de clients ni de collègues autres que le gérant, le tuteur et le formateur.
- Pas de frise chronologique (refusée).
- Pas de LaTeX sur l'ordinateur personnel ; le PDF est compilé ailleurs. Penser à envoyer aussi le dossier `images/`.
- Le kit `kit-ia/` n'est plus utilisé (la méthode des captures est plus rapide).

## Faits établis (ne pas contredire)

- Personnes : Paul Poulain (`ppoulain`) = gérant, auteur des tickets ; Arthur Suzuki (`asuzuki`) = tuteur, revue et fusion des PR. Formation « Sécurité des applications », 15-17 décembre 2026, animée par Ravi Pachy (CSRF, jetons, cookies, authentification).
- Convention de stage : « Contribution à un logiciel libre ».
- Modules : 4 approches — (1) module OCA tel quel, (2) fork d'un module OCA, (3) module `abi_<nom>` qui hérite du module d'origine, (4) nouveau module (préfixe `abi_` possible, pas obligatoire). Ne PAS écrire que la plupart des tickets relèvent de l'approche 3, ni que seuls les `abi_` sont spécifiques.
- Git chez BibLibre : branche `task_<n>`, fusion dans `develop`, étiquette « à tester / valider », commits `Gitea #<n> : titre court` + ligne vide + explication.
- Contributions OCA : c'est le gérant ou le tuteur qui ont proposé de les soumettre ; Fernand l'a fait. Toujours l'écrire ainsi.
- Modules OCA : déclarés dans `gitman.yml`, placés dans `odoo_addons_vendor`, puis inscrits dans le script `abi_migration_odoo`. `server-ux` pointe vers le fork `biblibre/server-ux`.

## Détail par ticket (pour mémoire)

- **276** : `readonly` sur `order_line` dans la vue si commande confirmée ; vue seule (limite décrite).
- **80** : contrôle au début de `_action_cancel` (avant `super()`), bloque si une facture validée (`posted`).
- **101** : 3 corrections (Annuler ne confirme pas ; motif reporté sur les devis ; motifs d'annulation des devis au lieu des motifs de perte CRM).
- **152** : surcharge de `toggle_invoiceable` (module OCA `sale_order_invoicing_finished_task`) → étape « Terminé » ; décision du gérant après débat.
- **57** : `tax_id` rendu obligatoire (`required=True`). **272** : `default='ventes'`, anciens devis non modifiés. **301** : champ `description`, `_prepare_invoice`, fichiers de migration modifiés par Fernand guidé par le tuteur. **282** : libellés seuls ; validé par le tuteur. **198** : `write` sur le projet, menu d'avancement « Terminé » → tâches terminées. **197** : d'après le ticket (branche supprimée), défaut « Attente retour client », contrats existants = autre ticket. **270** : tri par date décroissante, lignes actives en lecture seule, interrupteur pour tout afficher. **263** : colonne en liste ; champ calculé non stocké, 120 caractères en kanban. **195** : exemple de l'onglet Facturation (module comptabilité, deux versions). **286** : installation via Gitman (expliquée ici). **120** : module `announcement`, installé.
