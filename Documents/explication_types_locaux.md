# 🏢 Comprendre les "Types de Local" dans les données DVF

Dans le fichier des Demandes de Valeurs Foncières (DVF), la colonne `Type local` classe les biens immobiliers vendus en 4 grandes catégories. Voici ce qu'elles signifient concrètement :

## 1. Dépendance (893 290 transactions)
C'est la catégorie la plus représentée dans la base de données ! 
Une "dépendance" n'est pas un lieu de vie principal. Il s'agit des annexes rattachées (ou non) à une habitation :
- **Garages** et places de parking (box fermé ou place ouverte).
- **Caves** et celliers.
- **Greniers**.
- **Remises** ou cabanons de jardin.
*💡 Souvent vendues en lot avec un appartement ou une maison, elles ont leur propre ligne dans le fichier si elles constituent un lot indépendant.*

## 2. Maison (548 045 transactions)
Il s'agit des habitations individuelles. Cela englobe :
- Les maisons de ville.
- Les pavillons de banlieue.
- Les villas.
- Les corps de ferme (la partie habitation).
*💡 Dans les données, une maison est souvent associée à une "Surface terrain" (la taille du jardin ou du terrain sur lequel elle est construite).*

## 3. Appartement (456 272 transactions)
Il s'agit des habitations situées dans des immeubles collectifs (copropriétés). Cela concerne :
- Du studio (T1) au très grand appartement (T5+).
- Les lofts faisant partie d'une copropriété.
*💡 Contrairement aux maisons, les appartements sont caractérisés par un "Nombre de lots" et un "numéro de lot" dans le fichier, indiquant leur place dans la copropriété.*

## 4. Local industriel, commercial ou assimilé (108 659 transactions)
Cette catégorie regroupe tout l'immobilier "professionnel". On y trouve :
- **Boutiques** et magasins (rez-de-chaussée commercial).
- **Bureaux** d'entreprises.
- **Entrepôts** de stockage urbains ou péri-urbains.
- **Usines** et ateliers industriels.
*💡 L'analyse de ces locaux est très différente de l'immobilier résidentiel, car leur valeur dépend souvent de la rentabilité de l'activité commerciale ou industrielle.*
