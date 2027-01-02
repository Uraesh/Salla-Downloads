# Salla : Windows x64

Distribuez vos supports de cours en Wi-Fi local sans compte distant et sans Internet pendant la séance, sur un réseau préparé.

## Version publique 0.1.2

**[Télécharger l'installateur Windows (.exe)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla-Setup.exe)**

[EXE portable](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla.exe) · [Guide Windows 11 et Android 0.1.2 (PDF)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla-Windows-Android.pdf) · [Pack portable et installateur (ZIP)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/Salla-Windows-x64.zip) · [Empreintes SHA-256](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.2/SHA256SUMS)



## Préversion Windows x64 0.2.0

**[Télécharger le portable 0.2.0 (ZIP, 7,5 Mo)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.2.0-preview.1/Salla-0.2.0-preview-Windows-x64.zip)**

[Guide d'utilisation 0.2.0 (PDF)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.2.0-preview.1/Guide-Salla.pdf) · [Empreintes SHA-256](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.2.0-preview.1/SHA256SUMS) · [Notes de préversion](https://github.com/Uraesh/Salla-Downloads/releases/tag/v0.2.0-preview.1)

Un seul portable permet de choisir le mode Enseignant ou Étudiant. Cette préversion non signée est destinée aux essais Windows x64, avec WebView2. Elle ne remplace pas la version stable 0.1.2. Les essais physiques sur plusieurs appareils restent à compléter; ne contournez aucun avertissement du système ou du navigateur.

## Mise à jour

Pour passer de 0.1.0 ou 0.1.1 à 0.1.2, fermez Salla et lancez le nouvel installateur sans désinstaller. Pour les versions suivantes, terminez la séance et cliquez sur **Mettre à jour** dans le lanceur. La recherche sur GitHub nécessite Internet. Les EXE ne sont pas signés avec Authenticode.

Salla propose une CA locale ou un profil HTTPS institutionnel avec DNS préparé. Testez votre réseau et vos téléphones avant la séance.

Captures de Salla 0.1.2 lors des essais Chromium sur Windows 11. QR de démonstration en boucle locale, séance terminée. Aucun appareil mobile physique n'a été utilisé.

![Console enseignant](images/console.png)

| Projection en salle | Vue étudiante |
| --- | --- |
| ![QR code et code de séance](images/projection.png) | ![Fichier de démonstration vérifié](images/etudiant.png) |

## Première utilisation

1. Récupérez les fichiers avant de passer hors ligne. Sur le PC Windows x64, vérifiez que WebView2 est disponible.
2. Ouvrez **Salla-Setup.exe** si le kit contient un installateur, consultez la licence et suivez l'assistant. Retrouvez Salla et le guide dans le menu Démarrer. Pour la version portable, extrayez le ZIP et ouvrez directement Salla.exe.
3. Connectez les appareils au même réseau préparé. Suivez le guide de la version reçue pour vérifier le profil TLS, préparer la confiance et utiliser l'adresse HTTPS du QR. Ne partagez aucune clé privée.
4. Créez une séance, importez les fichiers et montrez le QR aux étudiants. Gardez Salla ouvert.
5. En cas de fichier vide ou inaccessible, cliquez sur **Choisir à nouveau** et sélectionnez une copie disponible sur votre PC.

Ne contournez pas les protections du système ou du navigateur. Vérifiez les empreintes du kit reçu dans PowerShell, par exemple `Get-FileHash .\Salla.exe`, et comparez-les avec la référence du même kit obtenue par un canal de confiance. Vérifiez le statut Authenticode avec `Get-AuthenticodeSignature .\Salla.exe`. Une empreinte confirme l'intégrité par rapport à la référence, pas l'identité de l'éditeur.

## Droits

© 2026 Uraesh. Utilisation gratuite. Vous pouvez partager gratuitement le ZIP ou l'installateur officiel complet et intact, y compris par USB. La revente et la modification nécessitent une autorisation écrite, sous réserve de la loi et des licences tierces. Voir la [licence](LICENSE.txt). Les enseignants et étudiants conservent leurs droits sur les contenus de cours.

Pour une demande d'autorisation ou un problème, ouvrez une [demande sur le dépôt officiel](https://github.com/Uraesh/Salla-Downloads/issues). Ne publiez aucun jeton, clé privée ou document de cours confidentiel.
