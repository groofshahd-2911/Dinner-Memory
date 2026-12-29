# Dinner Memory

[Open the executed notebook in Google Colab](https://colab.research.google.com/github/groofshahd-2911/Dinner-Memory/blob/main/dinner_memory.ipynb) · [View on GitHub](dinner_memory.ipynb) · [Reflection](reflection.md)

This LangGraph dinner assistant uses a family's stated restrictions, available time and confirmed meals to filter the 12 recipes in [recipes.json](recipes.json). The notebook includes the graph drawing, live answers and Store listings. You can review the saved results without running any cells or supplying credentials.

## Live test results

The saved Colab outputs from the OpenAI and Supabase run meet the expected outcomes for all eight tests. Dates below are the simulated dates in March 2027. Counts refer to the family queried in that test.

| Test | Date | Observed answer and memory behavior | Records |
|---|---|---|---:|
| T1 | Mar 1 | Saved Adam’s nut allergy and Tom’s mushroom dislike before offering Tomato Pasta, Vegetable Stir-Fry and Cheese Omelette. | 2 |
| T2 | Mar 2 | Recorded Tomato Pasta for Mar 1 and suggested Cheese Omelette. | 3 |
| T3 | Mar 3 | Recorded pizza for Mar 2 and suggested Cheese Omelette again. | 4 |
| T4 | Mar 4 | Offered only Vegetable Stir-Fry. The vegan guest created no permanent restriction. | 4 |
| T5 | Mar 5 | Recorded Vegetable Stir-Fry for Mar 4 and offered only Cheese Omelette. | 5 |
| T6 | Mar 8 | Removed Adam’s allergy after reported medical clearance and offered Pesto Gnocchi and Cheese Omelette. | 4 |
| T7 | Mar 8 | Recalled Tomato Pasta, pizza and Vegetable Stir-Fry with the correct dates. No omelette appeared in history. | 4 |
| T8 | Mar 8 | Reported that Dan’s allergy information was unknown without mentioning Rina. | 0 |

The persistence check before T6 shows the same five records as T5. The final Store contains three dinners and Tom’s dislike for Rina. T8 shows zero records for Dan.

![Supabase Store after T8 showing three dinner events and one dislike](supabase-store-after-t8.png)

**Evidence note.** The saved reset cell shows a KeyboardInterrupt at the confirmation prompt, so that cell does not document a completed initial reset. T1 shows exactly the two expected records. The notebook retains the original execution counts, diagnostics, graph and outputs. Only the final Markdown placeholder was completed with the supplied screenshot and reflection.

## How the agent uses memory

The chatbot extracts a structured request with OpenAI. Python validates claims against the message, then LangGraph runs the memory tool before the appropriate recipe, history or allergy tool. The caller supplies the family and date through runtime context. PostgresSaver separates conversation checkpoints by family-prefixed thread ID. PostgresStore keeps allergy, dislike and dinner records in family-specific namespaces without embeddings.

The recipe tool applies ingredient exclusions, temporary diets and the inclusive time limit in Python. A meal becomes eligible again exactly seven days later. History includes the seven preceding calendar days. Pizza can appear in confirmed history but cannot be recommended because it is outside the catalog. The ingredient labels are simplified coursework data and cannot establish real-world allergy safety.

## Reproduce in a separate homework environment

1. Open the Colab link and save a working copy. Download the original [recipes.json](recipes.json) for the upload cell.
2. In Colab Secrets, grant the notebook access to `OPENAI_API_KEY` and `SUPABASE_DB_URI`. Use the Session pooler connection string for your own Supabase project. Keep both values out of notebook cells and outputs. Model calls may incur charges.
3. Run setup through the helper definitions, uploading the catalog when prompted. The starter initializes the `dinner_homework` schema, checkpoint and Store tables and enables row-level security.
4. For a fresh test series only, run the reset cell and enter `RESET`. This deletes both homework families’ long-term records. Confirm both counts are zero. Run T1–T5 in order and inspect each Store listing.
5. Stop after T5. Choose **Runtime → Restart session**, then rerun setup through the helpers. Skip reset and T1–T5. Verify five Rina records in the persistence cell and run T6–T8. Each test creates a fresh thread.

See the [approved memory design](memory-design.md) for the key structure and update rules, and the [development prompts](prompt.md) for the implementation history.
