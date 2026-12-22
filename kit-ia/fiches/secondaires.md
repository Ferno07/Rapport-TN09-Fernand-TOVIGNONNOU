# Fiche – Tickets secondaires (réponses courtes)

**Pièces à fournir :** pour chaque ticket, la conversation du ticket et le diff (ou les fichiers modifiés). Tu peux faire plusieurs conversations si c'est trop long, en gardant les mêmes numéros de questions.

Pour chaque question, une réponse de une à trois phrases suffit, avec la source. Ajoute un court extrait de code seulement s'il est parlant (15 lignes au maximum).

## Questions

- **Q57.** Ticket 57 (taux de TVA obligatoire sur les lignes de devis) : par quel moyen est-ce contrôlé (`@api.constrains`, champ `required` dans la vue, autre) ? Les lignes de section et de note sont-elles exclues, et comment ?
- **Q272.** Ticket 272 (type de devis « Vente » par défaut) : comment la valeur par défaut est-elle définie ? Les anciens devis sans type ont-ils été mis à jour ?
- **Q301.** Ticket 301 (description et référence client) : nom et type du nouveau champ ; comment la facture reprend-elle la référence et la description ; comment les données venues d'Odoo 8 ont-elles été reprises (script, requête SQL, outil de migration) ?
- **Q282.** Ticket 282 (planning prévisionnel des opportunités) : seuls les libellés ont-ils changé, ou aussi les noms techniques des champs ? Y a-t-il eu une reprise de données ?
- **Q198.** Ticket 198 (projet terminé, tâches terminées) : quel est le déclencheur exact (changement d'étape, case à cocher, bouton, champ) ? Dans quelle méthode ?
- **Q197.** Ticket 197 (état du contrat) : nom technique du champ et du modèle ; valeur par défaut ; comment les couleurs sont-elles obtenues (`decoration-*`, widget, autre) ; que deviennent les contrats existants ?
- **Q270.** Ticket 270 (lignes de contrat) : comment sont faits le tri, le filtre des lignes actives et le bouton pour afficher les inactives (vue XML, contexte, composant OWL) ?
- **Q263.** Ticket 263 (description des projets en liste et kanban) : nom du champ calculé ; est-il stocké (`store=True`) ? Quel outil retire le HTML (`html2plaintext`, autre) ?
- **Q195.** Ticket 195 (fiche contact) : donne un exemple concret d'élément difficile à masquer (quel champ, quelle vue d'origine, quel XPath).
- **Q286.** Ticket 286 (module OCA `sale_order_invoice_amount`) : comment a-t-il été intégré à l'installation (sous-module Git, dépendance d'un module, fichier de configuration, chemin des modules) ?
- **Q120.** Ticket 120 (étude d'un module d'annonces) : nom et origine du module ; besoin auquel il devait répondre ; conclusion de l'étude (installé ou non, pourquoi).
