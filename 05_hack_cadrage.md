# Cadrage — découverte & choix du MVP
> Fiche 05 · Cadrage · ~1h15

## 1. Objectif

Comprendre le besoin avec le sponsor, choisir un défi et formuler un MVP démontrable. Échanger avec les organisateurs ou sponsors si possible, et choisir un seul sujet.

## 2. Livrables attendus en fin de Cadrage

- Défi choisi et problème reformulé.
- Utilisateur principal identifié.
- Une phrase de MVP.
- Un scénario de démonstration envisagé.
- Contraintes et hypothèses séparées.
- Rôles répartis et première stack retenue.

## 3. Actions participant, dans l'ordre

1. Écouter la présentation du défi.
2. Poser les questions préparées et noter les réponses exactes.
3. Reformuler le problème avec l'utilisateur, la situation et le résultat attendu.
4. Comparer deux ou trois angles de MVP ; choisir le plus faisable à démontrer.
5. Écrire ce qui est explicitement hors périmètre.
6. Répartir les rôles (voir gabarit ci-dessous) et privilégier les technologies maîtrisées — limiter les nouveautés aux cas où elles sont indispensables.
7. Faire valider la phrase de MVP par toute l'équipe avant de coder.

### Gabarit de répartition des rôles

> À remplir en équipe pendant le Cadrage. Ce gabarit est une base — adaptez-le à votre équipe réelle.

| Taille d'équipe | Rôles | Responsabilité principale |
|---|---|---|
| 2 personnes | **Builder** (dev + intégration) · **Pitcher/Produit** | Builder : code, intégration, dépôt. Pitcher/Produit : scénario de démo, slides, pitch |
| 3 personnes | **Intégrateur-Dev** · **Dev/IA** · **Pitcher/Produit** | Intégrateur-Dev : dépôt + code. Dev/IA : fonctions et appels IA. Pitcher/Produit : démo et pitch |
| 4-5 personnes | **Intégrateur** · **Backend** · **Frontend/IA** · **Produit/Pitcher** + renfort (tests, données, docs) | Intégrateur : dépôt et configuration. Backend : API, logique, données. Frontend/IA : interface, appels IA. Produit/Pitcher : démo, slides, pitch |

> « Intégrateur » : rôle désigné ou tournant, optionnel. Il crée le dépôt GitHub, lance `/init`, configure `.bob/` et annonce « squelette en ligne ». La responsabilité principale du Produit/Pitcher est la narration et la coordination — il prépare le pitch pendant que les autres codent.

### Format de phrase MVP

> Pour **[utilisateur]**, qui rencontre **[problème]**, nous construisons **[fonction unique]** afin de **[résultat observable]**, démontrée sur **[cas de démonstration]**.

## 4. Usage de Bob

