# Playbook: Canva Workflow

Claude can reach Canva through the connector: it can create designs, autofill brand templates, generate images, resize, and export.

## One-time setup (team)
1. Create a shared **Canva team folder** and invite everyone, then a **Brand Kit** per brand: colours, fonts, logo.
2. Make 2–3 **brand templates** with named text/image fields:
   - `Carousel 4:5`, with fields like `headline_1`, `body_1`, `image_1`, and so on
   - `Story 9:16`
   - `Thumbnail / cover`
3. Write the Brand Kit and template names into the brand's context file.

## How Claude builds a design
1. Write the copy first, following the playbook, and show it.
2. Autofill the brand template if one exists. Otherwise, create a design using the Brand Kit.
3. Resize for other platforms if the row asks for it.
4. Export PNG (social) or PDF (submission), save to `outputs/`, and share the Canva link.

## Naming
`<brand>_<format>_<YYYY-MM-DD>_<topic>` (e.g. `client_carousel_2027-01-15_launch-NM`, with initials at the end)
