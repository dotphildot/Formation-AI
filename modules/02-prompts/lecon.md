---
module: 2
titre: "Premiers pas : écrire de bonnes demandes (prompts)"
duree: "≈ 55 min (≈ 45 min en version courte)"
niveau: débutant
maj: 2026-12-06
---

<a href="../../README.md">← Retour au parcours</a>

# Une bonne demande, une bonne réponse.

*Module 2 : les ingrédients d’une demande claire, sans se casser la tête.*

<table>
  <tr>
    <td colspan="2" rowspan="2" valign="top">
      <b>Objectifs de la leçon</b>
      <ul>
        <li>Reconnaître les ingrédients d’une bonne demande</li>
        <li>Transformer une demande vague en demande claire</li>
        <li>Savoir quand une demande courte suffit</li>
      </ul>
    </td>
    <td valign="top"><b>Durée</b><br>≈ 55 min</td>
    <td valign="top"><b>Niveau</b><br>Débutant</td>
  </tr>
  <tr>
    <td valign="top"><b>Langue</b><br>Français et anglais</td>
    <td valign="top"><b>Coût</b><br>Gratuit</td>
  </tr>
</table>

> [!TIP]
> Pressé? Sautez la capsule 3 pour une version d’environ 45 minutes. Vous pouvez aussi répartir le module sur deux soirs.

## 1. Objectif

Voici ce que vous serez capable de faire une fois le module terminé :

- expliquer ce qu’est une « demande » (ou *prompt*) et pourquoi sa qualité change la réponse;
- repérer les ingrédients d’une bonne demande : rôle, contexte, tâche, format, exemples, ton et longueur;
- transformer une demande vague en demande claire et précise;
- savoir quand une demande courte suffit, et quand ça vaut la peine de donner plus de détails.

## 2. Mise en contexte et ressources

Au module 1, vous avez vu que l’IA générative estime la suite la plus probable d’un texte. Voyons maintenant ce que vous pouvez faire, de votre côté, pour l’aider à viser juste.

### Une demande, c’est quoi?

Une **demande** (aussi appelée « invite » ou *prompt*), c’est simplement le message que vous écrivez à l’assistant : une question, une consigne ou un objectif. Vous faites déjà ça tous les jours :

- au casse-croûte, « un sandwich » ne suffit pas : quel pain, quelle garniture, sur place ou pour emporter?
- à un collègue, « peux-tu m’aider avec le dossier? » ne dit pas lequel, ni pour quand;
- à un moteur de recherche, vous apprenez à écrire « restaurant ouvert dimanche soir » plutôt que « manger ».

Avec l’IA, c’est pareil. Moins vous précisez, plus l’assistant doit **deviner** à votre place, et plus il risque de deviner à côté.

### Les ingrédients d’une bonne demande

Pas besoin de tous les mettre à chaque fois : la **tâche** est l’essentiel, et vous ajoutez le reste quand ça change la réponse.

| Ingrédient | La question à se poser | Exemple |
|---|---|---|
| **Rôle** | Qui l’IA doit-elle être? | « Agis comme conseiller en communication. » |
| **Contexte** | Quelle est la situation? | « Je relance un client qui n’a pas répondu à ma soumission. » |
| **Tâche** | Que doit-elle faire, au juste? | « Rédige un courriel de relance. » |
| **Format de sortie** | Sous quelle forme? | « Un objet et un court texte. » |
| **Exemples** | À quoi ressemble un bon résultat? | « Voici un courriel que j’aime : … » |
| **Ton** | Quel ton? | « Poli et chaleureux, sans pression. » |
| **Longueur** | Combien de mots? | « Cinq lignes maximum. » |

### Comment utiliser les ressources

Le but de cette section : consulter les ressources **une à une, dans l’ordre**, pour bâtir vos connaissances par étapes. La première donne la base, la deuxième ajoute des techniques, et la capsule vous laisse un truc facile à retenir.

