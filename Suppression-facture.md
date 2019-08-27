# Suppression de facture

Pour supprimer une facture, il y a plusieurs étapes :
1. Supprimer le document Facture couchdb associé
1. Supprimer les liens de cette facture dans le document Contrat couchdb correspondant en supprimant l'objet mouvement associé à la facture.