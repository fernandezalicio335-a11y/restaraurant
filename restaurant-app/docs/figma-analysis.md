# Analyse Figma TSARALAZA

Source visuelle observee :
- Fichier Figma public `Maquette_application_de_gestion_de_restaurant_by_TSARALAZA_Narcisse_Alicio_Fernandez`
- Analyse effectuee a partir du thumbnail public agrandi et des metadonnees oEmbed

## Ecrans reperes

1. `Login`
- Carte centrale etroite sur fond clair
- Logo/nom en haut
- Champs email + mot de passe
- Bouton principal rouge
- Liens secondaires et message d'erreur inline

2. `Activation invitation`
- Meme base que `Login`
- Etat token valide
- Etat token expire / deja utilise / invalide
- Bouton d'activation
- Etat succes avec call-to-action vers `/login`

3. `Admin Dashboard`
- Sidebar claire a gauche
- Header avec titre et actions
- Cards KPI CA jour / semaine / mois
- Badges ou graphes de statut commandes
- Bloc top plats
- Bloc activite recente

4. `Admin Menu`
- Sidebar + contenu principal tabulaire
- Liste categories/plats
- Boutons noirs et rouges en en-tete
- Switch disponibilite
- Modal ajout/modification plat
- Modal ajout/modification categorie
- Modal suppression

5. `Admin Personnel`
- Tableau personnel
- Badges role / statut
- Bouton invitation
- Modal `Inviter un employe`
- Actions renvoyer invitation / activer / desactiver

6. `Admin Historique`
- Tableau commandes
- Barre de filtres (date, statut, table)
- Lignes expansibles ou modal detail

7. `Staff Tables`
- Plan de salle en cartes colorisees
- Statuts visuels libre / occupee / reservee
- Dropdown de statut

8. `Staff Commandes actives`
- Liste ou tableau de commandes
- Bouton `Marquer comme payee`
- Detail commande / montant / serveur / table

9. `Staff Nouvelle commande`
- Sidebar gauche de navigation
- Colonnes ou cartes par categorie
- Drawer ou recap lateral
- CTA `Envoyer a la cuisine`

10. `Cuisine Tickets`
- Cartes/tickets en file ou colonnes
- Boutons `Prendre en charge` et `Marquer comme pret`
- Statuts colores

## Modales / overlays reperes

- Invitation employe
- Ajout/modification plat
- Ajout/modification categorie
- Confirmation suppression
- Detail commande
- Confirmation/action staff
- Toasts succes / erreur / info

## Direction visuelle retenue

- Fond general casse tres clair
- Cartes blanches avec ombre douce
- Accent principal rouge brique
- Action secondaire noire
- Bordures grises chaudes
- Statuts :
  - libre : vert
  - occupee : rouge / corail
  - reservee : orange
  - info / workflow : bleu
- Rayons de bord assez arrondis
- Densite d'UI moyenne, avec beaucoup d'air autour des blocs

## Mapping de navigation

- `/login`
- `/invitation/:token`
- `/admin/dashboard`
- `/admin/menu`
- `/admin/personnel`
- `/admin/historique`
- `/staff/tables`
- `/staff/commandes`
- `/staff/nouvelle-commande/:id_table`
- `/cuisine/tickets`
