+++
title = "Notes de cours"
weight = 2
+++

# Hydra

## Introduction

### Live Coding

Le **live coding** consiste à écrire, modifier et exécuter du code **en temps réel**, souvent devant d'autres personnes, pendant que le résultat est déjà en train de tourner ou de jouer. Par exemple, lors d'un entretien d'embauche, une entreprise peut demander à un candidat de coder en direct pour voir si la personne correspond au profil recherché.

#### Types

Le *live coding* ne se limite pas seulement au recrutement dans une entreprise. Il peut aussi être utilisé pour la création artistique en temps réel, comme la *musique algorithmique*, les *arts visuels* et l'*audiovisuel*. C'est la rencontre entre un programmeur et un artiste passionné par la création visuelle en direct (ou en ligne).

**Le *live coding* graphique** est le sujet qui va nous intéresser ici.

Il s'agit d'écrire et de modifier du code en temps réel pour générer et animer de l'art visuel, à l'aide de formes 2D, de géométries 3D, de *shaders* ou d'effets visuels. C'est une approche qui permet de voir immédiatement l'impact de chaque ligne de code sur l'image à l'écran.

> Voici un exemple, par Rangga Purnama Aji

![Image du live coding graphics](../../../../images/hydraEx.png)

## Hydra

Hydra est un outil, où on va codé le graphique.

### Qu'est-ce que Hydra?

Olivia Jack est la créatrice de ce genre de live coding, où elle s'est inspiré du synthèse modulaire analogique.
Hydra est un live coding video synth, qui roule directement sur un navigateur. C'est écrit en JavaScript et compilé à WebGL. 

> Voici une image du Sanding Image Processor (synthèse modulaire analogique) qu'Olivia Jack s'est inspiré de

![Image du Sanding Image Processor](../../../../images/SIP.jpg)

Le synthèse modulaire analogique est une vidéo synthèse, inventer par Dan Sandin.
Il prend des signals des vidéos, les mélanges et les modifies ensemble similaire au *Moog synthesizer* (création des sons de formes, connecté par des cordons de brassage.). En utilisant des cordons de brassage, il connect les modules séparés pour produire à temps réel une vidéo avec des effets de complexité. Mais en Hydra, la connection entre les fonction en JavaScript se fait avec des points et des appels.

## Sources

- https://hydra.ojack.xyz/hydra-docs/#/
- https://hydra.ojack.xyz/hydra-docs-v2/
- https://hydra.ojack.xyz/functions/#functions/initVideo/0