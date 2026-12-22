# Parcours GPT-2 · cours rédigés et notebooks de TP

**Par où commencer : ouvre d'abord `pdf/00_Guide_de_demarrage.pdf`.** Il donne l'ordre exact (lire, exécuter, regarder, coder, se tester), la semaine type et un tableau des 8 semaines à cocher.

Le planning complet (cours, liens, semaine par semaine) est dans le document « Parcours : coder un GPT-2 de A à Z en 8 semaines ».

| Semaine | Cours rédigé | TP | Contenu du TP |
|---|---|---|---|
| 1 | COURS01_algebre_lineaire_numpy.ipynb | TP01_numpy_algebre.ipynb | matmul, broadcasting, softmax, entropie croisée, einsum |
| 2 | COURS02_derivees_backprop.ipynb | TP02_micrograd.ipynb | autodiff scalaire, MLP, boucle d'entraînement |
| 3 | COURS03_probabilites_modele_langage.ipynb | TP03_bigramme_probas.ipynb | entropie, KL, perplexité, modèle bigramme |
| 4 | COURS04_mlp_backprop_tenseurs.ipynb | TP04_mlp_backprop_manuel.ipynb | backward manuel sur tenseurs, vérifié contre PyTorch |
| 5 | COURS05_tokenisation_bpe.ipynb | TP05_tokenizer_bpe.ipynb | tokenizer BPE niveau octet + regex GPT-2 |
| 6 | COURS06_attention.ipynb | TP06_attention.ipynb | LayerNorm, GELU, attention multi-têtes, bloc, mini-GPT NumPy |
| 7 | COURS07_architecture_gpt_entrainement.ipynb | TP07_gpt_entrainement.ipynb | GPT-2 en PyTorch, AdamW, LR cosinus, entraînement Shakespeare |
| 8 | COURS08_generation_sampling.ipynb | TP08_generation_gpt2.ipynb | température, top-k, top-p, perplexité, vrais poids GPT-2 |
| fil rouge | | TP_entretien_exercices.ipynb | 12 exercices chronométrés type entretien |

## Cours en PDF
Le dossier `pdf/` contient les 8 cours mis en page façon beau livre : couverture, plan, figures, formules clés, encadrés « À toi », « L'essentiel » et auto-évaluation.

Version densifiée (17 décembre 2026) : chaque cours fait maintenant 14 à 27 pages au lieu de 6 à 8. Chaque notion est expliquée en mots, calculée à la main sur de petits nombres, puis codée, avec des questions « À toi » à prédire avant de lire la réponse. Compte 3 h à 4 h 30 par cours.

Énoncés précis (17 décembre 2026) : dans chaque TP, avant chaque fonction ou classe à écrire, un encadré « 📋 Énoncé précis » dit ce qu'elle reçoit, ce qu'elle doit faire étape par étape, ce qu'elle renvoie, avec un petit exemple du résultat attendu (78 encadrés au total, exemples vérifiés contre les corrigés).
- `pdf/00_Guide_de_demarrage.pdf` : le guide pas à pas, à lire en premier (5 pages).
- `pdf/Parcours_GPT2_cours_complet.pdf` : le recueil des 8 cours (147 pages, sommaire et signets cliquables).
- `pdf/COURS01_...pdf` à `pdf/COURS08_...pdf` : un fichier par cours, pratique à imprimer semaine par semaine.

Le texte, le code et les sorties sont ceux des notebooks de cours. Lis le PDF pour comprendre, ouvre le notebook pour exécuter et modifier le code.

## Comment travailler
0. Lis d'abord le cours de la semaine (PDF ou notebook, en exécutant ses cellules) : il suffit pour faire le TP. Les vidéos listées dans le document sont un complément.
1. Ouvre le notebook de TP (Jupyter, VS Code ou Colab : Fichier › Importer le notebook).
2. Remplace chaque `raise NotImplementedError` par ton code.
3. Exécute la cellule `# TEST` juste en dessous : elle doit afficher ✅, sinon elle dit ce qui ne va pas. Il y en a une après chaque fonction à écrire, et une par méthode pour les classes (103 tests sur les 9 TP).
4. Bloqué ? Déplie les indices 💡 un par un sous l'exercice.
5. Toujours bloqué après 30 minutes ? Regarde `solutions/`, puis referme et recode de mémoire.

## Installation locale
```
pip install numpy torch regex matplotlib jupyter transformers tiktoken
```
Les TP03, TP04, TP05 et TP07 téléchargent leurs données (names.txt, tinyshakespeare) au premier lancement. Le TP08 a besoin du fichier `tp07_shakespeare.pt` produit par le TP07 (copie-le à côté) et télécharge les poids GPT-2 (≈ 550 Mo).

## Validation
Tous les cours et toutes les solutions ont été exécutés de bout en bout (Python 3.13, NumPy 2.5, PyTorch 2.15, CPU) : tous les tests passent.
Résultats de référence : TP03 NLL bigramme 2,45 · TP04 val 2,11 (60 000 itérations) · TP07 val 1,57 (3 000 itérations, ≈ 5 min CPU) · TP08 logits identiques à Hugging Face (écart 2e-7).
Seule la toute dernière cellule du TP08 (téléchargement réel de GPT-2 124M) n'a pas pu tourner ici faute d'accès réseau à Hugging Face ; le chargement des poids est vérifié sur un GPT-2 aléatoire.
