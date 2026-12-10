# CelestBot Windows

Améliorations :
- Curseur de seuil PV fluide de 25 à 100 %, réglable par pas de 1 %. Repères visuels tous les 25 %.
- Le bot privilégie la lecture OCR des PV actuels / PV maximum affichés à droite de la barre.
- Si les chiffres ne sont pas lisibles, il mesure la barre verte dans la zone proche du libellé PV. Si la lecture est incertaine, il ne clique pas sur « Rentrer au village ».
- Conservation des actions existantes : niveau du héros (Force puis Confirmer), météo, niveau du compagnon, continuer, repartir et partir.

Le projet est destiné à être placé dans le dépôt GitHub utilisé par le workflow de compilation Windows.

## FINAL102 – lecture des PV renforcée
- Un seul OCR par capture (plus rapide), lecture « PV actuels / max » plus tolérante (O→0, I/l→1, séparateurs de milliers, « PU/PY » pour « PV »).
- Si le texte est trop petit : relecture sur un crop agrandi x3 (normal puis inversé).
- Barre verte : calcul du vrai ratio rempli/total (l'ancienne version divisait par 48 % de la largeur de l'écran), uniquement si le bord droit de la barre est détecté.
- Dernière valeur PV lue pendant le combat mémorisée 12 s (la fenêtre de victoire cache souvent la barre).
- Retour au village seulement après 2 lectures basses consécutives.
- PV illisibles : aucun clic, et une capture + le texte OCR sont enregistrés dans Bureau\CelestBot_debug.


## Lecture PV adaptative
- Repérage du libellé PV sur la fiche de gauche, sans coordonnées verticales fixes.
- Lecture des chiffres à proximité du libellé, puis mesure de la barre verte en secours.
- La détection du nom du joueur n’est plus obligatoire si le libellé PV est reconnu ; la carte du familier reste explicitement écartée lorsqu’elle est identifiée.

## Correctif level-up 10/12/2026
- Le clic sur le + Force ne se fait plus à 68 % fixe de la largeur : sur les captures, le "-" est à 673-723 (centre 698) et le "+" vert à 731-781 (centre 756). L'ancien 0.68 cliquait donc sur "-".
- Le + vert est maintenant détecté par sa couleur dans la bande de la ligne Force, avec repli à 75,6 % si la détection couleur échoue.
- Après le clic, le bot vérifie que le point est bien distribué ("0 point à distribuer") et réessaie une fois si on lit encore "1 point". Il ne confirme pas tant que le point n'est pas distribué.
- Secours CONFIRMER corrigé : 49 % / 84 % au lieu de 50 % / 91 % (mesuré sur captures).
- CONTINUER est autorisé juste après un level-up confirmé, même si les PV sont illisibles (la popup cache la barre).