| # | Ressource | Type | Durée | Langue | Ce que vous allez en retirer |
|---|---|---|---|---|---|
| 1 | [Notions de base des invites](https://openai.com/fr-CA/academy/prompting/) (OpenAI Academy) | article | ≈ 10 min (estimation) | français (Canada) | La base : décrire le résultat voulu, ajouter le contexte, préciser le format et fixer des limites, puis ajuster avec des messages de suivi. Les exemples visent ChatGPT, mais ils valent pour tous les assistants. |
| 2 | [Effective prompting techniques](https://academy.claude.com/courses/ai-fluency-framework-foundations/effective-prompting-techniques) (Claude Academy, cours *AI Fluency*) | leçon, vidéo de 12 min | 15 min | anglais | Six techniques avec exemples : donner du contexte, montrer des exemples, préciser des contraintes, découper une tâche en étapes, demander à l’IA de réfléchir d’abord, définir son rôle ou son ton. |
| 3 | [Master the Perfect ChatGPT Prompt Formula](https://www.youtube.com/watch?v=jC4v5AS4RIM) (Jeff Su) · *capsule* | vidéo | ≈ 8 min 30 | anglais | Un truc pour s’en souvenir : tâche, contexte, exemples, rôle, format, ton. Vidéo de 2023 qui parle de Bard (devenu Gemini) : le principe reste bon. |

Après chaque ressource, prenez une minute pour répondre dans vos mots à la question de contrôle :

1. Quels sont les quatre éléments à garder en tête pour une demande claire (objectif, contexte, format, limites)?
2. Parmi les six techniques, laquelle vous aiderait le plus dans votre travail?
3. Dans la formule de la capsule, quel ingrédient est le plus important?

> [!NOTE]
> Le PDF « 6 techniques for effective prompt engineering » de la leçon 2 présente des exemples avant et après. Il est pratique à garder sous la main : <https://www-cdn.anthropic.com/62df988c101af71291b06843b63d39bbd600bed8.pdf>

### Mini-glossaire

- **Demande (prompt, invite)** : le message que vous écrivez à l’assistant.
- **Contexte** : les informations de base dont l’IA a besoin (qui, quoi, pourquoi).
- **Format de sortie** : la forme voulue pour la réponse (courriel, liste, tableau, nombre de lignes).
- **Rôle** : le point de vue que vous demandez à l’IA d’adopter (conseiller, correcteur, enseignant).

## 3. Exemple concret

Un exemple vaut mille définitions : reprenons la relance de client du module 1, avec deux demandes différentes, pour voir ce que changent les ingrédients.

**Demande vague :**

> « Écris un courriel de relance. »

**Demande claire :**

> « Tu es conseiller en communication. Je relance [prénom du client], qui n’a pas répondu à ma soumission de [date] pour [projet]. Rédige un courriel de relance avec un objet et cinq lignes maximum. Ton poli et chaleureux, sans pression. Termine en proposant un appel de 10 minutes cette semaine. Si une information manque, pose-moi la question avant d’écrire. »

| Ingrédient | Où il se trouve dans la demande claire |
|---|---|
| Rôle | « Tu es conseiller en communication. » |
| Contexte | « …[prénom du client], qui n’a pas répondu à ma soumission… » |
| Tâche | « Rédige un courriel de relance » |
| Format de sortie | « …avec un objet… » |
| Longueur | « …cinq lignes maximum » |
| Ton | « …poli et chaleureux, sans pression » |
| Consigne de prudence | « Si une information manque, pose-moi la question avant d’écrire. » |

**Le message à retenir :** avec la demande vague, l’IA doit deviner le client, le ton, la longueur et même la date, et elle comble les trous avec du plausible, comme vous l’avez vu au module 1. Avec la demande claire, elle a de quoi travailler et un moyen de vous dire ce qui manque. Vous obtenez un texte bien plus proche de ce que vous voulez, mais vous devez quand même le relire.

> [!TIP]
> Remplacez les crochets par vos vrais détails, sans informations confidentielles. Un prénom ou un nom fictif suffit pour s’exercer.

## 4. Exercice pratique

Pour que ça devienne concret, vous allez écrire deux versions de la même demande. Comptez de 10 à 15 minutes dans un assistant gratuit.

> [!WARNING]
> N’écrivez aucune information confidentielle (clients, finances, données personnelles). Utilisez des noms fictifs.

**« De vague à précis. »**

1. Choisissez une tâche réelle de votre quotidien (un courriel, un résumé, un message à un collègue).
2. **Demande A** : écrivez-la en une phrase, comme vous le feriez spontanément. Envoyez-la et gardez la réponse.
3. **Demande B** : réécrivez-la en ajoutant au moins quatre ingrédients (par exemple contexte, format, ton et longueur, plus un rôle ou un exemple).
4. Comparez les deux réponses sur trois critères : est-elle utilisable telle quelle? le ton est-il juste? y a-t-il des détails inventés?
5. Bonus : ajoutez à la demande B la phrase « Si une information manque, pose-moi la question avant d’écrire » et observez la différence.

**Résultat attendu :** un petit tableau (A et B) avec une note de 1 à 5 pour chaque critère. La demande B est généralement plus utilisable, mais vérifiez-la quand même : une demande précise ne garantit pas une réponse exacte.

## 5. Erreurs courantes

Voici les pièges dans lesquels les débutants tombent le plus souvent :

- écrire une demande trop courte et s’attendre à ce que l’IA devine le contexte;
- empiler des consignes qui se contredisent (« court, mais très détaillé »);
- copier un « prompt miracle » trouvé en ligne sans l’adapter à sa situation.

## 6. Résumé et prochaine étape

Avant de passer à la suite, faisons le point sur l’essentiel :

- Une demande claire contient une **tâche** (l’essentiel), du **contexte**, un **format**, un **ton** et une **longueur**; au besoin, un **rôle** et des **exemples**.
- Plus la demande est précise, moins l’IA a à deviner, donc moins elle risque d’inventer.
- Pas besoin de tout mettre à chaque fois : ajoutez ce qui change la réponse.
- Votre première demande n’a pas à être parfaite : on peut l’ajuster ensuite (module 3).

> [!IMPORTANT]
> Une bonne demande améliore la réponse, mais ne la rend pas exacte pour autant. Vérifiez toujours les noms, les dates et les chiffres.

**Quiz**

Un petit quiz pour valider vos acquis : trois questions, sans pression.

1. Laquelle de ces demandes est la plus claire?
   - a) « Écris-moi un courriel. »
   - b) « Fais quelque chose de bien pour mon client. »
   - c) « Écris un courriel de relance à un client qui n’a pas répondu à ma soumission, en cinq lignes, sur un ton poli. »
