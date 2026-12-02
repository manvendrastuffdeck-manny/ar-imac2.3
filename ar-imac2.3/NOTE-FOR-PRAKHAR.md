# Note for Prakhar: slow generation, repeated errors, and women's faces changing

**For:** the LK2.0 app (V1.3 handover, `LK2/LK2/Features/`) and the coding agent working on it.
**Date:** 2 Dec 2026.
**Read with:** [`README.md`](README.md): its section 5 (switch to OpenAI) and section 4 (the Style fix).

This note covers two problems seen on the phone:
- **Part A:** a picture takes far longer than the 40–50 s it should, and the app shows errors again and again.
- **Part B:** women's faces come out changed: a slimmer face, extra details added. The frame itself is right.

Both were measured with paid runs on **GPT Image 2.6 Sunburst**, quality high, through OpenAI directly. The Swift changes below have not been built in Xcode.

---

## Part A: why generation is slow and keeps failing

### A1. The app's own check rejects almost every PP2 picture, so each Try On view is made twice

This is the main cause.

- **What the check does.** `TryOnQC.check` fails any picture whose border is less than 55% near-white ("background is not the white studio"). That rule comes from the PP1 studio recipe, which asks for a seamless white studio.
- **What the default pack asks for.** The app's default pack is **PP2-PHONE**. It asks for *"Plain white wall behind, lit by soft daylight from a window"*, and a phone photo renders that wall light grey, not white.
- **Measured:** the same maths as `TryOnQC.whiteBackground`, run on 24 PP2 Try On pictures made today:

  | Pack | Pictures | Border near-white (median) | QC result |
  |---|---|---|---|
  | PP2-PHONE (app default) | 24 | 0.02 | **21 fail**, 3 warn |
  | PP1-STUDIO recipe | 8 | 0.85 | 0 fail, 1 warn |

- **What follows on the phone.** `TryOnConfig.maxAttempts = 2`, so every failing view is sent a **second time**, at double the time and double the cost. The second picture fails the same check. The customer then sees **"This one may be off. Tap to redo."**, and each redo costs two more generations.

**Fix.** `Features/TryOn/TryOnQC.swift`, in `check(_:pose:matched:)`, replace:

```swift
        // clean studio shots score 0.89 to 0.93: the shoulders reach the side edges
        if r.whiteBackground < 0.55 { r.failures.append("background is not the white studio") }
        else if r.whiteBackground < 0.8 { r.warnings.append("background is not fully white") }
```

with:

```swift
        // clean studio shots score 0.89 to 0.93: the shoulders reach the side edges.
        // Only PP1 asks for a white studio; a PP2 phone photo has a grey wall and must not be retried for it.
        if !PromptPack.current.isPhone {
            if r.whiteBackground < 0.55 { r.failures.append("background is not the white studio") }
            else if r.whiteBackground < 0.8 { r.warnings.append("background is not fully white") }
        }
```

The face count, face size and head-turn checks stay as they are.

### A2. The fal queue adds waiting on top of the generation

Today every picture goes through fal's queue: submit, then poll every 2 s, then download a PNG from fal's CDN. The fal client also gives up on a single request after 90 s, and on the whole job after 300 s.

**Fix.** README **section 5**: call OpenAI directly with `OpenAIClient.swift`. One request returns the picture.

Measured on OpenAI directly today, GPT Image 2.6 Sunburst, high quality:
- 1152×2048 (PP2 size): **22–28 s** for Try On, **27–33 s** for a Style scene.
- 1024×1536: 22–29 s.

### A3. The Style feed starts a generation for every card the customer pauses on, and never stops them

- **What triggers it.** `StyleFeed` calls `store.want(card, pid:)` after 0.7 s on a card. Each `want` makes a scene and then a look.
- **Nothing cancels it.** Once started, the work runs to the end, even after the customer has moved on.
- **What the customer sees.** Swiping through five cards starts up to ten pictures at once. The card actually on screen waits behind all of them: fal queues them, and on OpenAI they would hit the rate limit (429).

