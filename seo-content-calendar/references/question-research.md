# Question Research — People Also Ask + AnswerThePublic

This reference covers Phase 2.5: mining real searcher questions and turning them into
question-based content. The goal is content that wins Google's "People Also Ask" boxes and AI
Overviews, where question-shaped pages punch above their raw search volume.

## Sources, in priority order

1. **Google People Also Ask (PAA)** — free, reliable, and reflects live demand. This is the
   primary source.
2. **Keyword workbook** — question/long-tail phrases already in the client's keyword research
   (these come with local volume attached).
3. **AnswerThePublic (ATP)** — a bonus source. Rich question wheels, but results are gated behind
   a free account and a daily search limit. **Never create an account or log in on the user's
   behalf.** If ATP gates the results, skip it and lean on PAA + the workbook.

## People Also Ask workflow (Chrome)

1. Connect to the user's browser and open a tab.
2. Search each service with a **service-relevant seed**, not the bare noun. Bare terms pull the
   wrong sense and pollute the questions:
   - "demolition" → the 2015 film. Use **"building demolition"** or **"house demolition"**.
   - "excavation" → archaeology + medical. Use **"excavation construction"** or **"excavation cost"**.
   - "pond construction" → aquaculture/fish farming. Use **"backyard pond construction"** or pair
     with the workbook's "man made pond" terms.
3. Read the page with `get_page_text` and pull:
   - the 4 questions under **"People also ask"**, and
   - the **"People also search for"** terms (often phrasable as questions).
4. To go deeper, click a PAA question — Google expands it and loads several more. Repeat until you
   have enough. (Use `browser_batch` to navigate + read multiple services in one round trip.)

### Filtering rules
Keep only questions a prospective **customer** would ask before buying the service. Drop:
- Wrong-sense results (film, dictionary "is it X or Y?", archaeology, medical, fish farming).
- Pure trivia or definitions that don't map to a buying decision (a single "What is X?" is fine
  as an opener; don't keep five definition variants).
- Brand/competitor or location-name questions.

Clean each survivor into a natural, human-readable question: "What equipment is used for demolition?"

## Turning questions into calendar rows

**One blog per question.** Every distinct question you keep becomes its own `QUESTION` row — a
dedicated blog post titled with the question (e.g. "What Equipment Is Used for Demolition?"). Do
NOT bundle questions into a single FAQ roundup. Target 1,200–1,800 words each: open with a direct
2–3 sentence answer (inverted-pyramid for AI Overviews), then supporting detail, with FAQPage +
Article schema. Each `QUESTION` row links **up** to the service's pillar and **out** to the service
page, exactly like a keyword cluster, and all of a service's question blogs share one gold fill so
they read as a distinct Questions category.

## Example (Global Contractors, from live PAA)

| Service | Representative questions kept | Calendar treatment |
|---|---|---|
| Demolition | What is building demolition? · 3 types of demolition? · 4 methods of demolition? · What happens to demolition waste? · How long to demolish a building? | 5 question blogs |
| Excavation | What is excavation in construction? · 5-4-3-2-1 rule? · Types of excavation? · The excavation process? | 4 question blogs |
| Land Clearing | What is land clearing? · How much to clear land? · Land clearing methods? · Equipment used? · The process? | 5 question blogs |
| Forestry Mulching | What is forestry mulching? · Is it worth it? · Benefits? · Cost per acre? · Another name for it? | 5 question blogs |
| Site Prep | Steps of site preparation? · Types? · Activities included? · Checklist? | 4 question blogs |
| Pond Construction | How to build a pond step by step? · Types of pond construction? · Ideal depth? · Cost to build a pond? | 4 question blogs |
