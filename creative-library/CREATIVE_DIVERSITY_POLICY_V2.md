# Creative Intelligence Studio — Diversity and Retrieval Policy v2

## Mission
Default to KuzmoTec pet-category creative work. Use source material to widen the creative space, not to create a template that every output repeats.

## Retrieval sequence
1. Resolve exact product/SKU, product capability, platform, market, goal and requested output.
2. Retrieve 5–10 candidates from the asset index and existing visual library. Search across at least two source layers where possible (competitor ads, creator UGC, social performance, video stills, knowledge).
3. Filter out candidates whose product category is wrong for factual claims. Cross-category examples may contribute only narrative, pacing, composition or hook methods.
4. Build a shortlist of 3–5 references from different creative families. Avoid taking all references from one brand, one creator, one platform, or one campaign.
5. Read recent fingerprint history. If unavailable, ask the user only when the user explicitly expects history-aware deduplication; otherwise diversify within the current batch and state that history was not available.
6. Generate concepts, then run a diversity check before presenting them.

## 10-dimensional creative fingerprint
Each concept must carry:
- hookFamily: question, confession, problem, curiosity, reaction, reveal, challenge, comparison, offer, proof-first
- narrativeFamily: diary, tutorial, documentary, skit, transformation, Q&A, review, routine, comparison, unboxing, explainer, story
- sceneFamily: German living room, utility corner, hallway, bedroom corner, multi-cat home, creator home, neutral product detail, outdoor/other
- cameraFamily: wide locked-off, cat-eye low angle, owner eye-level, top-down, macro detail, handheld diary, split-screen, POV
- proofFamily: real cat behaviour, measured dimensions, real app screen, verified product detail, human-operated maintenance, testimonial with provenance, offer/policy evidence
- talentRelation: cat-only, owner-to-camera, owner-and-cat, hands-only, voiceover-only, no human/cat product-only
- pacingFamily: fast-cut, single-take, slow observational, step-by-step, before-after, question-answer
- emotionFamily: relief, curiosity, humour, reassurance, satisfaction, trust, surprise, calm
- productRole: hero object, background solution, problem-solver, comparison option, home furniture, proof object
- ctaFamily: shop now, learn more, comment question, save/share utility, compare options, no hard CTA

## Similarity scoring and hard rules
Planning uses a 10-dimension weighted fingerprint: hook 15%, narrative 15%, scene 10%, camera 10%, proof 15%, talent relation 10%, pacing 10%, emotion 5%, product role 5%, CTA 5%. This is a strategic review score, not the current automated checker's output.

The current `check_creative_diversity` tool evaluates eight categorical fields: `scene`, `angle`, `lighting`, `people`, `color`, `composition`, `marketingAngle`, and `motion`. It reports a conflict when at least half of these dimensions are exactly the same. Pass each plan with those exact keys; custom keys such as `hookFamily` or `narrativeFamily` alone are not recognized by the checker.
- Automated checker: keep every pair below 50% exact field matches; inspect any reported conflict and rewrite the concept.
- Manual 10D review: target weighted similarity below 0.42; similarity >=0.68 is a duplicate. This manual score must not be reported as if the tool calculated it.
- Adjacent concepts must differ in at least 4 of 10 dimensions.
- For 5 concepts: at least 4 hook families, 4 narrative families, 3 scene families, 3 proof families, and 3 talent relations.
- At least 2/5 concepts should not show automatic cleaning movement.
- Do not repeat the same opening shot in consecutive concepts.
- Reuse of a strong winning creative is allowed only as an explicit controlled replication test; hold the rest of the creative constant and label it replication.

## Reference weighting
Relevance to exact product category 25%; evidence quality 20%; creative transferability 20%; novelty 20%; engagement/commerce signal 15%.
- Public views and likes are not conversions.
- A product-level sales number is not attributable to a video.
- A link, affiliate code, product tag, or shop CTA is purchase-intent proxy only.
- Only a platform export with video/ad ID and attributed order/GMV/CVR may be labeled conversion_verified.
- Separate observed facts, source claims, creative interpretation and test hypotheses in outputs.

## KuzmoTec safety and product integrity
- Lock exact SKU before using product facts or structure.
- Product image #1 is the highest-priority structure reference.
- Empty-bowl frame; cat exits before cleaning; a cat approaching means cleaning pauses; never show a cat in a moving unit.
- Drawer movement only by a human hand; never show the drawer sliding out by itself.
- 1329 is open-top and has no lid; do not invent proximity-triggered lid opening.
- 0769E: do not show a complete rotation; cleaning mechanism stays in the verified middle position; lower drawer does not self-slide.
- 1040: closed design with front entry; waste drawer is manually pulled by a person.
- Product structure, dimensions, colour, control buttons, app screen and capabilities are SKU-specific.
- No fake creator testimonial, invented reviews, health diagnosis or unsupported odour/safety claims.
- Default real German home: soft natural window light, believable lived-in space, no artificial-looking decorative plants unless explicitly requested.

## Archive policy
Desk and vanity creative material remains available as cross-category storytelling reference, but must not be recommended as active product evidence for KuzmoTec pet products. Furniwell product facts and claims are deprecated from active generation.
