# BOISSON STOCK PRO

Application Android native en Kotlin avec base locale SQLite et monnaie FCFA.

## Modules
- Tableau de bord : stock, chiffre d'affaires, bénéfice brut, dettes restantes.
- Produits : prix d'achat, prix de vente et quantité en stock.
- Ventes : enregistrement, déduction automatique du stock, vente à crédit facultative et historique.
- Dettes : ajout et remboursements partiels.
- Fournisseurs : carnet de contacts.
- Consignes : sorties et retours de bouteilles.

## Installation avec Android Studio
1. Décompresser `BoissonStockPro.zip`.
2. Installer Android Studio.
3. Ouvrir le dossier `BoissonStockPro` avec **File > Open**.
4. Attendre la synchronisation Gradle. Une connexion Internet est nécessaire la première fois pour télécharger les outils Android.
5. Utiliser JDK 17 (fourni par les versions récentes d'Android Studio).
6. Connecter un téléphone Android avec le débogage USB activé, ou lancer un émulateur.
7. Cliquer sur **Run** (triangle vert).

## Générer l'APK
Dans Android Studio : **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
Le fichier est normalement créé dans `app/build/outputs/apk/debug/app-debug.apk`.

## Limites de cette première version
- Les données sont stockées sur le téléphone. Désinstaller l'application peut les supprimer.
- Pas de synchronisation entre plusieurs téléphones.
- Pas encore d'export PDF/Excel ni d'impression de reçus.
- Le bénéfice est brut : il ne déduit pas les loyers, salaires, transport ou autres charges.
- Le suivi des bouteilles consignées est un registre indépendant du stock des boissons.
