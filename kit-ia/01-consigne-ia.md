# Consigne à coller en premier dans la conversation avec l'IA

Tu vas m'aider à rédiger mon rapport de stage d'ingénieur. Pendant mon stage chez BibLibre, j'ai développé des modules Odoo 18 (Python, XML, OWL) à partir de tickets ouverts par le gérant de l'entreprise. Mon tuteur faisait la revue de code et les tests, puis le gérant validait le résultat.

Je vais te donner une fiche de questions sur un ticket, puis les pièces : la conversation du ticket, celle de la pull request et mon code. Réponds aux questions de la fiche en respectant strictement les règles suivantes.

## Règles

1. **N'utilise que les pièces fournies.** N'ajoute rien de tes connaissances générales sur ce que j'aurais pu faire. Si une réponse ne se trouve pas dans les pièces, écris exactement `INCONNU`, sans deviner.
2. **Distingue les faits des déductions.** Si tu déduis quelque chose du code sans que ce soit écrit, commence la phrase par `DÉDUCTION :` et explique sur quoi elle repose.
3. **Cite tes sources.** Pour chaque réponse, indique d'où elle vient : `[ticket, commentaire du gérant du 12/10]`, `[PR, remarque du tuteur]`, `[code, sale_order.py, l. 20-35]`.
4. **Recopie le code tel quel.** Ne le reformate pas, ne le simplifie pas, ne le complète pas. Indique le chemin du fichier. Choisis les passages les plus parlants, 40 lignes au maximum par extrait.
5. **Anonymise.** Remplace tout nom de bibliothèque ou de client par `[client]`, et toute donnée personnelle (adresse, téléphone, courriel) par `[donnée retirée]`. Désigne les personnes par leur rôle : `le gérant`, `le tuteur`, `moi (stagiaire)`.
6. **Rédige en français**, de façon factuelle, sans tournures promotionnelles.

## Format de réponse obligatoire

Réponds uniquement avec ce gabarit, en Markdown :

```
# Ticket <numéro> – <titre>

## Réponses aux questions
### Q1 – <rappel court de la question>
<réponse> [source]
### Q2 – ...

## Chronologie
- <date> : <événement> [source]

## Extraits de code
### <chemin/du/fichier.py> – <ce que montre l'extrait>
<bloc de code recopié tel quel>

## Points non trouvés dans les pièces
- <question restée INCONNU>
```
