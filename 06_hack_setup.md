# Setup — Architecture & squelette
> Fiche 06 · Setup · ~1h15 (enveloppe max)

## 1. Objectif

Sur les 12h du hackathon, le Setup utilise ~1h15. Il doit donc permettre de **vérifier que le MVP peut être construit et intégré** : architecture décidée, squelette partagé qui démarre, premier parcours connecté fonctionnel (même avec des simulations), risque technique principal testé, tâches attribuées avec leurs interfaces.

« Afficher quelque chose » ne suffit pas. L'objectif est de prouver que la structure choisie permet de réaliser le parcours.

## 2. Livrables attendus en fin de Setup

- Architecture minimale retenue et documentée.
- Squelette partagé, reproductible sur une seconde machine.
- Un parcours connecté minimal fonctionnel — les simulations sont acceptées, mais elles doivent être clairement identifiées.
- Risque technique principal testé ; solution de secours définie si nécessaire.
- Tâches attribuées avec leurs interfaces et critères de validation.

Ce que « parcours connecté minimal » signifie selon le type de projet :

| Type de projet                        | Résultat attendu                                                                                       |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Application avec interface et backend | Une action utilisateur appelle le backend et affiche une réponse structurée, éventuellement simulée.  |
| Traitement documentaire               | Un fichier d'exemple traverse les principales étapes et produit une sortie minimale.                  |
| Comparaison de données                | Un petit échantillon local est chargé et présenté dans le format attendu.                             |

## 3. Déroulé indicatif

| Durée      | Priorité                                                                                        |
| ---------- | ----------------------------------------------------------------------------------------------- |
| **~10 min** | Confirmer l'architecture minimale, les interfaces entre composants et les responsabilités.      |
| **~25 min** | Créer et partager le squelette ; tester en parallèle la dépendance la plus risquée.             |
| **~25 min** | Faire fonctionner un premier parcours connecté avec des données préparées.                      |
| **~15 min** | Vérifier sur une seconde machine, intégrer les premiers éléments, préparer les tâches suivantes.|

Total ~1h15. C'est une enveloppe maximale : une équipe prête plus tôt commence les fonctionnalités sans attendre la fin du Setup.

La préparation des données, les maquettes et le scénario de démonstration n'ont pas à attendre qu'un problème local d'installation soit résolu.

## 4. Actions — qui fait quoi

