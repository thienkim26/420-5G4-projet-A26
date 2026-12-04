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

* **hydra (ou hydra-editor)** : la page web contenant l'éditeur de code.

* **hydra-synth** : le « moteur » qui traite votre code Hydra et produit du code GLSL (shaders). C'est le cœur technique, distribué aussi comme module npm autonome.

* **hydra-server** : un programme backend pour la signalisation (signaling) et le stockage de la galerie.

* **l10n** : les fichiers de traduction de l'interface.

##### Modèle modulaire : sources -> transformations -> sortie

La logique de programmation suit le paradigme modulaire: au lieu de connecter des modules avec des câbles, on connecte des fonctions JavaScript avec des points et des appels; les arguments numériques jouent le rôle des boutons (knobs) des modules.

1. **Une source** générant un signal vidéo : `osc()`, `shape()`, `noise()`.

2. **Des transformations** de géométrie de couleur: `.rotate()`, `.kaleid()`, `.pixelate()`.

3. **Une sortie** : `.out()`, qui connecte la chaine à l'écran

</div>

### Deuxième prompt : Dépôt GitHub

*Prompt emvoyé :*

> *Quel est l'état actuel des dépôts GitHub Officiels d'Hydra et quelles sont les mises à jour récentes?*

<div style="background-color: rgba(139, 92, 246, 0.12); padding: 20px">

**Réponse de Perplexity :**

Les résultats ne permettent pas de répondre précisément : aucun dépôt officiel de l'éditeur visuel Hydra d'Olivia Jack (hydra-synth/hydra) n'apparaît avec des mises à jour récentes. Les résultats concernent d'autres projets portant le même nom, comme hydralauncher, ory/hydra ou NixOS/hydra.

Pour l'état réel du projet, il faudrait consulter directement l'organisation GitHub hydra-synth/hydra et son dépôt hydra-synth, car je n'ai pas pu vérifier leurs dates de commit ou leurs versions récentes.
</div>


___

### L'analyse de Perplexity

La réponse de Perplexity à la question que je lui ai posée, explique bien en général la base et la structure d'Hydra d'Olivia Jack. Les explications sont simples et listent efficacement les différents dépôts (la structure) pour mieux développer le JavaScript ainsi que la logique modulaire (sources, transformations et sortie) de son fonctionnement. De plus, comme les pages consultées affichent leur date de dernière mise à jour, l'IA s'appuie bien sur les informations les plus récentes du site officiel d'Olivia Jack.

Par contre, la réponse reste assez de base sur le fonctionnement de WebGL et ne donne pas d'exemple. Il faut donc aller voir la documentation pour avoir d'autres détails (comme d'autres fonctions, variables et paramètres) et le dépôt `hydra-synth` pour mieux comprendre les détails.