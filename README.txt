ÉDUQUONS NOS ENFANTS DE 0 À 5 ANS — VERSION 3 CONNECTÉE
========================================================

FICHIERS
- index.html : application web responsive.
- README.txt : instructions de lancement et limites.

CONNEXION SUPABASE
L'application est préconfigurée avec l'URL Supabase et la clé Publishable
fournies par le propriétaire. La clé Publishable est publique et prévue pour
le navigateur. Ne jamais y placer une clé secret/service_role.

Fonctions raccordées dans cette version :
- Création d'un compte parent par e-mail et mot de passe.
- Connexion et déconnexion du parent.
- Enregistrement du profil parent dans parent_profiles.
- Enregistrement d'un profil enfant dans children.
- Enregistrement des leçons écoutées dans lesson_progress.

À CONFIGURER DANS SUPABASE
1. Authentication > URL Configuration : renseigner l'URL du site après hébergement.
2. Authentication > Providers : vérifier que Email est activé.
3. Pour les tests, confirmer l'adresse e-mail selon le réglage du projet.
4. Les règles RLS doivent rester activées.

LIMITES IMPORTANTES
- L'espace administrateur n'est pas sécurisé et ne doit pas être utilisé en production.
- Orange Money, Telecel Money et Wave ne sont pas connectés.
- Le paiement et l'activation Premium ne sont pas fonctionnels dans cette version.
- Ne pas utiliser de données sensibles d'enfant : surnom et tranche d'âge seulement.
- Tester les règles RLS avec deux comptes parents différents avant toute publication.

LANCEMENT
Ouvrir index.html dans un navigateur moderne avec connexion Internet.
La bibliothèque Supabase est chargée depuis un CDN.
