# securit-_Nexa_M1S2
# TP2: Sécurisation Avancée SafeBank
## 1. Sécurité Applicative (Prévention)
L'injection SQL est une faille où un pirate "trompe" ta base de données en insérant du code SQL dans un champ de texte (comme un formulaire de connexion).
Requêtes Préparées (%s) : Suppression de la concaténation. Les entrées utilisateurs sont traitées comme du texte pur, rendant l'Injection SQL impossible.

Hachage Bcrypt : Les mots de passe sont transformés en empreintes numériques irréversibles. En cas de vol de la base, les mots de passe restent illisibles
