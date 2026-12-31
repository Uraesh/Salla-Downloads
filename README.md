# Salla · Windows x64

Distribuez vos supports de cours en Wi-Fi local sans compte et sans Internet pendant la séance.

**[Télécharger l’installateur Windows (.exe)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.1/Salla-Setup.exe)**

[EXE portable](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.1/Salla.exe) · [Guide Windows 11 et Android (PDF)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.1/Salla-Windows-Android.pdf) · [Pack portable et installateur (ZIP)](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.1/Salla-Windows-x64.zip) · [Empreintes SHA-256](https://github.com/Uraesh/Salla-Downloads/releases/download/v0.1.1/SHA256SUMS)

![Console enseignant](images/console.png)

| Projection en salle | Vue étudiante |
| --- | --- |
| ![QR code et code de séance](images/projection.png) | ![Guide téléchargé et intégrité vérifiée](images/etudiant.png) |

Captures de Salla 0.1.1 dans Edge sur Windows 11. Le QR code correspond à une séance locale de démonstration terminée.

## Première utilisation

1. Récupérez les fichiers avant de passer hors ligne. Sur le PC Windows x64, vérifiez que WebView2 est disponible.
2. Ouvrez **Salla-Setup.exe**, consultez la licence et suivez l’assistant. Retrouvez Salla et le guide dans le menu Démarrer. Pour utiliser la version portable, ouvrez directement Salla.exe ou extrayez le ZIP.
3. Connectez les appareils au même réseau. Suivez le guide pour vérifier puis approuver le certificat local. Ne partagez aucune clé privée.
4. Créez une séance, importez les fichiers et montrez le QR aux étudiants. Gardez Salla ouvert.

**Pilote 0.1.1** · La capacité Wi-Fi et la compatibilité des appareils sont à vérifier en salle. Cette version ne porte pas de signature Windows Authenticode. Ne contournez pas les protections du système. Dans PowerShell, comparez le résultat de `Get-FileHash .\Salla-Setup.exe` à la valeur publiée dans SHA256SUMS. Une empreinte vérifie l’intégrité du fichier par rapport à la référence.

## Nouveautés du pilote

La console s’ouvre dans le navigateur par défaut. Le logo S et le thème sont harmonisés. En cas de fichier vide ou inaccessible, cliquez sur **Choisir à nouveau** et sélectionnez une copie disponible sur votre PC.

## Droits

© 2026 Uraesh. Utilisation gratuite. Vous pouvez partager gratuitement le ZIP ou l’installateur officiel complet et intact, y compris par USB. La revente et la modification nécessitent une autorisation écrite, sous réserve de la loi et des licences tierces. Voir la [licence](LICENSE.txt). Les enseignants et étudiants conservent leurs droits sur les contenus de cours.

Pour une demande d’autorisation ou un problème, ouvrez une [demande sur le dépôt officiel](https://github.com/Uraesh/Salla-Downloads/issues). Ne publiez aucun jeton, certificat privé ou document de cours confidentiel.
