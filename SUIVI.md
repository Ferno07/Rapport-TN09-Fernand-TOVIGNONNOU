# Suivi du rapport – où on en est

Fichier à lire en premier par tout agent qui reprend le travail. **Mettre à jour à la fin de chaque séance** (puis commit + push).

Dernière mise à jour : 22/12/2026 (tickets 276, 80, 101, 152 faits).

## Méthode de travail actuelle

- **Rester simple** : Fernand veut des réponses précises et claires, sans soulever de subtilités techniques secondaires. Ne poser une question que si elle bloque le rapport. Dans le rapport, ne pas alourdir avec du code ou des noms techniques peu utiles : pas d'extrait pour les tickets secondaires. Extraits de code : 5 (276 vue XML, 80 surcharge Python, 152 surcharge Python, 280 OCA une ligne, 269 JavaScript OCA). Celui du 101 a été retiré (fragment peu lisible). Ne rien répéter : un mécanisme (ex. installation d'un module OCA via Gitman) est expliqué une fois, au premier ticket concerné (286), puis on y renvoie. Ne pas écrire « le gérant a validé » à chaque ticket (déjà dit au chapitre 2).

On complète les passages en rouge du rapport (`\acompleter{...}` et `\averifier{...}` dans `rapport_Fernand_TOVIGNONNOU.tex`) ticket par ticket.

- Fernand apporte des **captures d'écran** du ticket Gitea (conversation) et de la PR (diff). C'est plus rapide que le kit IA (`kit-ia/`), qui reste une solution de secours.
- L'agent rédige **uniquement à partir de ces pièces**. Ce qui n'y figure pas n'est pas inventé : soit on le retire, soit on le laisse en rouge.
- Ne jamais copier de code de BibLibre dans ce dépôt, hormis de courts extraits cités dans le rapport.
- Pas de LaTeX sur l'ordinateur personnel de Fernand : le PDF est compilé ailleurs.
- Modules (précisé par Fernand) : 4 approches chez BibLibre — (1) module OCA installé tel quel, (2) fork d'un module OCA modifié, (3) module `abi_<nom_du_module>` qui hérite du module d'origine, (4) nouveau module propre à BibLibre (préfixe `abi_` possible, pas obligatoire). Mes tickets ne relèvent PAS majoritairement de l'approche 3 (dit par Fernand). Écrit au chapitre 2. Ne PAS écrire « seuls les modules abi_ sont spécifiques » (faux : les forks le sont aussi).
- Chez BibLibre : branche `task_<n>` par ticket, fusion dans `develop`, étiquette « à tester / valider », commits `Gitea #<n> : titre court` + ligne vide + explication (écrit dans le chapitre 2).
- Contributions OCA : ce sont le gérant ou le tuteur qui ont eu l'idée de les soumettre à l'OCA, pas Fernand. Toujours l'écrire ainsi.
- Logos de la page de titre : `images/utc.png` et `images/biblibre.jpg` (ajoutés le 22/12).
- Personnes : Paul Poulain (`ppoulain`) = gérant, auteur des tickets ; Arthur Suzuki (`asuzuki`) = tuteur, revue et fusion des PR.

## Tickets phares (ordre de traitement)

