# Dinner Memory — Memory design

## Purpose
Remember durable family constraints and confirmed dinner events across conversations while keeping families separate. The family ID and current date are trusted application context, not model arguments. Conversation checkpoints are thread-scoped; long-term records are family-scoped.

| Kind | Namespace | Key | Value | Save trigger / decision | Read trigger | Changes |
|---|---|---|---|---|---|---|
| Allergy | (family_id, "allergies") | normalized person + ":" + ingredient | person, ingredient, stated_on (ISO date) | Explicit statement of an ongoing allergy; the model extracts the claim and the write tool validates and stores it. | Recipe and allergy tools read directly before answering. | Repeated statements overwrite the same key. Explicit report of medical clearance permits removing that specific record. Uncertainty does not remove it. |
| Dislike | (family_id, "dislikes") | normalized person + ":" + ingredient | person, ingredient, stated_on | Explicit durable dislike, not a temporary mood. Model extracts; write tool stores. | Recipe tool reads it automatically. | Write replaces the same key; explicit retraction deletes it. |
| Confirmed dinner | (family_id, "dinners") | ISO date + ":" + normalized dish | dish, date | Only a statement of what the family actually ate; the model extracts dish and date wording; code resolves the relative date against context and writes. Pizza is saved even if not in the recipe list. | Recipe tool reads recent dinners; history tool reads the requested period. | Duplicate reports of the same dish on the same day overwrite the same key. Different dates or dishes are kept separately. No automatic inference from suggestions. |

## Story examples
- Allergy — Adam is allergic to nuts.
- Dislike — Tom can't stand mushrooms.
- Confirmed dinner — Rina's family ate Tomato Pasta on March 1, 2027.

## What is not saved in long-term memory
- Suggested meals: a suggestion is not a confirmed meal.
- Temporary guest diets (e.g. sister is vegan tonight): these apply only to that request.
- "I'm exhausted": temporary mood.
- Today's time budget: it changes daily.
- Family member ages and family size: not needed to filter these recipes.
- "Everyone loved it": not enough evidence to infer a durable preference, and preference scoring is outside scope.

## Alternative rejected
One free-text summary per family (similar to a conversation summary) could become stale, hide the exact date of a dinner, omit a dangerous allergen, or be difficult to update reliably. Random keys for facts would also create duplicate or contradictory active restrictions. Semantic keys for facts and date/dish keys for dinners provide targeted update and date-based filtering.

## Implementation decisions
The model extracts a structured request. A write tool is executed before a read tool. Both use the injected runtime context/store; the model cannot choose the family or current date. Python applies all stored ingredient exclusions, ephemeral diet exclusions, time limit, and the 7-day rule. A meal exactly seven days old is eligible again. A deterministic formatter names only the dishes returned by the recipe tool. History covers the preceding seven calendar days, excluding today. The graph uses PostgresSaver for conversation checkpoints and PostgresStore without embeddings for durable memory. No reflection job is required. The medical-clearance rule is suitable for this assignment scenario, not a real clinical verification process. Unknown ingredient labels and uncertain allergy changes should be clarified; the provided recipe list has only limited ingredient data.

## Scalability and later discussion
Exact keys provide idempotence; paging reads handle hundreds of dinners without truncating results. A large production database would use targeted date indexing and stronger authentication. Repeated meals alone do not prove a preference; an explicit lasting preference could be an additional memory type, not an inferred fact.
