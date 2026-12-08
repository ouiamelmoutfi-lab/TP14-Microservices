# TP14 – Client SOAP Android en Kotlin



## Lancement

Ouvrir le projet `SOAPCompteApp` dans Android Studio, puis synchroniser Gradle. L’application utilise Material Components 1.4.0 et kSOAP 3.6.4. Démarrer le service [SOAP du TP13](../TP13_Service_SOAP_JAX_WS_Spring_Boot), puis lancer l’application sur un émulateur Android. L’adresse configurée est `http://10.0.2.2:8082/services/ws`.

## Test sur l’émulateur

Pour ce test, le serveur du TP13 et l’APK de test utilisaient le port 8182. Les captures sont recadrées aux limites de l’application, sans les barres système Android.

### Création du compte

J’ouvre le formulaire **Ajouter**, saisis 925,75 DH et sélectionne **COURANT**.

![Formulaire de création du compte courant](captures/01-nouveau-compte.png)

### Consultation de la liste

Après validation, le compte n°1 apparaît dans la liste avec son solde de 925,75 DH, son type et sa date de création.

![Compte courant créé et affiché dans la liste](captures/02-liste-des-comptes.png)

### Suppression du compte

J’appuie sur **Supprimer**, puis je confirme la suppression du compte.

![Boîte de confirmation de la suppression](captures/03-confirmer-la-suppression.png)

Le compte disparaît de l’application. Un nouvel appel SOAP à `getComptes` confirme sa suppression côté serveur.

![Liste de comptes après la suppression](captures/04-liste-apres-suppression.png)

## Compatibilité

`MarshalFloat` permet à kSOAP de sérialiser le solde de type `Double`. L’application interprète la réponse de suppression comme une valeur booléenne. L’interface présente le bouton **Modifier** fourni dans le sujet, dont le code de l’activité définit les actions d’ajout et de suppression.
