# Putting two people in one photo

**First decide which parts of the picture may change.** If both people can move, start with two portraits. If a particular room or group must stay in place, start with that photograph and mark where the newcomer belongs. If the original face pixels matter, keep those pixels on a separate layer.

This field guide comes from the team behind [AI Photo Combiner](https://aiphotocombiner.org/). We maintain the linked tools. Both worked examples use fictional adult references and recorded Nano Banana 2.1 outputs. They illustrate visual checks. They cannot establish how well a model reproduces a real person's likeness.

| What you need | Best starting point | What can go wrong |
|---|---|---|
| Two independent portraits in a new setting | [Case 1](#case-1-two-portraits-at-one-table) | Facial features migrate between people |
| A particular seat in an existing room | [Case 2](#case-2-keep-the-room-and-fill-one-chair) | The model moves furniture to make space |
| An unchanged face in an existing photograph | [Layer workflow](#when-the-face-must-stay-unchanged) | Resampling or retouching alters original pixels |
| An honest comparison of two originals | [Side-by-side layout](https://aiphotocombiner.org/put-two-photos-side-by-side) | Cropping can hide differences |

## Case 1. Two portraits at one table

| Portrait A | Portrait B |
|---|---|
| ![Adult with short curls, hoop earrings and a cream shirt](examples/woman.webp) | ![Adult in an open blue shirt over a white T-shirt](examples/man.webp) |

![Generated outdoor cafe scene with both adults at a small table](examples/together-result.webp)

**What to check first.** Cover the right half of the result. Compare A's brow shape, eye spacing, hairline and smile to A alone. Then repeat with B. Matching shirts make it easy to overlook a different jaw or mouth. Use the full-size files. If a feature is hidden, mark it unscorable.

**What happened here.** A appears on the left and B on the right. The cream and blue shirts remain separate. B now tilts his head. The background includes other diners. The request specified a cafe and left the setting open, so the outdoor table is consistent with it. Do not count left/right placement as a successful instruction in this run. The prompt never specified it.

[Exact prompt and settings](tests/together.json) · [Two-person workspace](https://aiphotocombiner.org/put-two-people-together)

### A stricter prompt for the next attempt

> Seat the adult from image 1 on the viewer's left and the adult from image 2 on the right. Keep their faces separate and fully visible. Show both at the same distance from the camera in a waist-up photograph. Soft window light comes from the viewer's left. Leave a gap between their shoulders. Show exactly two people in the frame.

This is a proposed variation. The displayed result used the recorded prompt above.

## Case 2. Keep the room and fill one chair

| Base scene | Portrait to insert |
|---|---|
| ![Empty cafe with a round table and a window on the left](examples/cafe.webp) | ![Portrait A in a cream shirt](examples/woman.webp) |

![Generated result with the adult in the left seat, a cup on the table and an empty right chair](examples/add-person-result.webp)

Look at the **right chair, round table edge and left window** before judging the face. All three are useful anchors. The requested left chair is occupied and the opposite chair stays empty. A cup appears on the previously bare tabletop. That extra prop is a visible failure if the brief requires an unchanged tabletop. It is easy to miss at thumbnail size.

For the next attempt, keep the images and settings fixed and add one instruction, “Keep the entire tabletop bare.” If the table is important enough that a second miss would be costly, mask the seat and leave the tabletop outside the edit.

[Exact prompt and settings](tests/add-person.json) · [How to match light and shadows](https://aiphotocombiner.org/blog/blend-two-images-naturally)

## A quick diagnosis before spending another credit

| Symptom | Check | Change one thing |
|---|---|---|
| Head looks too large | Compare head size to someone at the same distance. A nearby person should look larger. | Use a source taken from farther away if a close selfie exaggerates the nose. |
| Subject seems to float | Inspect the chair edge, shoes and floor at full size. | Ask for contact shadows at each point of support. |
| Face looks pasted on | Compare the bright cheek with the window and shadows in the base. | Pick a portrait lit from the same side. |
| People look like siblings | Compare each face separately with the correct source. | Assign each reference to a distinct position and remove shared appearance adjectives. |
| Wrong gaze | Trace an imaginary line from each pair of eyes. | Ask both to look at the lens before trying an interaction. |
| A hand disappears | Trace the sleeve to the wrist through every overlap. | Separate the arms or crop above both elbows. |
| Walls lean or chairs change size | Extend parallel table edges toward their vanishing point. | Choose a reference shot closer to the base camera height. |

## When the face must stay unchanged

Duplicate the base, import the portrait on its own layer and keep a locked source copy. Use a mask to hide the original background. Work around hair at full zoom. Restrict relighting and generative edits to the surroundings. If unchanged pixel values matter, preserve the face at its original size and orientation, move by whole pixels, and export losslessly in the same color space. Align a copy of the original face over the export and use Difference mode to check the protected area. A visually similar generated face is insufficient for this requirement.

For a less strict likeness check, see the [face review walkthrough](https://aiphotocombiner.org/blog/combine-photos-keeping-faces-recognizable).

## Repeat a comparison

1. Use the same consented adult inputs, in the same order, with the same crop, resolution setting and task. Avoid customer photos, public figures or private images you lack permission to process.
2. Write down required placements and objects before generating. Record every attempt, including timeouts. Save original outputs before changing format.
3. Hide model names, vary the order and review each result twice, first as a whole and then at full size. Use the [review sheet](tests/review.csv) and [rubric](tests/README.md).
4. Report failed requests separately from visual mistakes. One pair only supports observations about that pair. Label generated composites when sharing, especially if the people never met.

## Provenance and reuse

Both examples were generated on November 3, 2026 via Kie at 1K, 4:3. The files here are display WebPs. Each record includes the original output checksum and a separate checksum for the displayed copy. The 10-credit figure is a product quote per example. No customer balance was charged. The [file manifest](SHA256SUMS) covers this package's images and test records.

To check the package on macOS or Linux, run `shasum -a 256 -c SHA256SUMS` from this directory. Copy the blank review sheet before editing it. Obtain permission before redistributing portraits.
