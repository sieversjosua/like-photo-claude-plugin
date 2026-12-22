---
name: product-image-brief
description: Use when the user asks for new product images, lifestyle scenes or images with text callouts in like.photo. Turns a vague request into concrete image ideas and runs the generate and review loop.
---

# Product image brief

1. Find the product with `search_products`. If several match, ask which one. Call `get_product` to read its features, source photos and existing image ideas so the new image adds something the set does not have yet.
2. Pick the text mode:
   - `without_text`: the product in use, in a setting or in the studio, no text in the image.
   - `with_text`: the product with a short headline or benefit callouts.
3. Plan the idea:
   - The user knows what they want: `create_image_idea` with one to three sentences (place, surface, light, props, who uses it). Example: "on an oak workbench in a bright garage, tools in the soft-focus background, morning light".
   - The user wants suggestions: `suggest_image_idea` lets like.photo plan the next missing image.
   - For text images, only use facts from the product's features. Never invent specifications.
4. Call `generate_image` with the ideaId. The image takes one to three minutes. Where the result shows as a card, the card updates when it is ready; otherwise check `get_image` every 20 to 30 seconds. Do not call `generate_image` again while it runs.
5. Keep the product as it is. Do not ask for colors, shapes or labels the source photos do not show.
6. Only accept (`review_image` with `accept`) when the user clearly accepts a specific image. Accepting uses one image from their plan and can send it to their JTL shop. If the idea is right but the image has an error, use `changes_requested` with a short note; if the idea does not fit, use `idea_rejected`.
7. Use plain, factual language. No marketing superlatives.