Utiliser **Ask**, puis **Plan**. Ask sert à clarifier le brief ; Plan prépare et compare les options — ici, on lui demande explicitement de ne pas générer de code. 📚 [`00_bob_intro.md`](00_bob_intro.md) · [Modes Bob](https://bob.ibm.com/docs/ide/features/modes)

### Prompt générique de cadrage

```
[Plan] Voici l'analyse du défi (sortie de la Préparation) et les réponses du sponsor.

Contrainte absolue : la démo doit fonctionner de bout en bout avant le gel du code.
Le temps disponible est d'environ 6h de développement (Setup + Production, hors pauses,
intégration et tests) — ce n'est pas 6h de développement effectif par personne.
L'équipe est de 2 à 5 personnes partant de zéro.

Propose trois MVP en tenant compte de ce délai.
Pour chacun : utilisateur, promesse, parcours de démo en 3 étapes max,
données nécessaires, risques liés au temps et ce qui est explicitement hors périmètre.
Pour chaque MVP, indique :
- faisabilité estimée : favorable, incertaine ou défavorable ;
- hypothèses nécessaires pour atteindre ce résultat ;
- principal point à tester rapidement pour lever le risque principal ;
- réduction de périmètre possible si le délai se révèle trop court ;
- quelle partie de la promesse dépend réellement de l'IA ;
- quel résultat observable montrera que le MVP apporte quelque chose (comparaison exploitable, anomalie repérée, tâche simplifiée…).
Pour chaque MVP, indique aussi si la démo peut fonctionner sans accès aux sources en direct, et si oui, sous quelle forme (réponse enregistrée, échantillon réel préparé, données synthétiques signalées).
Le jury doit comprendre en 2 min.
Le choix final appartient à l'équipe, à partir de ces propositions et des vérifications effectuées.
Ne génère aucun code.

[ANALYSE DU DÉFI — sortie de la Préparation]
[RÉPONSES DU SPONSOR]
```

### Gabarit de validation — ce que la sortie doit contenir

> Cinq éléments suffisent pour passer au Setup. Vérifiez-les sur le MVP **retenu** — les options abandonnées n'ont pas besoin d'être documentées exhaustivement.

**Sur le MVP retenu :**
- [ ] Un utilisateur et un problème précis
- [ ] Une phrase MVP (voir format § 3)
- [ ] Un parcours de démonstration en 3 étapes max
- [ ] Une solution de secours définie pour les données, avec ses limites clairement annoncées — quelle qu'en soit la forme (réponse enregistrée, échantillon réel préparé avec ses sources, données synthétiques explicitement signalées)
- [ ] Le principal risque identifié et la manière de le vérifier rapidement

**Sur la comparaison des trois options :**
- [ ] Pour chaque MVP : faisabilité estimée (favorable / incertaine / défavorable), hypothèses nécessaires et réduction de périmètre possible
- [ ] Un seul MVP retenu, avec une justification liée au délai de 12h, pas seulement à l'impact

**Ce qui bloque le passage au Setup :**
- MVP retenu non démontrable sans accès à une source externe non testée *et* aucune solution de secours définie
- Plusieurs MVP retenus sans choix tranché

> **Note** : la sortie réelle de Bob dépend de votre conversation. Le choix final appartient à l'équipe, à partir des propositions de Bob et des vérifications effectuées.

## 5. Fin de Cadrage — préparer le terrain technique

Avant de passer à l'implémentation (Setup), l'Intégrateur (désigné ou tournant, optionnel) crée le dépôt GitHub pendant que les autres membres préparent leurs machines.

**Intégrateur :**

1. Aller sur [github.com](https://github.com) → **New repository**.
2. Nom du projet (ex : `hackathon-equipe`), visibilité **Private**, cocher **Add a README file** → **Create repository**.
3. Copier l'URL HTTPS affichée (bouton **Code** → **HTTPS**), par exemple : `https://github.com/equipe/hackathon-equipe.git`.
4. Inviter les membres : **Settings → Collaborators → Add people** → saisir leur nom d'utilisateur GitHub.
5. Ouvrir un terminal, se placer dans le dossier de travail, cloner le repo en local, puis l'ouvrir dans Bob :
   ```bash
   cd ~/Documents/BobIA          # Mac/Linux
   # cd "$env:USERPROFILE\Documents\BobIA"   # Windows PowerShell

   git clone https://github.com/equipe/hackathon-equipe.git
   cd hackathon-equipe
   # → File → Open Folder dans Bob : sélectionner ce dossier
   ```
6. Partager l'URL dans le chat d'équipe (WhatsApp, Discord…) pour que les membres puissent vérifier leur accès.
7. Une fois le squelette pushé (début du Setup), annoncer séparément dans le chat : « squelette en ligne, vous pouvez cloner ».

**Membres (dès réception de l'URL) :**

1. Accepter l'invitation GitHub reçue par email.
2. Vérifier l'accès : ouvrir l'URL dans un navigateur, le dépôt doit être visible.
3. Attendre l'annonce de l'Intégrateur (« squelette en ligne ») avant de cloner — le squelette applicatif n'est pas encore disponible jusqu'au début du Setup.

> La séquence complète `git clone` + ouverture dans Bob est dans la fiche [`02_bob_projet_equipe.md`](02_bob_projet_equipe.md) § 11.
> Mode simple par défaut : commits fréquents sur `main`, pull avant push. Branches/PR : option avancée (fiche [`02_bob_projet_equipe.md`](02_bob_projet_equipe.md)).

## 6. Points de vigilance

- Ne pas commencer l'implémentation tant que l'équipe ne sait pas répondre à « quoi, pour qui, comment le démontrer ? ».
- Une idée ambitieuse n'est pas un MVP si son parcours ne peut pas être démontré.
- Une donnée extraite ne doit pas être présentée comme validée et toute information doit conserver sa source.
- L'orientation humaine reste visible lorsqu'une vérification est nécessaire.

## 7. Checklist de sortie

- [ ] Défi et utilisateur principal choisis.
- [ ] Phrase MVP validée par toute l'équipe.
- [ ] Scénario de démo écrit en quelques étapes.
- [ ] Hors périmètre explicite.
- [ ] Rôles répartis selon le gabarit, selon la taille de l'équipe.
- [ ] Risques et hypothèses notés.
- [ ] Dépôt GitHub créé par l'Intégrateur, URL partagée, accès vérifié par au moins un autre membre.
- [ ] Budget BobCoin de la phase respecté et réserve conservée. 📚 [`01_bob_bobcoin.md`](01_bob_bobcoin.md)
