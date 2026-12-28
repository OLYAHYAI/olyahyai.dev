---
title: "TP Sysmon : valider et ajuster une configuration en rejouant des actions connues"
slug: "sysmon-tuning-valider-config"
date: 2026-10-12
weight: 6
summary: "Rejouer des actions connues sur un serveur Windows pour vérifier quels événements Sysmon arrivent dans Wazuh, puis ajuster la configuration : règle DNS manquante, bruit réduit de 11 événements à 0 en 30 secondes."
tags: ["Sysmon", "Wazuh", "Détection", "Tuning"]
stack: ["Sysmon", "Wazuh", "Windows Server", "PowerShell"]
---

## Le contexte

Un TP Sysmon sur un serveur Windows Server 2022 du labo, avec Sysmon 15.22 (schéma 4.91) et la collecte Wazuh déjà active. L'objectif : générer des événements réels, vérifier qu'ils remontent dans le SIEM, puis ajuster la configuration pour garder le signal utile.

## Démarche

- **Sauvegarde d'abord** : la configuration d'origine est copiée, avec un hash identique, avant toute modification. Une commande suffit pour la restaurer.
- **Une action, un événement attendu** : chaque exercice (processus, connexion réseau, fichier, clé de registre, flux `Zone.Identifier`, clé `Run`) est rattaché à l'ID d'événement Sysmon qu'il doit produire.
- **Tuning documenté** dans une seconde configuration : ajout des règles manquantes, une exclusion étroite, un événement désactivé.

| Action | Événement observé |
|---|---|
| `cmd /c whoami`, `powershell Get-Date` | EID 1 : image, ligne de commande, parent, utilisateur |
| Connexion HTTPS depuis PowerShell | EID 3 ; EID 22 absent avec la configuration de départ |
| Création de fichiers | EID 11 |
| Clé de registre créée puis modifiée | EID 12 et 13 |
| Flux `Zone.Identifier` | EID 15 |
| Clé `Run` ajoutée puis supprimée (T1547.001) | EID 13 puis EID 12 `DeleteValue` |

## Ce que le test a révélé

- Les requêtes DNS n'étaient **pas journalisées** avec la configuration de départ, faute de règle `DnsQuery`. Elles apparaissent (4 événements) après ajout de la règle.
- L'EID 5 (fin de processus) produisait **11 événements en 30 secondes** sans valeur pour l'exercice : désactivé, il en produit 0.
- Une chaîne d'administration automatisée générait du bruit sur l'EID 1 : exclue par une condition volontairement étroite sur le processus parent, pour ne pas masquer autre chose.
- Les événements remontent bien dans Wazuh, par exemple les règles 92203 (niveau 6, exécutable créé par PowerShell) et 92212 (niveau 14).

## Limite constatée

Le simulateur d'événements Sysmon (version 0.2, publication officielle) a été **bloqué et mis en quarantaine par Defender** avant de produire ses événements. L'exécution d'un test réseau n'a généré aucun EID 3 : le port et le processus sortaient du filtre de la configuration. Ce n'est donc pas un résultat de détection, seulement l'observation que le filtre était plus strict que le scénario.

## Non réalisé

Le volet avec une machine d'attaque, le test de macro Word et l'exercice sur une autre distribution n'ont pas été faits dans cette session, faute de machine ou de logiciel disponible. Le nettoyage final a été laissé volontairement pour permettre les captures d'écran.

## À retenir

Une configuration Sysmon se valide en rejouant des actions connues et en comptant les événements, pas en la lisant. Chaque réglage (règle ajoutée, exclusion, événement coupé) est ici justifié par une observation chiffrée.
