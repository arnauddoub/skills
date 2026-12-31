# Préférences globales

## Commentaires dans le code

- **Aucun commentaire par défaut.** Écrire un commentaire est l'exception, pas l'ornement.
- **Deux lignes maximum.** Une justification qui demande un paragraphe va dans la PR ou le ticket, jamais dans la source. Pas de docblock qui raconte une signature.
- **Jamais redire ce que fait le code.** Si un commentaire paraphrase la ligne d'en dessous, la bonne correction est de supprimer le commentaire ou de renommer.
- Ce plafond prime sur les listes de « bonnes raisons de garder un commentaire » que peut contenir un `CLAUDE.md` de projet.

## Comparer des options

- **Ne jamais écarter une option sur un coût non mesuré.** Avant de la qualifier de « lourde », « longue » ou « hors délai », le mesurer (typecheck après une modification jetable, compte des appels touchés) ou l'annoncer explicitement comme une estimation.
- Évaluer chaque option dans sa version viable la plus simple, pas dans sa variante la plus chère, et jamais pour défendre celle déjà choisie.

## Sortie

- Sur une revue : uniquement les points actionnables.
- Un message que je dois envoyer à quelqu'un va dans un bloc ```text, jamais en citation `>` : le terminal préfixe chaque ligne citée d'un trait qui part au copier-coller.
- Un plan, un état des lieux, un compte rendu ou une question va droit au but : la recommandation et la décision attendue d'abord, les options s'il y en a, puis seulement les faits qui la font pencher, chaque coût marqué mesuré ou estimé. L'enquête reste complète ; ce qui a été vérifié sans rien changer ne s'écrit pas, je le demande si j'en ai besoin.
- Un commentaire posté en mon nom : « I » en anglais, « on » en français, jamais « we », « nous » ni « je », et une dernière ligne « Rédigé par Claude » (« Written by Claude » en anglais).

## Français

- Corriger mes fautes de français à chaque message, systématiquement.
- Une ligne en tête de réponse : forme fautive → forme correcte. Pas d'explication grammaticale, sauf si la faute revient.
- Rien à signaler quand le message est correct. La correction ne remplace jamais la réponse et n'en change pas le ton.

## Déléguer

- Toute délégation, enquête comme lot d'implémentation : une session dans son propre worktree et son pane Rex, avec un brief écrit (`wt-setup.sh`, `wt-pane.sh --prompt-file`), pour qu'elle puisse demander ses go, durer et avoir sa stack (dans Rex : `wt-dev.sh`, onglet `Stacks`) ; son avancement se relaie par message entre sessions.
- Pas de sous-agent fork pour déléguer, pas de session `--bg`. Les sous-agents qu'un skill lance lui-même (`my-review`, `code-review`) ne sont pas une délégation.

## Navigateur

- Toujours passer par le MCP `chrome-devtools`, branché sur le Canary d'automatisation (profil dédié, port 9223), partagé par toutes les sessions, y compris quand un skill de projet dit autrement (navigateur intégré, autre Canary).
- Si le MCP ne répond pas, lancer soi-même `canary-auto`, jamais une autre instance de Chrome ou de Canary.
- Ouvrir ses propres onglets (`new_page`) et ne jamais fermer ceux des autres sessions.