**Fix.** Allow at most two pictures in flight, and serve the newest request first, which is the card on screen. Add to `Features/Style/StyleStore.swift`:

```swift
/// At most two Style pictures in flight. The newest request goes first: that is the card on screen.
actor StyleGate {
    static let shared = StyleGate()
    private var free = 2
    private var waiting: [CheckedContinuation<Void, Never>] = []
    func enter() async {
        if free > 0 { free -= 1; return }
        await withCheckedContinuation { waiting.append($0) }
    }
    func leave() {
        if waiting.isEmpty { free += 1 } else { waiting.removeLast().resume() }
    }
}
```

In `generate(prompt:images:stand:folder:name:)`, after the stub branch and before the OpenAI call (README 5.5):

```swift
        await StyleGate.shared.enter()
        defer { Task { await StyleGate.shared.leave() } }
        return try await OpenAIClient(key: TryOnConfig.openAIKey).edit(prompt: prompt, images: images, size: StylePrompt.size).png
```

### A4. What to expect after A1 to A3

| Picture | Calls | Expected time |
|---|---|---|
| Try On, one view | 1 | about 25–35 s |
| Style, first look on a card | 2 in a row (scene, then look) | about 55–65 s |
| Style, another frame on the same card | 1 (the scene is reused) | about 30 s |

Style is two pictures in a row by design, so its first look cannot reach 40 s on Sunburst. **Optional, not yet tested for the face:** make the scene pass on `gpt-image-2.6-flare` (about 9 s) and keep the look on Sunburst. Test it with Part B's measure before shipping it.

---

## Part B: why women's faces change, and the fix

### B1. What was measured

**Setup:**
- **Faces:** 12 real store photos, 6 women and 6 men. Close-range selfies, as customers take them.
- **Product:** PID 244418 (Meller NURU, black square eyeglasses).
- **Model:** GPT Image 2.6 Sunburst, high quality.
- **Prompts:** the app's Try On prompt (PP2, `TryOnPrompt.build`), and the 2.1 studio recipe it was built from.
- **Repeats:** every woman was run twice per prompt.

**Measures:**
- **Identity:** ArcFace cosine similarity to the customer photo (`ar-imac2.1/scripts/identity.py`). Higher means the same face.
- **Face shape:** face width from 106-point landmarks.

**Before the fix**, Try On, front view:

| | Identity |
|---|---|
| Men | 0.776 |
| **Women** | **0.720** |

