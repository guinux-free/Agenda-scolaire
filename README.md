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

**Mettre à jour** : fermez l'agenda et remplacez seulement le fichier `Agenda.exe`, sans supprimer le dossier où il se
trouve : les devoirs peuvent y être rangés aussi. Ils ne sont pas touchés.

## Bon à savoir

- Les devoirs restent sur l'ordinateur, dans `%LOCALAPPDATA%\Agenda`.
- L'analyse d'une note en langage naturel est facultative. Elle demande une clé API Claude (payante) ou Gemini, à coller
  dans les paramètres. À chaque analyse, l'agenda envoie à Anthropic ou à Google le texte de la note, la date du jour, la
  liste des matières et les cours des deux semaines à venir. Il ne se connecte à rien d'autre.
- La clé API est gardée en clair sur l'ordinateur : créez-en une réservée à cet usage, avec un plafond de dépense.

## Conditions

Agenda scolaire est **mis à disposition gratuitement**, tel quel. **Nous déclinons toute responsabilité** quant à son
utilisation et aux problèmes qui pourraient être rencontrés avec le programme (devoir oublié, perte de données, frais
d'API…). Voir [LICENCE.md](LICENCE.md).

Agenda scolaire n'est ni édité ni approuvé par Anthropic ou Google. Il s'appuie sur des logiciels libres (Tauri, SQLite,
rusqlite, ureq…) : leurs licences sont reproduites dans [AVIS-TIERS.txt](AVIS-TIERS.txt).
