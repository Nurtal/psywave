# PsyWave

## Overview
Ce programme est un analyseur de fichier audio, il construit un embedding à partir d'une decomposition par wavelet de d'enregistrements audio de conversation lors d'un entretien psychatrique.
le but est de pouvoir obtenir une stratification de ces discours, en identifiant des clusters, les caractéristiques de ces clusters afin de produire d'outil d'aide au diagnostic pour le praticien hosptalier
Le programme est écrit en python

## Step 1 - Embedding
Construire une representation des discours à partir de leurs décomposition en wavelet / scatering transform 

## STep 2 - Clustering
REgrouper les groupes de discours qui se ressemble dans cet espace de représentation

## Step 3 - Annotation
Identifier les structures clés qui definissent la composition des clusters

## Step 4 - Visualisation
Developper une visualisation des clusters, essayer plusieurs approches, plusieurs technos (page web statique, animation gensim ...)
