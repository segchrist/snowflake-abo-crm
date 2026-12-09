# AboCRM : le CRM d'une box beauté par abonnement, sur Snowflake
## 1- Contexte
Une entreprise envoie chaque mois une box beauté à ses abonnés, avec deux
offres : *Essentiel (19,90 €)* et *Premium (34,90 €)*. Le marketing veut suivre
le churn, le revenu mensuel récurrent (MRR) et l'efficacité de ses campagnes.

## 2- Architecture 
Mon compte Snowflake est sur AWS, région Paris (les données clients restent en Europe), en édition Enterprise.
Le détail des couches (stockage, calcul, services cloud) s'ajoutera aux étapes 2 et 3, quand la base et les warehouses existeront.
