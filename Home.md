Gestion des groupes
-> A inclure dans la documentation

ENS : enseignant
ETUD : etudiant
ENS possède GROUP1
       ENS possède GROUP2
                ETUD possède GROUP3
GROUP1
\-- GROUP2
     \-- GROUP3
ENS peut accéder à toutes les VM en dessous de GROUP1

ETUD peut accéder à toutes les VM de GROUP3 (mais pas à celles d'éventuels sous-groupes car il est étudiant)
Un chef de groupe peut donc accéder aux vm de son groupe (sauf celles persos car étudiant)
un chef de groupe enseignant peut accéder à toutes les vm de son groupe (= de son cours)
y compris celles persos pour les enseignants