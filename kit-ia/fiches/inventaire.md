# Fiche – Inventaire des tickets

**Pièces à fournir :** la liste de tous les tickets fermés (ou en cours) qui me sont assignés dans le dépôt `biblibre/odoo_addons_abi` sur Gitea, avec leur numéro et leur titre. Copie la page de liste filtrée, ou la sortie de l'API Gitea.

Astuce pour l'API (depuis le réseau BibLibre ou le VPN, avec un jeton personnel Gitea) :

```
curl -s -H "Authorization: token <TON_JETON>" \
  "https://git.biblibre.com/api/v1/repos/biblibre/odoo_addons_abi/issues?state=all&type=issues&assigned_by=<TON_IDENTIFIANT>&limit=100"
```

## Questions

- **Q1.** Combien de tickets m'ont été assignés au total ? Combien sont fermés, combien sont encore ouverts ?
- **Q2.** Voici les 21 tickets déjà décrits dans le rapport : 43, 57, 80, 101, 118, 120, 152, 192, 194, 195, 197, 198, 263, 269, 270, 272, 276, 280, 282, 286, 301. Liste **tous les autres** sous forme de tableau : numéro, titre, état (fermé ou ouvert), date d'ouverture, date de fermeture.
- **Q3.** Pour chacun de ces autres tickets, résume en une phrase ce qui était demandé, d'après son titre et sa description.
- **Q4.** Pour ces 6 tickets, donne la date d'ouverture et de fermeture : 43, 57, 101, 152, 269, 276. (Elles serviront à une frise chronologique.)
