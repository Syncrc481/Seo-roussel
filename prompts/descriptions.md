# Descriptions des bouquets

## Traçabilité

Les 12 premières descriptions ont été rédigées à partir des notes de `data/bouquets.json` avant la création de ce document. Aucun prompt exact de cette première rédaction n'avait été conservé. Je ne lui en attribue donc pas un après coup.

Le prompt ci-dessous a été appliqué lors de la reprise du contrôle des 12 descriptions livrées. Chaque phrase a été comparée aux notes du produit. Le contrôle n'a pas nécessité de nouvelle modification du catalogue.

## Prompt utilisé pour le contrôle final

> Tu contrôles les descriptions des bouquets Fleurs Roussel. Pour chaque entrée du catalogue, compare la description au nom, aux notes et aux informations déjà publiées sur le site. Garde une phrase courte, claire et adaptée à un client. N'ajoute aucun ingrédient, prix, délai, service ou avantage absent des notes. Respecte les limites de saison. Écarte les anecdotes sur des personnes, les promotions datées et les remarques internes. Si une description est fidèle et compréhensible, conserve-la. Sinon, propose une correction et explique le point à vérifier. Ne déduis pas une information manquante.

## Vérification des textes livrés

Source contrôlée : les champs `nom`, `notes` et `description` de `data/bouquets.json`. Les formulations ci-dessous sont celles du fichier livré.

| Bouquet | Description livrée | Vérification avec les notes |
|---|---|---|
| Bouquet du marché | Renoncules, marguerites et lavande dans un bouquet qui change chaque semaine selon les fleurs des producteurs. | Fleurs et renouvellement hebdomadaire présents dans les notes. |
| Roses anciennes | Roses parfumées de Touraine dans un camaïeu de tons framboise. | Origine, parfum et couleur présents ; anecdote sur une cliente écartée. |
| Champêtre | Fleurs des champs, lavande et feuillages pour une composition inspirée des bords de Loire. | Composition et inspiration présentes dans les notes. |
| Douceur de maman | Bouquet rose pour la fête des mères, avec pivoines selon la saison ou renoncules roses. | Alternative saisonnière conservée ; promotion de mai 2026 écartée. |
| Blanc pur | Roses blanches, lisianthus et eucalyptus dans une composition aux tons blancs et verts. | Fleurs présentes dans les notes ; remarque interne sur les lys écartée. |
| Le petit mot | Petit bouquet rond pour remercier une personne. | Forme et intention présentes dans les notes ; comparaison de prix écartée. |
| Soleil d'automne | Tournesols, chrysanthèmes orangés et branches de baies, disponibles de septembre à novembre. | Composition et période de disponibilité présentes dans les notes. |
| Hommage | Gerbe funéraire dans des tons blancs et verts, livrable au funérarium de Blois. | Usage, couleurs et livraison au funérarium présents dans les notes. |
| Bienvenue bébé | Bouquet aux tons pastel composé de roses et de gypsophile. | Composition et couleurs présentes ; livraison à la maternité non promise sans accord du service. |
| Pivoine poudrée | Pivoines roses, eucalyptus et gypsophile, disponibles en mai et en juin. | Composition et période présentes dans les notes. |
| Orchidée blanche | Orchidée blanche en pot présentée dans un cache-pot en zinc. | Produit et contenant présents ; promesse de durée de vie écartée. |
| Coup de cœur | Grande composition de roses rouges et anémones. | Composition présente ; préférence personnelle écartée. |

Résultat du contrôle : 12 descriptions comparées aux notes, aucune information manquante complétée par supposition, aucune correction supplémentaire apportée au catalogue lors de cette reprise.