> Le dépôt GitHub existe déjà (créé en fin de Cadrage par l'Intégrateur). L'URL a été partagée dans le chat d'équipe. L'Intégrateur reprend le dossier déjà cloné au Cadrage — pas besoin de recloner.
> L'Intégrateur est un rôle optionnel, désigné ou tournant.

### Intégrateur — dès le début du Setup

```bash
# 1. Reprendre le dossier cloné au Cadrage
cd hackathon-equipe

# 2. Créer le squelette minimal (avec Bob en mode Agent — voir § 5)
#    Critère : le projet démarre avec une commande et un premier échange
#    entre composants produit une sortie structurée

# 3. Vérifier le démarrage, puis lancer /init (mode Agent)
#    → Bob génère AGENTS.md et .bob/ en s'appuyant sur le squelette existant
#    → Relire AGENTS.md — corriger la stack si Bob a mal interprété
#    → Créer .bob/rules/01_stack.md, 02_langue.md, 03_equipe.md
#    → Créer .bob/mcp.json si utilisation du MCP web
#      (ajouter .bob/mcp.json au .gitignore si clé API présente)

# 4. Premier commit et push
git add .
git commit -m "feat: squelette initial + configuration Bob"
git push
```

**→ Prévenir l'équipe dès que le push est visible.**

📚 Séquence complète Intégrateur → membres : [`02_bob_projet_equipe.md`](02_bob_projet_equipe.md) § 11.

---

### En parallèle — tester le risque principal

Pendant que l'Intégrateur finalise le squelette, **une personne vérifie la dépendance la plus risquée** pour le MVP. Selon le projet, cela peut être :

- un premier appel à une API externe (clé valide, format de réponse) ;
- la lecture d'un document représentatif (champs présents, encodage) ;
- un premier appel au modèle d'IA (latence, format de sortie).

Résultat attendu : **accès confirmé, limite identifiée ou solution de secours activée.**

---

### Point de synchronisation — avant de distribuer les tâches

> - Le squelette démarre sur la machine de l'Intégrateur **et** sur une seconde machine.
> - Les interfaces entre composants sont comprises par tous les contributeurs concernés.
> - Chaque tâche a un responsable, un résultat attendu et un critère de validation.
>
> Si le squelette ne démarre pas sur une seconde machine, résoudre avant de distribuer.
> La langue de réponse de Bob n'est pas un critère bloquant : les tâches peuvent démarrer dès que les interfaces sont claires.

---

### Membres — dès que l'Intégrateur a pushé

**Se placer dans le dossier de travail :**

```bash
cd ~/Documents/BobIA          # Mac/Linux
```

```powershell
cd "$env:USERPROFILE\Documents\BobIA"   # Windows PowerShell
```

**Puis cloner avec l'URL réelle communiquée par l'Intégrateur dans le chat d'équipe :**

```bash
git clone https://github.com/equipe/hackathon-equipe.git
cd hackathon-equipe
```

> Si vous avez déjà cloné le dépôt, ouvrez votre copie existante et récupérez les mises à jour (`git pull`) ; ne le clonez pas une seconde fois.

**Ouvrir ce dossier précis dans Bob : File → Open Folder → `BobIA/hackathon-equipe`**

```bash
# 1. (effectué ci-dessus — vous êtes dans hackathon-equipe/)

# 2. Ouvrir ce dossier dans Bob (File → Open Folder → BobIA/hackathon-equipe)
#    → "Do you trust the authors ?" → Yes, I trust the authors

# 3. Vérifier que .bob/ et AGENTS.md sont présents dans l'explorateur

# 4. Vérifier que le projet démarre avec la commande fournie par l'Intégrateur

# 5. Configurer les variables d'environnement locales si nécessaire
#    (clé API Tavily, etc. — ne jamais les committer)
```

---

### Suite — tous ensemble

1. Distribuer les tâches. Mode simple par défaut : commits fréquents sur `main`, `git pull` avant chaque `git push`. Branches/PR (`git checkout -b feat/nom-feature`) = option avancée. 📚 [`02_bob_projet_equipe.md`](02_bob_projet_equipe.md)
2. Les contributeurs dont la machine n'est pas encore prête peuvent avancer sur la préparation des données, les maquettes et le scénario de démonstration.

## 5. Usage de Bob

Utiliser **Plan** pour l'architecture, puis **Agent** pour créer le squelette et les fichiers de configuration. 📚 [`00_bob_intro.md`](00_bob_intro.md)

### Prompt générique d'architecture

```
[Plan] À partir du MVP retenu au Cadrage et de la stack maîtrisée par l'équipe,
propose une architecture minimale pour un hackathon de 12h max.

Contrainte absolue : sur ~1h15 de Setup,
l'objectif est qu'un premier parcours connecté fonctionne — une action utilisateur
appelle le backend et produit une réponse structurée, ou un fichier d'exemple
traverse les principales étapes et produit une sortie minimale.
Les simulations sont acceptées, mais doivent être explicitement identifiées.
Les fonctionnalités complètes se codent en Production.

Si un arbitrage architectural reste ouvert après le cadrage, présente deux options
et recommande celle qui permet de réaliser et d'intégrer le MVP dans le délai
restant — pas seulement de démarrer rapidement.

Pour l'architecture : dossiers, flux de données, interfaces entre composants,
risque technique principal et comment le tester rapidement.
N'ajoute aucune fonctionnalité hors MVP.

[MVP RETENU — sortie du Cadrage]
[STACK MAÎTRISÉE PAR L'ÉQUIPE]
[RISQUE PRINCIPAL IDENTIFIÉ AU CADRAGE]
```

### Prompt générique d'implémentation

```
[Agent] Implémente uniquement le squelette validé ci-dessous.
Critère de succès : le projet démarre avec une commande et un premier échange
entre composants produit une sortie structurée (simulation acceptée).
Crée les fichiers minimaux, respecte la stack existante, ajoute une commande
pour démarrer et vérifie son fonctionnement.
Les fonctions simulées doivent avoir des entrées et sorties définies et être
clairement marquées comme simulations.
Ne crée pas de fonctionnalité métier.
Liste les commandes de validation à exécuter.

[ARCHITECTURE VALIDÉE — sortie du prompt d'architecture]
```

### Gabarit de validation — ce que la sortie d'architecture doit contenir

> La sortie est utilisable pour lancer l'implémentation si elle contient tous les éléments suivants.

**Pour l'architecture proposée :**
- [ ] Liste des dossiers et fichiers à créer
- [ ] Distinction claire entre ce qui est dans le squelette et ce qui est reporté en Production
- [ ] Parcours connecté minimal décrit (même avec simulations)
- [ ] Simulations clairement identifiées avec leurs interfaces (entrées / sorties)
- [ ] Risque technique principal et comment le tester en parallèle du setup
- [ ] Commandes pour démarrer le projet

**Pour la recommandation :**
- [ ] Justification liée au temps disponible et à la stack de l'équipe
- [ ] Option retenue = la plus simple pour réaliser **et intégrer** le MVP dans le délai restant
- [ ] Aucune fonctionnalité hors MVP dans le squelette

**Ce qui bloque le passage à l'implémentation :**
- Dépendance non maîtrisée qui compromet le démarrage (base de données externe non provisionnée, service tiers inaccessible…)
- Architecture recommandée hors stack maîtrisée par l'équipe
- Collecteurs de données réels requis avant que le parcours minimal fonctionne, sans solution de secours définie

**Pour la sortie de l'implémentation :**
- [ ] Le projet démarre avec une commande
- [ ] Un premier échange entre composants produit une sortie structurée
- [ ] Les simulations sont identifiées dans le code
- [ ] Aucune erreur au démarrage

## 6. Points de vigilance

- Ne pas choisir un framework que personne ne maîtrise.
- Ne pas placer de clé API dans Git. 📚 [`03_bob_mcp_web.md`](03_bob_mcp_web.md)
- Ne pas confondre architecture de démonstration et architecture de production.
- Prévoir un chemin de secours avec des données fictives explicitement marquées lorsque l'accès à une source est indisponible. Vérifier auprès des organisateurs si c'est autorisé.
- Un démarrage rapide peut cacher une intégration difficile : retenir l'option la plus simple pour **réaliser et intégrer** le MVP, pas seulement pour démarrer.
- Esquisser uniquement les écrans nécessaires au parcours retenu ; un seul peut suffire.

## 7. Checklist de sortie

- [ ] Architecture minimale retenue et documentée.
- [ ] Squelette partagé et reproductible sur une seconde machine.
- [ ] Premier parcours connecté fonctionnel — simulations clairement identifiées.
- [ ] Risque technique principal testé ; solution de secours définie si nécessaire.
- [ ] Tâches attribuées avec leurs interfaces et critères de validation.
