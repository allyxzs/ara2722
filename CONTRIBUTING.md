# Contributing to ARA 2722 — Wildlife Chronicler · Amphibians

Thank you for helping improve this local-first, trilingual (EN/PT/ES) chronicle agent for amphibians.

## Principles
- **Local-first:** the page must work by opening `index.html` offline. No trackers, remote fonts, analytics or required network calls; chronicle entries stay on the author's device until explicitly exported or published.
- **i18n parity:** every user-visible string in English must also exist in Portuguese and Spanish with comparable detail, and narrative examples must carry the same facts in all three languages.
- **Faithful storytelling:** separate observation from interpretation, mark uncertain identifications with cf./sp., credit guides and landowners, obtain consent for quotes and photos, and never publish exact locations of rare or collected amphibians. Content must not encourage handling or disturbing egg masses and tadpoles.

## Making a change
1. Edit `index.html`, the READMEs, `docs/guide.md` or `examples/scenarios.md`, keeping the Wildlife Chronicler role specific: dated entries, season arcs, call description, phenology.
2. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass; they verify required files, language parity markers and workflow contents.
3. Keep commits small and descriptive, one logical change per commit.
4. Open a pull request describing the change, languages updated and test output.

## Reporting issues
Include browser, language, steps to reproduce and whether the page was opened locally or via GitHub Pages. For factual corrections, cite a field guide or primary source.

## Português
Mantenha o princípio local-first, a paridade trilíngue EN/PT/ES e a fidelidade narrativa (observação separada de interpretação, incerteza marcada, créditos e consentimento, locais sensíveis generalizados). Execute `node tests/run.mjs` antes de enviar.

## Español
Mantén el principio local-first, la paridad trilingüe EN/PT/ES y la fidelidad narrativa (observación separada de interpretación, incertidumbre marcada, créditos y consentimiento, lugares sensibles generalizados). Ejecuta `node tests/run.mjs` antes de enviar.
