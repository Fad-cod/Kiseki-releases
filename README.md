# Kiseki releases

Canal public de mise a jour de Kiseki. Le code source reste prive :
https://github.com/Fad-cod/Kiseki

## Contenu publie

- `latest.json` : version disponible, taille et SHA-256 de l'APK.
- `Kiseki-v<version>.apk` : APK Android obfusquee et signee.
- `origins.json` : domaines Anime-Sama autorises (configuration OTA).

L'application verifie le SHA-256 (anti-corruption) puis fait valider la
signature Android par le systeme avant installation. Une APK signee par un
autre certificat est refusee. Aucun telechargement automatique : l'accord de
l'utilisateur est toujours demande.