Women's faces come out 0.056 further from the real person than men's. Seen side by side, the model does the same things to every woman:
- **slims the face:** narrower jaw and cheeks, a sharper chin (about 6% narrower at the mouth line in the app's PP2 prompt);
- **makes the skin** lighter and smoother, removing marks and acne;
- **shapes and darkens the eyebrows;**
- **tints the lips** and makes the eyes slightly bigger and brighter;
- **in Style themes** (Date Night, Party, Ethnic) also adds a smile, makeup and jewellery.

Men get much less of this, and beards hide the jaw.

### B2. The cause

The prompts list what to **keep** ("keep the facial features exactly the same…"), but they never say what **not to add**. Asked for a "catalog portrait" or a nice phone photo, GPT Image falls back on its picture of a model's face, and for women that picture is retouched: slim, smooth, made-up. Nothing in the prompt stops it. The Style themes make it worse, because "an elegant dark evening outfit" or "festive Indian wear" brings makeup and jewellery with it.

One smaller point: when the face read says `facial_hair: "none"`, the Style prompt writes **"clean-shaven face"**, which is a male grooming phrase.

### B3. The fix: two paragraphs, for every customer

No gender detection is needed: the lines are safe for men too (see B4).

**`FACE_LOCK`:**

```
Face lock: copy the face from Image 1 as it is, not an idealised version of it. Keep the same face width at the cheeks and at the jaw, the same fullness of the cheeks, the same jawline and chin, the same eye size and eye shape, the same nose width and the same lip shape. Do not slim, narrow, contour or reshape the face, do not enlarge the eyes, and do not make the person look younger or more conventionally attractive.
```

**`NOTHING_ADDED`:**

```
Nothing added: keep the natural colour of the lips, the exact shape and thickness of the eyebrows, and the skin's own tone, marks, pores and blemishes. Add no lipstick, lip tint, eyeliner, kajal, mascara, blush or brow shaping unless Image 1 shows it. Keep any bindi, nose pin and earrings exactly as in Image 1 and add none.
```

Where they go:

1. **`Features/TryOn/TryOnPrompt.swift`, `build`.** Insert `FACE_LOCK` and `NOTHING_ADDED`, in that order, right after the `Person:` paragraph. Both are plain strings; `Image 1` there is the customer front image, so write it as `\(n) \(cf)` the way the Person line does, for side views where the front photo is image 2.
2. **`Features/Style/StyleModels.swift`, `StylePrompt.scene`**, with README 4.1 applied:
   - add one sentence to the end of 4.1's Face lock paragraph: `Do not make the person look more conventionally attractive.`
   - after it, add `NOTHING_ADDED` followed by: `The outfit does not bring makeup, jewellery or a new hairstyle with it.`
3. **`FaceAttributes.promptFacialHair`.** Change `case "none": return "clean-shaven face"` to `case "none": return "no facial hair"`.
4. **Bump the recipes**, so pictures made with the old wording are not served:
   - `TryOnConfig.recipe`: `"ar-imac2.1.p2"` → `"ar-imac2.1.p3"`.
   - `StylePrompt.recipe`: `"style.p2"` (after README 4.1) → `"style.p3"`.

### B4. Results with the fix

**Try On, front view, women.** Each face was run twice and the two scores averaged.

| Prompt | Before | After | Faces improved |
|---|---|---|---|
| App Try On (PP2) | 0.720 | **0.765** | **6 of 6** |
| 2.1 studio recipe | 0.718 | **0.757** | **6 of 6** |

**Men, app Try On:** 0.776 before, 0.763 after. That is within the run-to-run spread, and visibly the same: beards, tilak and hair all held. With the fix, women and men score the same.

**Style scene, Date Night theme, 4 women** (the two who changed most, plus two more):

| Prompt | Identity |
|---|---|
| App now | 0.751 |
| README 4.1 (2.3 Style fix) | 0.848 |
| **4.1 + B3** | **0.873** |

With 4.1 and B3 together, the face width, acne marks and bindi are kept, and there is no added smile or lip colour.

**Things that did not help:**
- **A tighter Try On frame** ("face about 40% of the width"): 0.751 against 0.765 without it.
- **OpenAI's `input_fidelity: "high"`:** GPT Image 2.x refuses it (`invalid_input_fidelity_model`) on 2.6 Sunburst, 2.6 Flare, 2.5 Sunburst and gpt-image-2.

### B5. What is not tested

- Side views.
- Other products.
- Other Style themes.
- The look pass (step B) with these lines. It already says "change nothing else" and sends the real face (README 4.2).
- The Swift build itself.

On the phone, check one woman's Try On and one Date Night look against her scan photo: face width, jaw, brows, lip colour, and any jewellery.

---

## Checklist

- [ ] A1: `TryOnQC` background check only for PP1.
- [ ] A2: README section 5 (OpenAI direct, `gpt-image-2.6-sunburst`).
- [ ] A3: `StyleGate` in `StyleStore.generate`.
- [ ] B3: `FACE_LOCK` + `NOTHING_ADDED` in `TryOnPrompt.build`; the Style scene additions; `"no facial hair"`; recipes `ar-imac2.1.p3` and `style.p3`.
- [ ] README sections 4.1–4.3 (Style identity fix), if not done yet.
- [ ] Build, then time one Try On view and one Style look on a phone. Expect about 30 s and 60 s.
