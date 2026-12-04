+++
title = "Veille technologique"
weight = 1
+++

# Live-coding graphique avec Hydra

## Premier prompt LLM utilisé

Pour mettre à jour mes connaissances sur le sujet, j'ai choisi d'utiliser l'outil **Perplexity** afin de comparer ses réponses avec une recherche manuelle directe dans des sites web officiels d'Olivia Jack et d'autres sites web utiles.

**Perplexity** *(version 2.106.0)* est utilisé en mode de recherche web. C'est un moteur de recherche avec modèle LLM.

### Premier Prompt : Architecture

**Prompt envoyé :**

> *Comment fonctionne l'architecture technique d'Hydra d'Olivia Jack?*

<div style="background-color: rgba(139, 92, 246, 0.12); padding: 20px">

**Réponse de Perplexity :**

L'architecture technique d'Hydra repose sur un moteur JavaScript qui compile du code en shaders GLSL/WebGL, organisé en chaînes de fonctions inspirées des synthétiseurs modulaires analogiques.

##### Vue d'ensemble

* Hydra est un synthétiseur vidéo programmable en direct (« live code-able video synth ») qui s'exécute directement dans le navigateur.

*  Écrit en JavaScript et compile vers WebGL sous le capot

* La syntaxe s'inspire de la synthèse modulaire analogique, où l'enchaînement de transformations génère le résultat visuel

##### Structure logicielle : quatre dépôts

Hydra est composé principalement de quatre dépôts: 

* hydra (ou hydra-editor) : la page web contenant l'éditeur de code.

* hydra-synth : le « moteur » qui traite votre code Hydra et produit du code GLSL (shaders). C'est le cœur technique, distribué aussi comme module npm autonome.

* hydra-server : un programme backend pour la signalisation (signaling) et le stockage de la galerie.

* l10n : les fichiers de traduction de l'interface.

##### Modèle modulaire : sources -> transformations -> sortie

La logique de programmation suit le paradigme modulaire: on connecte des fonctions JavaScript avec des points et des appels; les arguments numériques jouent le rôle des boutons (knobs) des modules.

1. **Une source** générant un signal vidéo : `osc()`, `shape()`, `noise()`.

2. **Des transformations** de géométrie de couleur: `.rotate()`, `.kaleid()`, `.pixelate()`.

3. **Une sortie** : `.out()`, qui connecte la chaine à l'écran

</div>