2. Quel ingrédient indique à l’IA sous quelle forme présenter la réponse?
   - a) le rôle
   - b) le format de sortie
   - c) le contexte
3. Vrai ou faux : une demande bien rédigée garantit une réponse exacte.
   - a) Faux
   - b) Vrai

<details>
<summary>Voir les réponses</summary>

1-c ; 2-b ; 3-a.

</details>

**Prochaine étape :** module 3, itérer et affiner les réponses (bientôt disponible).

## Fiche de suivi

Cochez au fur et à mesure pour garder la trace de votre progression.

- [ ] Ressource 1 consultée
- [ ] Ressource 2 faite
- [ ] Capsule 3 visionnée
- [ ] Exercice « De vague à précis » complété
- [ ] Quiz réussi (3 sur 3, sinon relire le résumé)

Ma meilleure astuce pour écrire une demande : ______

## Ressources écartées

Voici ce qu’on a regardé sans le retenir, et pourquoi.

- **Best practices for prompt engineering** (Anthropic, article de ≈ 20 min, anglais) : gratuit et officiel, mais long, et daté du 10 novembre 2025 (plus de 12 mois). Pour aller plus loin : <https://claude.com/resources/articles/best-practices-for-prompt-engineering>
- **Prompting 101** (Anthropic, vidéo) : orienté vers les développeurs (demandes de production), donc trop technique pour ce module.
- **Bonnes pratiques d’ingénierie de prompts pour ChatGPT** (centre d’aide OpenAI) : traduit automatiquement et redondant avec la ressource 1. <https://help.openai.com/fr-fr/articles/10032626-bonnes-pratiques-de-prompt-engineering-pour-chatgpt>
- **Cours en ligne sur les demandes** (Pluralsight, Educative, Skillshare, Udemy) : gratuité non confirmée, ou payant.

## Éléments non vérifiés

Par souci de transparence, voici ce qu’on n’a pas pu confirmer.

- La durée de la ressource 1 (estimation), celle de la ressource 2 (15 min, affichée par la page; vidéo de 12 min) et celle de la capsule (≈ 8 min 30, selon un site tiers).
- La page OpenAI en français : la version consultée par notre outil s’affichait en anglais, même si une version française existe. La page traite aussi de ChatGPT Work et de Codex : lisez surtout la partie générale sur les demandes.
- La capsule de Jeff Su date du 1er août 2023 (plus de 12 mois). Sa description renvoie à ses propres formations, à ignorer.
- Un compte gratuit peut être requis pour suivre la progression sur Claude Academy.
- Les liens ont été ouverts par un outil de lecture, pas dans un navigateur, et la vidéo n’a pas été visionnée.
- Transparence : la ressource 2 vient d’Anthropic, l’éditeur de Claude, qui a aidé à préparer ce plan, et la ressource 1 vient d’OpenAI. Elles ont été retenues d’après la grille de sélection et peuvent être remplacées.
