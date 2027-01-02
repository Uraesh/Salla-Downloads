# Salla

Distribuez vos supports en Wi-Fi local, sans compte distant et sans Internet pendant la séance, sur un réseau compatible.

## Préversion Windows x64 0.2.0

**[Télécharger Salla 0.2.0 (ZIP portable, 7,5 Mo)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.2.0-preview.1/Salla-0.2.0-preview-Windows-x64.zip)**

**[Consulter le nouveau guide illustré 0.2.0 (PDF)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.2.0-preview.1/Guide-Salla.pdf)**

[Empreintes SHA-256](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.2.0-preview.1/SHA256SUMS) · [Notes de préversion](https://github.com/Uraesh/Salla-Downloads/releases/tag/v0.2.0-preview.1)

### Commencer en trois étapes

1. Extrayez le ZIP complet. Le nouveau guide PDF est déjà à l'intérieur. Ouvrez Salla.exe sur un PC Windows x64 équipé de WebView2.
2. Choisissez **Créer une séance** ou **Rejoindre une séance**. Sur PC, les deux parcours natifs ne nécessitent aucune installation manuelle de certificat ni commande PowerShell pour l'utilisation ordinaire.
3. Connectez les appareils au même Wi-Fi local et suivez le guide. Un Wi-Fi temporaire peut être créé si le matériel Windows le permet.

Sur téléphone, l'accès par navigateur nécessite une connexion HTTPS de confiance préparée. Ne poursuivez jamais en cas d'alerte de sécurité.

Cette préversion non signée est destinée aux essais et aux retours utilisateurs. La version stable 0.1.2 reste disponible séparément. Les essais physiques multiappareils restent à compléter.

### Aperçu de Salla 0.2.0

Les captures présentent l'interface de démonstration de la préversion. Les données, les codes et les QR sont fictifs.

**Accueil : une seule application, deux parcours.**

<p align="center">
  <img src="images/lanceur.png" alt="Accueil de Salla 0.2.0 : créer ou rejoindre une séance" width="740">
</p>

| Création de séance | Console enseignant |
| :---: | :---: |
| <img src="images/nouvelle-session.png" alt="Création de séance dans Salla" width="420"> | <img src="images/console.png" alt="Console enseignant et partage des supports" width="420"> |

| Mode projection | Espace étudiant |
| :---: | :---: |
| <img src="images/projection.png" alt="Projection des informations de connexion fictives" width="560"> | <img src="images/etudiant.png" alt="Espace étudiant simulé sur mobile" width="210"> |

## Version stable 0.1.2

Les liens et le guide ci-dessous concernent uniquement l'ancienne version.

**[Télécharger l'installateur Windows (.exe)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla-Setup.exe)**

[EXE portable](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla.exe) · [Guide Windows 11 et Android 0.1.2 (PDF)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla-Windows-Android.pdf) · [Pack portable et installateur (ZIP)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla-Windows-x64.zip) · [Empreintes SHA-256](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/SHA256SUMS)

### Installation et mise à jour de la 0.1.2 uniquement

Pour passer de 0.1.0 ou 0.1.1 à 0.1.2, fermez Salla et lancez le nouvel installateur sans désinstaller. La recherche de mises à jour depuis le lanceur nécessite Internet. La préversion 0.2.0 se télécharge séparément via les liens ci-dessus. Les EXE ne sont pas signés avec Authenticode.

Salla propose une CA locale ou un profil HTTPS institutionnel avec DNS préparé. Testez votre réseau et vos téléphones avant la séance.

### Première utilisation de la 0.1.2

1. Récupérez les fichiers avant de passer hors ligne. Sur le PC Windows x64, vérifiez que WebView2 est disponible.
2. Ouvrez **Salla-Setup.exe** si le kit contient un installateur, consultez la licence et suivez l'assistant. Retrouvez Salla et le guide dans le menu Démarrer. Pour la version portable, extrayez le ZIP et ouvrez directement Salla.exe.
3. Connectez les appareils au même réseau préparé. Suivez le guide de la version reçue pour vérifier le profil TLS, préparer la confiance et utiliser l'adresse HTTPS du QR. Ne partagez aucune clé privée.
4. Créez une séance, importez les fichiers et montrez le QR aux étudiants. Gardez Salla ouvert.
5. En cas de fichier vide ou inaccessible, cliquez sur **Choisir à nouveau** et sélectionnez une copie disponible sur votre PC.

Ne contournez pas les protections du système ou du navigateur. Vérifiez les empreintes du kit reçu dans PowerShell, par exemple `Get-FileHash .\Salla.exe`, et comparez-les avec la référence du même kit obtenue par un canal de confiance. Vérifiez le statut Authenticode avec `Get-AuthenticodeSignature .\Salla.exe`. Une empreinte confirme l'intégrité par rapport à la référence, pas l'identité de l'éditeur.

## Droits

© 2026 Uraesh. Utilisation gratuite. Vous pouvez partager gratuitement le ZIP ou l'installateur officiel complet et intact, y compris par USB. La revente et la modification nécessitent une autorisation écrite, sous réserve de la loi et des licences tierces. Voir la [licence](LICENSE.txt). Les enseignants et étudiants conservent leurs droits sur les contenus de cours.

Pour une demande d'autorisation ou un problème, ouvrez une [demande sur le dépôt officiel](https://github.com/Uraesh/Salla-Downloads/issues). Ne publiez aucun jeton, clé privée ou document de cours confidentiel.