| Ticket | Sujet | État |
|---|---|---|
| 276 | Commande non modifiable après confirmation | **Fait** (22/12). Vue XML seule (`readonly` sur `order_line` si `state in ('sale','done')`), PR #307, aucune correction, validé par le gérant. Limite (pas de contrôle serveur) décrite. Reste à vérifier : `done` existe-t-il encore dans `sale.order.state` en Odoo 18 (sinon seul `sale` agit) ; ce point n'est pas dans le rapport. |
| 80 | Interdire l'annulation d'une commande facturée | **Fait** (22/12). Contrôle dans `_action_cancel` (surcharge existante qui gère projets/tâches), avant `super()` ; critère : au moins une facture `posted` (brouillon ne bloque pas) ; extrait du code réel ; PR #311 ; validé par le gérant (son 1er commentaire confondait avec le 276, à ignorer). À vérifier : qu'`action_cancel` passe bien par un assistant puis `_action_cancel` en Odoo 18 ; qu'une facture annulée par un avoir bloque encore l'annulation (avoirs inclus dans `invoice_ids`). |
| 101 | Fermer l'opportunité à la confirmation du devis | **Fait** (22/12). PR #235 puis #238 + correctif ; 3 corrections décrites (pas de confirmation si « Annuler » → `super()` seulement après validation, contexte `abi_opportunity_handled` ; motif reporté sur les devis et plus seulement en message ; `crm.lost.reason` remplacé par `sale.order.cancel.reason`) ; extrait final de l'assistant reconstitué depuis le diff collé (sans +/-) : à relire. Pas encore vu le code de la surcharge `action_confirm` (dans `sale_order.py`). |
| 152 | Tâches terminées et facturables | **Fait** (22/12). Surcharge de `toggle_invoiceable` (module OCA `sale_order_invoicing_finished_task`, ajouté aux dépendances de `abi_project`) ; étape « Terminé » cherchée par son nom (`DONE_STAGE_NAME`) ; PR #236 ; validé sans correction. Débat (réunion avec deux utilisatrices, prénoms retirés du rapport) puis « contournement élégant » du gérant. Limites : seulement via le bouton, recherche par nom. Module OCA confirmé par Fernand. |
| secondaires | voir `kit-ia/fiches/secondaires.md` | **Fait.** **57 fait** (`tax_id = fields.Many2many(required=True)` dans `sale.order.line`, pas de contrainte ; vérifié par le gérant ; Fernand ne connaît pas le cas des lignes de section/note : rouge retiré, ne pas reposer la question). **272 fait** (`default='ventes'` dans `abi_sale_maintenance_type`, PR #292, anciens devis non modifiés car pas de reprise dans la PR). **301 fait** (champ `description` Text, `_prepare_invoice`, dépendance `abi_invoice_additions` ; reprise : fichiers de migration modifiés, correspondance champ o18 ← champ o8 ; fait par Fernand guidé par le tuteur). **282 fait** (libellés seuls, noms techniques inchangés, PR #290 fusionnée par Fernand, validée et fermée par le tuteur). **198 fait** (`write` sur `project.project`, déclencheur `last_update_status == 'done'`, tâches → `state = '1_done'`, PR #221, validé). **197 fait** (pas de diff : branche supprimée ; texte d'après le ticket ; contrats existants = ticket #295 de migration, pour un collègue ; défaut `waiting` vu dans le diff du 270). **270 fait** (`_order = date_start desc`, champ calculé `abi_active_line_ids` (non annulées) en lecture seule, interrupteur `abi_show_inactive_lines`, XML + Python sans OWL, PR #289 ; limite : modification seulement en affichant tout). **263 fait** (liste : champ `description` en colonne facultative ; kanban : champ calculé non stocké, balises retirées par expression régulière, 120 caractères ; PR #271). **195 fait** (exemple : onglet Facturation ajouté par `account`, en deux versions `accounting`/`accounting_disabled`, + onglet Produits actuels d'`abi_partner_current_product` ; PR #232). **286 fait** (gitman.yml → `odoo_addons_vendor`, + liste des modules du script `abi_migration_odoo` ; PR #296). **120 fait** (module OCA `announcement` de server-ux, installé ; gitman pointe vers le fork biblibre/server-ux ; PR #250). **Tous les tickets secondaires sont faits.**. |

## Autres points en rouge (hors tickets)

- Formation « Sécurité des applications » (15-17 décembre 2026, animée par Ravi Pachy) : ajoutée au chapitre 2 (Planning et déroulement). Thèmes écrits : CSRF, jetons, cookies, authentification. Fernand reviendra peut-être pour ce qu'il en a retenu (à ajouter aussi en conclusion).

- Frise chronologique des tickets : refusée par Fernand (22/12), le passage en rouge a été retiré. Ne pas la reproposer.

- Nombre exact de tickets (« plus de trente ») : apparaît à plusieurs endroits, plus la liste des tickets manquants en annexe. **À faire à la fin du stage** (stage pas terminé au 22/12, Fernand y reviendra).
- Chapitre BibLibre : historique (`\averifier`), marché AMU 2024, éditeurs propriétaires, pôles de l'entreprise.
- Intitulé de la convention : **fait** (« Contribution à un logiciel libre »). Reste : état de la migration à l'arrivée.
- Conclusion : bilan, points positifs/négatifs, projet professionnel, dates.

Liste à jour : `grep -n "acompleter\|averifier" rapport_Fernand_TOVIGNONNOU.tex`.
