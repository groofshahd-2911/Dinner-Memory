# Prompts given to Codex

## Phase 1

You are an expert Python, LangGraph, and AI Agent developer.



I have attached:

- The official Dinner Memory homework requirements PDF.
- The original starter project ZIP.
- My approved memory-design.md.

**Phase 1 — Analysis and Planning**

1. Read all attached files carefully.
2. Analyze the assignment requirements and existing starter code.
3. Validate my memory design against all eight required tests (T1–T8).
4. Identify potential issues, missing requirements, and security considerations.
5. Propose a step-by-step implementation plan for Google Colab, LangGraph, OpenAI, and Supabase.

Preserve my memory design decisions, including recording pizza as a confirmed dinner without recommending it as a recipe.



Do not write implementation code yet. Do not modify Supabase or GitHub. Wait for my approval before proceeding to Phase 2.

## Phase 2

I approve Phase 1 and the proposed memory architecture.



Proceed with **Phase 2 — Implementation and Local Validation**.

### Implementation requirements

1. Build the complete Google Colab notebook using the original starter code and recipes.json.
2. Preserve all approved decisions in memory-design.md.
3. Add the three explicit story examples to memory-design.md without changing its design.
4. Implement the LangGraph chatbot, structured extraction, four tools, and deterministic recipe filtering.
5. Use PostgresStore and PostgresSaver with trusted runtime context.
6. Implement robust family isolation, date calculations, recipe-name normalization, and allergy handling.
7. Preserve the original ask(), show_store(), and clear_store() interfaces.
8. Include the actual LangGraph visualization.
9. Prepare all eight official tests using the exact original messages and dates.
10. Clearly separate T1–T5, the mandatory runtime restart, and T6–T8.

### Validation

- Run local unit tests wherever possible.
- Verify duplicate prevention, the seven-day boundary, temporary restrictions, uncertain allergy removal, and family isolation.
- Check notebook syntax and dependency compatibility.
- Keep the code simple, readable, and suitable for a university assignment.
- Never fabricate test outputs or claim that live Supabase tests passed.

### Deliverables

- dinner-memory.ipynb
- memory-design.md
- Original recipes.json
- prompt.md containing the actual prompts from Phase 1 and Phase 2
- README.md
- .gitignore
- Local test results

Do not hardcode or expose

## File organization request

תשמור את הקבצים בקובץ ארוחת ערב

**Phase 3 — Live Testing and Debugging**



The Supabase connection is working, and the LangGraph agent successfully writes persistent records.



However, the actual OpenAI-powered tests produced the following failures:

- T1: Returned "Please clarify the restriction, meal or date before I proceed." Zero records saved.
- T2: Returned the same clarification. Zero records saved.
- T3: Correctly saved pizza dated 2027-03-02, but returned dinner history instead of recommending Cheese Omelette.
- T4: Returned an unnecessary clarification instead of recommending Vegetable Stir-Fry.
- T5: Returned an unnecessary clarification. The confirmed stir-fry dinner was not saved.

Investigate the real structured extraction, validation, intent classification, and graph routing.



Identify the root cause rather than guessing. Add safe diagnostic outputs showing the extracted request and selected tool without exposing credentials.



Fix the general agent behavior. Support multiple memory updates combined with a recommendation request. Do not hardcode the official test messages or expected answers.



Preserve the approved memory design, original recipes, official test messages, Supabase connection setup, family isolation, and seven-day filtering.



Clearly distinguish offline tests from live OpenAI and Supabase tests.



Provide the corrected notebook and explain exactly which cells were changed. Append this prompt to prompt.md.



Do not modify Supabase directly or publish to GitHub. Wait for my approval before proceeding to the final submission.

**Phase 3.1 — Targeted validation fix**



The new live diagnostics revealed the remaining T1 failure:



validation: {"index": 2, "action": "dinner", "reason": "unsupported_claim"}\
write: rejected



The model extracts an unsupported dinner event alongside the legitimate allergy and dislike updates. The current validation rejects the entire batch.



Fix this general failure pattern:

- An unsupported dinner suggestion or future meal must never be stored.
- Distinguish meal recommendations from confirmed consumption.
- Retry incorrect structured extraction when necessary.
- Do not discard independently validated allergy and dislike updates merely because an unrelated dinner candidate is invalid.
- If a genuine safety restriction cannot be resolved, fail safely instead of recommending potentially unsafe meals.
- Preserve write-before-read ordering.

T2 and T3 now return Cheese Omelette correctly and store their respective confirmed dinners. Their memory state is still incomplete because T1 failed.



Add a regression test for a mixed batch containing valid permanent restrictions and an unsupported dinner event.



Do not hardcode any official test messages, recipe answers, or family information.



Preserve the working Supabase configuration and existing architecture. Make only the necessary corrections, run regression tests, and provide the updated notebook. Append this prompt to prompt.md.

**Phase 4 — Final Submission and GitHub Publication**



All eight official live tests T1–T8 have passed using OpenAI, LangGraph, and Supabase. The final Supabase Store contains exactly four records for Rina and no records for Dan. Adam's allergy was successfully removed.



I am providing the executed Google Colab notebook and the authentic Supabase screenshot taken after T8.



Prepare the final submission according to the official assignment requirements.

1. Preserve the executed notebook and all real test outputs, including the graph visualization.
2. Include the approved memory-design.md.
3. Include the original recipes.json.
4. Update prompt.md with the actual prompts used throughout development.
5. Include the authentic Supabase screenshot.
6. Write reflection.md with 4–6 sentences describing the actual T1 failure, validation problem, correction, and differences from the class memory architecture.
7. Update README.md with setup instructions, architecture, and verified test results.
8. Scan all files, notebook outputs, and Git history for exposed credentials.
9. Do not fabricate, replace, or regenerate test evidence.
10. Verify that all mandatory assignment requirements are satisfied.

Publish the final project to a new public GitHub repository named **Dinner-Memory** under my account groofshahd-2911.

Provide the verified public GitHub repository link and the accessible Google Colab notebook link.

Do not modify Supabase or any existing GitHub repositories. Do not rerun or reset the official test series unnecessarily.

Report the final submission checklist and any remaining limitations.
