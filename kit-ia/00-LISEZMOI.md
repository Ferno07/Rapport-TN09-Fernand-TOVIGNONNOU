# Kit de collecte pour compléter le rapport de stage

Ce kit sert à faire répondre une IA, **sur l'ordinateur de BibLibre**, aux questions qui bloquent encore le rapport. Tu lui donnes ton code et les conversations des tickets. Elle répond dans un format fixe. Tu rapportes ensuite **uniquement ses réponses** sur l'ordinateur du rapport.

## Avant de commencer

- Demande à Arthur ou à Paul si tu peux donner le code et les tickets à une IA (et laquelle). Le dépôt `odoo_addons_abi` et les tickets Gitea sont privés.
- Ne copie jamais le code de BibLibre dans le dépôt GitHub du rapport. Seules les réponses de l'IA (avec de courts extraits de ton code) reviennent.

## Déroulement, pour chaque fiche

1. Ouvre une **nouvelle conversation** avec l'IA (une par fiche, pour qu'elle ne mélange pas les tickets).
2. Colle le contenu de `01-consigne-ia.md`.
3. Colle la fiche du ticket (dossier `fiches/`).
4. Colle les pièces :
   - la conversation complète du ticket sur Gitea (description + commentaires) ;
   - la conversation de la pull request (remarques d'Arthur) ;
   - le code que tu as modifié : fichiers Python et XML **entiers**, ou le diff de la PR.
5. Relis la réponse : corrige ce qui est faux, complète les « INCONNU » si tu connais la réponse.
6. Enregistre la réponse dans un fichier `reponse-<ticket>.md` et rapporte-le (clé USB, mail à toi-même, ou copier-coller dans la conversation avec Claude).

## Ordre conseillé

| Ordre | Fiche | Pourquoi |
|---|---|---|
| 1 | `fiches/inventaire.md` | Donne le nombre exact de tickets et la liste des tickets manquants. |
| 2 | `fiches/276.md` | Ticket phare. |
| 3 | `fiches/80.md` | Ticket phare. |
| 4 | `fiches/101.md` | Ticket phare. |
| 5 | `fiches/152.md` | Ticket phare. |
| 6 | `fiches/secondaires.md` | Questions courtes sur 11 tickets. |
| 7 | `fiches/manquants.md` | Pour les tickets absents du rapport, une fois l'inventaire fait. |

Les questions personnelles (conclusion, convention de stage, état de la migration à ton arrivée) ne sont pas dans ce kit : l'IA ne peut pas y répondre. Elles restent dans `besoins-restants-rapport.docx`.
