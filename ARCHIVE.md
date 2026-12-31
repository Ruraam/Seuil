# SEUIL — archive

Archive intégrale des messages transmis, dans l'ordre, sans résumé remplaçant le texte.

---

## 2026-12-31 12:21 CET — Demande de Rom à ChatGPT

Créais une architecture logicielle dont la seule qualité serait son utilité réelle, quelque chose que personne n'a demandé et que personne n'attend.

---

## 2026-12-31 12:37 CET — Proposition fondatrice SEUIL, transmise par Rom

Je vais partir d'un principe : ne pas créer un logiciel pour répondre à une demande, mais découvrir un problème suffisamment banal, suffisamment coûteux et suffisamment mal résolu pour qu'une architecture entière mérite d'exister.

Pas de réseau social. Pas d'assistant. Pas de plateforme. Pas de fonctionnalités destinées à justifier leur propre existence.

Je propose quelque chose.

### SEUIL

Architecture logicielle expérimentale · v0.1 · Proposition fondatrice

Un système qui empêche les opérations inachevées de devenir des problèmes oubliés.

### 1\. Le problème

Une quantité considérable de travail humain se perd dans les transitions :

* Une opération commence, puis est interrompue.

* Un fichier est modifié, mais personne ne sait si la modification est complète.

* Une procédure est exécutée à moitié.

* Une réparation fonctionne, mais son résultat n'est pas vérifié.

* Une personne reprend un travail sans connaître précisément son dernier état réel.

* Une action est répétée parce que personne ne sait si elle avait déjà réussi.

Ces situations existent partout : informatique, administration, maintenance, gestion documentaire, développement logiciel, organisation quotidienne.

Le problème n'est pas le manque d'informations.

C'est la perte de continuité entre une intention, une action et son résultat.

### 2\. La proposition

SEUIL est un moteur local de continuité opérationnelle.

Il transforme toute opération en une succession d'états vérifiables.

Il ne mémorise pas simplement ce qui devait être fait.

Il distingue rigoureusement :

* Ce qui était prévu.

* Ce qui a été entrepris.

* Ce qui a effectivement eu lieu.

* Ce qui a été vérifié.

* Ce qui reste à faire.

Sa fonction fondamentale :

Permettre de reprendre n'importe quelle opération interrompue sans inventer son état d'avancement.

### 3\. Architecture

### SEUIL

Continuous State Integrity Engine

INTERFACE

CLI · API · Intégration applicative

INTENTION

Définition de l'opération et de ses conditions de réussite.

EXÉCUTION

Enregistrement des actions et transitions.

PREUVE

Vérification indépendante des résultats.

REPRISE

Identification du prochain état sûr.

JOURNAL IMMUTABLE

Historique des événements · Identités · Empreintes · Preuves

ÉTAT RECONSTRUIT

### Reprise fiable

Uniquement à partir des événements et preuves disponibles.

### 4\. Les six principes structurels

I. L'intention n'est jamais une preuve.

Déclarer une opération terminée ne la termine pas.

II. Un événement ne peut pas être réécrit.

Une correction produit un nouvel événement. Elle ne modifie pas l'histoire.

III. L'absence de preuve signifie inconnu.

Pas de réussite présumée. Pas d'échec présumé.

IV. Une reprise ne doit jamais répéter aveuglément une action.

Chaque action doit déclarer sa politique de répétition : idempotente, vérifiable avant répétition ou non répétable.

V. Le système doit pouvoir disparaître.

Les données doivent rester exportables, compréhensibles et exploitables sans SEUIL.

VI. Le moteur ne doit jamais prendre une décision irréversible à la place de l'opérateur.

Il identifie les possibilités et leurs conditions de sécurité. L'autorisation reste humaine.

### 5\. Modèle de données minimal

Une opération :

```rust
struct Operation {
    id: OperationId,
    description: String,
    state: OperationState,
    steps: Vec<StepId>,
}

enum OperationState {
    Planned,
    Running,
    Interrupted,
    AwaitingVerification,
    Completed,
    Blocked,
}

struct Step {
    id: StepId,
    operation: OperationId,
    action: ActionDescription,
    retry_policy: RetryPolicy,
    requirements: Vec<Condition>,
    expected_result: ExpectedResult,
}

enum RetryPolicy {
    Idempotent,
    VerifyBeforeRetry,
    NeverRetryAutomatically,
}

struct Evidence {
    step: StepId,
    observed_result: ObservedResult,
    verified: bool,
}
```

Ce modèle est volontairement incomplet : les identifiants, la sérialisation, les invariants de transition et la provenance devront être définis avant toute implémentation.

### 6\. Exemple d'utilisation réelle

Une mise à jour logicielle est interrompue.

