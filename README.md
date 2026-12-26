# Agenda scolaire

Un agenda pour noter et suivre ses devoirs sur un ordinateur Windows : liste du jour, emploi du temps de la semaine
(semaines A et B), et saisie en langage naturel si l'on a une clé API.

> **Préversion.** Seul le programme est publié ici, pas son code source.

## Installer

1. Téléchargez `Agenda.exe` dans la page [Releases](../../releases) et rangez-le dans un dossier de votre ordinateur.
2. Lancez-le : il n'y a pas d'installation.

Il faut Windows 11, en 64 bits (Windows 10 n'a pas été essayé).

**Windows affiche « Windows a protégé votre ordinateur » ?** Le programme n'est pas signé par un certificat payant :
cliquez sur « Informations complémentaires », puis « Exécuter quand même ».

**Mettre à jour** : fermez l'agenda et remplacez `Agenda.exe`. Les devoirs ne sont pas touchés.

## Bon à savoir

- Les devoirs restent sur l'ordinateur, dans `%LOCALAPPDATA%\Agenda`.
- L'analyse d'une note en langage naturel est facultative. Elle demande une clé API Claude (payante) ou Gemini, à coller
  dans les paramètres ; le texte de la note est alors envoyé à Anthropic ou à Google. L'agenda ne se connecte à rien
  d'autre.
- La clé API est gardée en clair sur l'ordinateur : créez-en une réservée à cet usage, avec un plafond de dépense.
