---
title: "Panne NVRAM UEFI : lectures fiabilisées, analyse de cause et supervision"
slug: "panne-nvram-uefi-supervision"
date: 2026-11-13
weight: 7
summary: "Relire une puce BIOS jusqu'à obtenir deux dumps identiques, montrer que la NVRAM UEFI est saturée par les écritures du firmware, puis ajouter un script de supervision à seuils mesurés."
tags: ["UEFI", "Forensique", "Supervision"]
stack: ["flashrom", "Python", "systemd", "Proxmox Backup Server"]
---

## Le contexte

Un PC sous Proxmox Backup Server, dans le homelab, tombait en panne de façon récurrente : la carte mère ne démarrait plus correctement. La piste : la NVRAM UEFI, la zone de la puce BIOS qui stocke les variables du firmware, serait saturée. Pour le vérifier, la puce a été lue directement avec flashrom, sans pince, puis analysée.

## Une lecture d'abord fiabilisée

- Les deux premières lectures de la puce n'étaient pas identiques : la quasi-totalité des erreurs étaient des « 1 lus comme 0 », signe d'un signal faible ou d'un bus perturbé. Elles ont été écartées comme **non fiables**.
- Après retrait de la pile CMOS et débranchement du chargeur du PC portable (en plus du cordon secteur de l'alimentation), deux lectures successives sont devenues identiques.
- Comparée à l'image BIOS officielle, la puce ne diffère que par la région ME (écrite en fonctionnement, normal), la NVRAM et 9 octets isolés. Le **code BIOS est intact**.

## Ce que montre la NVRAM

| Mesure | Image 2209 neuve | Panne du 10/11 | Panne du 13/11 |
|---|---|---|---|
| Remplissage des deux magasins | 11,2 % / 0 % | 99 % / 84 % | 93 % / 94 % |
| Journaux de plantage (dump-type) | 0 | 162 | 0 |
| Setup réécrit | 0 fois | non mesuré | 21 fois |

Le 13/11, la NVRAM compte 386 entrées. Les plus réécrites sont les variables de Setup (19 fois), les réglages OCMR (3 fois) et les données d'entraînement mémoire (3 fois).

## Ce qui en ressort

- La panne du 10/11 était liée aux journaux de plantage du noyau (efi_pstore). **Celle du 13/11 ne l'est pas** : la saturation vient des écritures du firmware lui-même.
- L'hypothèse retenue, à vérifier : des extinctions forcées pendant des écritures laissent les deux magasins pleins, et le firmware ne sait plus récupérer.
- Le plantage du 12/11 n'a laissé aucune trace : plutôt un gel matériel (mémoire, alimentation ou NVMe) qu'un kernel panic.

## Une supervision pour ne plus la découvrir trop tard

Un petit script, `nvram-watch`, relit la zone BIOS avec flashrom, analyse la NVRAM et écrit « OK » ou « ALERTE » dans le journal système. Il s'exécute 10 minutes après chaque démarrage, puis une fois par jour, via un timer systemd. Les seuils d'alerte :

- un magasin rempli à plus de 50 % ;
- Setup réécrit plus de 4 fois ;
- au moins un démarrage raté enregistré ;
- au moins un journal de plantage ;
- un en-tête de variable corrompu.

Les valeurs des deux pannes servent de référence : l'état du 13/11 déclencherait plusieurs alertes, l'image neuve aucune.

## Limites

La cause racine n'est pas démontrée : l'hypothèse des extinctions forcées reste à vérifier, et le script détecte la saturation sans la corriger. Les conclusions du premier jeu de lectures sont volontairement exclues, car ces lectures étaient peu fiables.

## À retenir

Avant d'analyser une puce, il faut s'assurer que la lecture est répétable : deux dumps identiques valent mieux qu'un seul « probable ». Et une panne qu'on ne sait pas encore expliquer peut déjà être surveillée avec des seuils mesurés.