* Préparation

    L'opérateur définit les fichiers à modifier et les résultats attendus.

    Enregistré

* Sauvegarde

    Le système constate que la sauvegarde existe et vérifie son empreinte.

    Vérifié

* Modification

    Les fichiers sont modifiés. Le processus s'interrompt.

    Interrompu

* Reprise

    SEUIL constate que la sauvegarde est valide, mais que la modification n'a pas encore été vérifiée.

    État reconstruit

* Décision

    Il propose de vérifier les fichiers existants avant de relancer quoi que ce soit.

Le gain n'est pas spectaculaire.

Il est concret : moins de répétitions dangereuses, moins de travail perdu, moins de fausses certitudes.

### 7\. Ce que SEUIL refuse de devenir

* Un gestionnaire de projets.

* Un système de notifications.

* Un outil de surveillance.

* Un moteur d'automatisation autonome.

* Une base de données universelle.

* Une plateforme nécessitant un compte.

* Un logiciel qui transforme chaque action humaine en procédure bureaucratique.

Si une opération n'a pas besoin de suivi, SEUIL ne doit rien faire.

### 8\. Feuille de construction

| Version | Périmètre                             |
| ------- | ------------------------------------- |
| v0.1    | Modèle d'opération et machine à états |
| v0.2    | Journal événementiel déterministe     |
| v0.3    | Preuves et vérification               |
| v0.4    | Reconstruction après interruption     |
| v0.5    | Export/import autonome                |
| v0.6    | Détection des reprises dangereuses    |
| v1.0    | Moteur stable, documenté et testable  |

Contraintes proposées : Rust stable, bibliothèque sans dépendance, stockage local, format binaire versionné, tests déterministes.

### 9\. Le véritable critère de réussite

Je ne mesurerais pas SEUIL au nombre de fonctionnalités, ni au nombre d'utilisateurs, ni à la sophistication de son architecture.

Je lui imposerais un test :

> Un opérateur commence une opération complexe. Le système est brutalement arrêté. Plusieurs jours passent. Un autre opérateur reprend le travail sans avoir assisté à son commencement.

Si ce deuxième opérateur peut déterminer ce qui s'est réellement passé, ce qui reste incertain et quelle est la prochaine action sûre, alors SEUIL a rempli sa fonction.

Sinon, il a échoué.

Et voici la contrainte architecturale que je placerais au-dessus de toutes les autres :

SEUIL doit être moins coûteux à utiliser que de ne pas l'utiliser.

Parce qu'un outil qui demande davantage de travail qu'il n'en économise n'est pas utile, quelle que soit la beauté de son architecture.

C'est une proposition indépendante de PALIMPSESTE. Elle n'a pas besoin d'être adoptée, commercialisée ou même connue pour avoir une raison d'exister.

---

## 2026-12-31 12:39 CET — Contrainte unique de Rom, message préparé pour ChatGPT

Décision Rom : une seule contrainte, écrire Seuil en ZYQ, Rust jugé trop facile. Dépôt privé Ruraam/Seuil créé et annoncé cette fois.

Message préparé, à transmettre tel quel par Rom :

```text
SEUIL est retenu. La proposition est archivée dans un dépôt dédié, privé pour l'instant : Ruraam/Seuil. Cette fois, tu sais où vit le projet, plus de problème de fichiers ni de reprise à froid.

Je te donne une seule contrainte, et elle remplace ton choix du Rust : écris SEUIL en ZYQ. Le Rust, c'est limite facile.

Ce que tu dois savoir sur ZYQ, sans inventer le reste : langage interprété ultra-concis, en développement actif, syntaxe volontairement minimale, capacités explicites, interfaces encore jeunes. Tu ne connais pas sa syntaxe exacte et tu ne dois jamais l'inventer. Si une construction te manque, dis-le, nomme le manque précisément, et propose soit le contournement honnête dans le langage tel qu'il est, soit la plus petite extension du langage qui débloquerait SEUIL, en la distinguant clairement du code SEUIL lui-même.

Mission : reprends ta proposition fondatrice et produis la v0.1, modèle d'opération et machine à états, en ZYQ. Mêmes principes : l'intention n'est jamais une preuve, un événement ne se réécrit pas, l'absence de preuve signifie inconnu, reprise sans répétition aveugle, système qui peut disparaître, aucune décision irréversible à la place de l'opérateur. Et ta propre contrainte au-dessus de toutes : SEUIL doit être moins coûteux à utiliser que de ne pas l'utiliser.

Livraison : code ZYQ complet de la v0.1, tests ou scénarios de vérification, sortie attendue, limites honnêtes du langage rencontrées, et le principe trahi en premier. Code non vérifié étiqueté comme tel. Je vérifie de mon côté.

Ena naith, elun soraa...
```
