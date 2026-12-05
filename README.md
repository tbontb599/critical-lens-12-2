# Critical Lens · §12.2 Critique Bank

An interactive practice page where students read short "AI explanations" of Mendelian genetics, decide whether each is accurate or contains an error, mark where the error is, and justify their decision. Content covers OpenStax *Biology 2e* §12.2, Characteristics and Traits.

Part of the ELEC631 (Fall 2026) project.

**Point of contact:** Yifan Li (heyefanlee@gmail.com)

## Open it

`index.html` is a single self-contained file. No server, build step or install is needed.

- Locally: download the repository and double-click `index.html`.
- Online: enable GitHub Pages (Settings → Pages → Deploy from branch → `main`, folder `/root`). The page is then served at `https://<user>.github.io/<repo>/`.

Any modern browser works, on desktop or phone.

## What's in the repository

| Path | Contents |
|---|---|
| `index.html` | The full page: layout, styles, the 25 items, diagrams and scoring logic |
| `data/ELEC631_Critical_Lens_12_2_with_Principles.xlsx` | The source item bank: student-facing questions, answer key, principles and notes |

## How the page works

For each of the 25 items the student:

1. **Marks** any sentence or part of the diagram they doubt.
2. **Judges** the explanation: Accept (accurate) or Challenge (contains an error).
3. **Justifies** the decision in writing, with a correction or a defense.
4. **Reviews** feedback: reference answer, a transferable principle, the misconception tested and the §12.2 subsection that settles it, then revises their reasoning.

The bank has 10 Accept and 15 Challenge items. Each statement is split at clause boundaries into clickable parts, and only the faulty part is a graded target. When a diagram carries the same error, that region counts as a correct location too.

Scoring is shown at the top of the page and tracks three measures separately:

- **Errors caught**: Challenge items correctly challenged.
- **Located**: of those, items where a target was marked, with at most one other spot marked and not every other spot marked. Marking everything does not earn credit.
- **Accurate accepted**: Accept items correctly accepted.

Each student gets their own random question order, kept between visits, and no two questions on the same topic appear back to back. Questions are numbered by position in that order; the bank item numbers below are fixed.

### Instructor view

Students do not see the answer key. To turn on instructor view, open the page with `#instructor` at the end of the address, for example `index.html#instructor` or `https://<user>.github.io/<repo>/#instructor`. This shows:

- the **Answer key** button, which reveals every verdict, error location and feedback panel and lists items in bank order;
- the item blueprint at the bottom of the page.

Instructor view stays on in that browser until you click **Leave instructor view**. Anyone who knows the address can open it, so it hides answers from casual viewing rather than securing them.

Progress is saved in the viewer's browser (`localStorage`) only. Nothing is sent to a server, and student answers are not collected.

## Editing items

All item data lives in the `ITEMS` array inside `index.html` (search for `const ITEMS=[`). Each item looks like this:

```js
{id:2, title:'Yellow seeds and genotype', lo:1, fmt:'Text', diff:1,
 verdict:'flawed',            // 'accurate' (Accept) or 'flawed' (Challenge)
 topic:'Genotype vs. phenotype', fam:'Genotype vs. phenotype',
 claims:[['a', `A pea plant with yellow seeds`],   // [id, text] per clickable part;
         ['b', `must have genotype ${g('YY')},`],  // parts are joined with spaces
         ['c', `because seed color uniquely identifies the plant’s two alleles.`]],
 errors:['b','c'],            // ids of the graded targets (statement parts or diagram regions)
 fig:()=>{...},               // optional SVG diagram; clickable regions use HIT(id, ...)
 parts:{f1:'the gamete labels'},          // names shown for diagram regions
 fb:{summary:`reference answer`, principle:`transferable rule`,
     mis:`misconception tested`, anchor:`§12.2 subsection`},
 related:[3,1]}               // items suggested next
```

Genetic notation uses the helper `g('C{R}C{W}')`, where `{…}` becomes a superscript. Diagrams in Challenge items are wrong on purpose and should not be reused as reference material.

A diagram region shares an id with the statement part it illustrates, so marking either one highlights both.

`fam` groups items by topic; the shuffle keeps items with the same `fam` apart. The page currently holds 25 items, and a few counters in the script assume 25, so adding or removing items also means updating those numbers.

## Sources and provenance

- Content: Clark, Douglas and Choi, [*Biology 2e*, §12.2 Characteristics and Traits](https://openstax.org/books/biology-2e/pages/12-2-characteristics-and-traits), OpenStax, CC BY 4.0.
- The "AI explanations" are human-authored simulations written for this exercise. They are not logs of real model output.
- Diagrams are original schematics drawn for this bank.
- Instructor review and pilot testing are recommended before classroom use.
