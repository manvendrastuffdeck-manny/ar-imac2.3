# AR-iMac 2.3: OpenAI direct + the Style ("Best of You") identity fix for the LK2.0 app

**For:** the LK2.0 iOS app (V1.3, `LK2/LK2/Features/`) and the coding agent working on it.
**This is the latest build. Read this first; the 2.1 and 2.2 folders are history.**

**New, 2 Dec 2026: read [`NOTE-FOR-PRAKHAR.md`](NOTE-FOR-PRAKHAR.md) as well.** It explains why generation is slow and keeps showing errors: the app's own check rejects almost every PP2 picture, so each one is made twice. It also explains why women's faces come out slimmed and made-up. Both come with tested fixes.

2.3 makes two changes to the app. Do them in this order:

1. **Section 5: switch from fal to OpenAI.** The app calls OpenAI's API directly with an OpenAI API key, on **GPT Image 2.6 Sunburst** (`gpt-image-2.6-sunburst`). fal is no longer used anywhere. Prompts, image order, sizes, the QC retry, the cache and every screen stay the same. Only the transport changes.
2. **Section 4: the Style identity fix.** It explains what went wrong with faces in the Style tab ("Best of You"), what was measured, and which Swift lines to change. Try On needs one prompt addition for women's faces (the note, B3).

Date: 1 Dec 2026 (OpenAI switch added 2 Dec 2026). Built from the app's handover folder `LK2-V1.3-TryOn-Handover` (V1.3, build 4).

---

## 1. The problem as reported

On the phone, generated pictures showed:
- the **face structure distorted**: a slimmer face, a different jaw, a different smile;
- the **eye colour changing**.

The same 2.1 temple-locked pipeline run on a Mac does not show this.

## 2. The cause

The Try On slide and the Style tab are built differently.

| | Try On slide | Style tab (Best of You) |
|---|---|---|
| Calls per picture | **1**: real photo + product → picture | **2**: real photo → scene (step A), then scene + product → look (step B) |
| What step B sees of the customer | n/a | **only the generated scene**, never the real photo |
| Pose and expression | neutral, eyes to lens | the theme's: "laughing as if mid-conversation", "a warm, easy smile", "catching their breath" |
| Light on the face | soft, even | the theme's: night mode, string lights, candlelight, diyas |
| Face size in the picture (PP2) | about a third of the width | "from the waist up, the face about a fifth of the picture's width" |

Each of these pushes the model to **redraw** the face rather than copy it:

1. **Step A invents a new face.** A small face, a new expression and coloured light, all in one generation from a head crop. The model fills in what it cannot copy, and what it fills in is a "prettier", slimmer, more generic face. Under warm or night light the eyes also come out darker.
2. **Step B builds on step A's face and never sees the real person.** Its only face reference is step A's picture. Whatever step A changed is locked in, and step B redraws the face once more.
3. **`StyleBlend` keeps step B's eye area.** The merge takes every pixel in the eye band that changed by more than about 4.5%. If step B redrew the irises a different colour, those pixels change by more than that, so the merge keeps them.

Try On has none of this: one call, the real photo as the identity source, neutral light and expression.

**Two older causes, already fixed in the app but still on some phones:**
- Scans made **before 18 Nov 2026** were saved as **mirror images** (Round 3b in the build notes). Every picture made from such a scan shows the face left-right reversed: parting, moles and any asymmetry. Rescan.
- Builds before 18 Nov showed step B's grainy picture without the merge.

## 3. What was measured

Paid A/B on 1 Dec 2026:
- **Model:** GPT Image 2.5 Flare, quality high: the model the app then called through fal (`openai/gpt-image-2.5/flare/edit`). After section 5 the app calls GPT Image 2.6 Sunburst on OpenAI directly. The prompt fix does not depend on the model.
- **Face:** one **fictional** generated face.
- **Product:** PID 256691 (Dark Knight 2.0), Party theme, PP2-PHONE pack.
- **Prompts:** the app's exact strings, rebuilt from `TryOnPrompt.swift`, `StyleModels.swift` and `packs/PP2-PHONE.json`.
- **Size:** **1152×2048**. The API accepts it (2.2 listed this as unverified).

**The target: what the working pipeline gives.** These are three products, rendered on real customer photos with the 2.1 temple-locked recipe:
- one pass from the customer photo, no scene pass;
- the same identity paragraph as the app's Try On;
- the generated side views next to the catalog temple, so the logo can be checked.

The face, eye colour and temple logo all hold. The Style tab should come out like this after the fix.

![VC Sun Metal Aviator](samples/tryon_vc-sun-metal-aviator_147043.jpg)
![Dark Knight 2.0](samples/tryon_dark-knight-2_256691.jpg)
![Meller SHIPO Aviator](samples/tryon_meller-shipo-aviator_238524.jpg)

"Right" and "Left" are the customer's own right and left. The pipeline's pose names are in picture space, so pose `left` means the nose points to the picture's left edge, which is the customer turning to their right.

**The A/B measurement** behind the fix (numbers below) was run on a fictional face, so it says nothing about any real person.

Identity is the ArcFace cosine similarity to the real photo (`ar-imac2.1/scripts/identity.py`). Glasses lower the score by themselves, so compare pictures with glasses to pictures with glasses, and scenes to scenes.

| Picture | Glasses | Identity | What the eye sees |
|---|---|---|---|
| A: 2.1 studio recipe (PP1 wording) | yes | 0.70 | right face |
| B: app Try On, PP2 | yes | 0.72 | right face. **Try On is fine.** |
| C1: app Style scene, PP2 (now) | no | 0.81 | **face slimmed, jaw changed, open smile, darker eyes** |
| C2: app Style look, PP2 (now) | yes | 0.73 | C1's changed face, with the frame |
| **D1: fixed Style scene** | no | **0.91** | face width, jaw and expression kept |
| **D2: fixed Style look** | yes | **0.77** | D1's face, with the frame |

One face and one theme, so the scores are indicative. The direction is clear, though, and it matches the report from the phones.

**Cost of the fix:** step B sends one more image (the real face), about +$0.01 per look. Step A costs the same as before.

## 4. The fix: Swift changes

All changes are prompt strings and one extra image. Call order, cache layout, the temple gate, `StyleBlend` and every screen stay as they are.

### 4.1 `Features/Style/StyleModels.swift`: `StylePrompt.scene`

1. **Add a Face lock paragraph** right after the `Person:` paragraph (both packs):
   ```
   Face lock: the same face width, jawline, cheeks and chin, the same eye shape, eye size and eye colour, the same nose and lips as Image 1. Do not slim, reshape, sharpen, beautify, smooth or age the face.
   ```
2. **Replace the Pose paragraph's rule sentence.** The theme's body pose stays and its expression goes.
   - **Now:** `Pose: \(s.pose). The head is turned no more than 20 degrees from the camera, both eyes and the bridge of the nose are clearly visible, and nothing touches or covers the face.`
   - **New:**
     ```
     Pose: \(s.pose). Head facing the camera, turned no more than 15 degrees, with a relaxed expression close to Image 1's: at most a soft, closed-mouth smile, no laughing. Both eyes and the bridge of the nose clearly visible, nothing near the face.
     ```
3. **Theme poses: remove the expressions.** These are the `pose` strings in the theme table, both packs:

   | Theme | New `pose` |
   |---|---|
   | Work | `seated at the desk, body turned slightly towards the camera, one forearm resting on the desk, looking into the lens` |
   | Holiday | `standing at the rail, body turned slightly towards the camera, looking into the lens` |
   | Party | `standing, holding a glass at chest height, body turned slightly towards the camera, looking into the lens` |
   | Date Night | `seated at the table, leaning in a little with one hand resting on the table, looking into the lens` |
   | Ethnic Vibes | `standing, body turned slightly towards the camera, poised, looking into the lens` |
   | Diwali | `standing, relaxed, looking into the lens` |
   | Sportswear | `standing after a run, relaxed, looking into the lens` |

4. **Shot paragraph: a bigger face, with neutral light on it.**
   - **PP2-PHONE, now:** `Shot: vertical 9:16 photo framed from the waist up, with natural head-to-shoulder proportions, the face about a fifth of the picture's width, and a little open space above the head. Taken by a friend with a phone's main camera at chest height, about 2 m away: not a selfie, so the face is not stretched by the wide lens. The setting behind stays recognisable and mostly in focus. Light: \(s.packLight).`
   - **PP2-PHONE, new:**
     ```
     Shot: vertical 9:16 photo framed from the chest up, the face about a third of the picture's width, with natural head-to-shoulder proportions. Taken by a friend with a phone's main camera at eye level, about 1.5 m away: not a selfie. The setting behind stays recognisable. Light: \(s.packLight) on the setting; the face itself is lit by soft, neutral white light, so the skin tone and eye colour stay exactly as in Image 1.
     ```
   - **PP1-STUDIO:** keep its Shot paragraph. Replace its final `\(s.packLight).` with:
     ```
     \(s.packLight) on the setting; the face itself is lit by soft, neutral white light, so the skin tone and eye colour stay exactly as in Image 1.
     ```
   - **Note:** the waist-up framing came from the 2.2 PP2 pack, to fix "the face is too big in the card". The card crops at 9:16 now, so chest-up with a third-width face still leaves room. If the face reads too large in the card, go to "a quarter of the picture's width". Do not go back to a fifth: that is where the face starts being invented.
5. **Bump the recipe** so cached pictures made by the old wording stop being served: `static var recipe` → `"style.p2" + …` (was `"style.p1"`).

### 4.2 `Features/Style/StyleStore.swift`: `ensureLook`: send the real face

After the scene image and before the product views, add the scan's front photo:

```swift
var images = [FacePrep.dataURI(sceneData, mime: scene.pathExtension == "png" ? "image/png" : "image/jpeg")]
// 2.3: the real face, so step B copies the customer, not step A's version of them
guard let front = try? Data(contentsOf: TryOnFiles.scanPhoto(.front)) else { throw TryOnError.noScan }
images.append(FacePrep.dataURI(front))
// then the product views, as now
```

### 4.3 `Features/Style/StyleModels.swift`: `StylePrompt.look`: the new image order

The product images move up by one (front = 3, three-quarter = 4 when present, temple = 4 or 5):

```swift
let pf = 3, t = hasThreeQuarter ? 5 : 4
let three = hasThreeQuarter ? " Image 4 is the same product at a three-quarter angle." : ""
```

- **First paragraph:**
  ```
  Image 1 is a photograph of the customer. Image 2 is a plain photo of the same customer: it is the reference for the face. Image \(pf) is the product from the front: \(info.eyewear).\(three) Image \(t) is the same product from the side, showing the temple arm.
  ```
- **Second paragraph:** keep it and add one sentence at the end:
  ```
  The face, eye shape and eye colour seen through the lenses must stay those of Image 1 and Image 2.
  ```
- **Frame front:** `as Image 2` → `as Image \(pf)`.
- **Temples:** already uses `Image \(t)`.
- **Everything else is unchanged.**

### 4.4 Optional, not yet tested: `StyleBlend.swift`: protect the irises

For **clear-lens eyeglasses only** (not sunglasses), take the eyes themselves from the scene, so a recoloured iris in step B can never survive the merge:
- Vision already gives the `leftEye` / `rightEye` regions in `eyes(in:)`.
- Draw each region as a filled polygon, grown by about `0.04 * ipd`.
- Multiply `mask` by its inverse before `CIBlendWithMask`.

Try 4.1 to 4.3 first. With the real face in step B, this may not be needed.

### 4.5 Try On: no change needed

In the test, the app's Try On prompt (B) kept the face as well as the 2.1 studio recipe (A). One optional line, already in the Mac recipe, covers customers who scan with their glasses on (the app's intro asks them to take them off, but not everyone will). Add it after the `Person:` paragraph in `TryOnPrompt.build`:

```
Own eyewear: if the customer is wearing glasses or sunglasses in the customer photos, remove them completely. Keep none of their frame, lens tint, reflections, nose pads or pressure marks. Show the customer's natural eyes; where tinted lenses hide the eyes, draw eyes that fit the rest of the face. The only eyewear in the result is the product below.
```

If you add it, bump `TryOnConfig.recipe`.

## 5. Switch from fal to OpenAI (GPT Image 2.6 Sunburst)

The key goes in `Resources/TryOn/TryOnSecrets.plist` under `OPENAI_API_KEY`. The plist stays out of git, as before.

### 5.0 The variables

Everything the switch depends on, with the value to use and what else this key accepts. On 2 Dec 2026 the model IDs were read from this key's `GET /v1/models`.

| Variable | Where | Use | Other values this key accepts | Notes |
|---|---|---|---|---|
| API key | `TryOnSecrets.plist` → `OPENAI_API_KEY` | the key sir sends | | `Authorization: Bearer <key>`. Never log it or commit it. |
| Image model | `TryOnConfig.model` | **`gpt-image-2.6-sunburst`** | `gpt-image-2.6-flare`, `gpt-image-2.5-sunburst`, `gpt-image-2.5-flare`, `gpt-image-2` (older). Pinned snapshots: `gpt-image-2.5-sunburst-2026-09-08`, `gpt-image-2.5-flare-2026-09-08` | **Sunburst** is the precision tier, built for detailed edits: the temple logo, frame shape and face. **Flare** is the fast tier, about 3× quicker. In the 2 Dec test, at low quality, Sunburst took 15 s and Flare 7 s. Changing the model changes `cacheVersion`, so cached pictures are made again. |
| Quality | `TryOnConfig.quality` | **`high`** (unchanged) | `medium`, `low` | `low` is for quick tests only. |
| Try On size | `PromptPack.tryOnSize` | unchanged: PP1 `1024x1280`, PP2 `1152x2048` | | Both were accepted by OpenAI (1024×1280 on 2 Dec, 1152×2048 on 1 Dec). Sent as `size: "<w>x<h>"`. |
| Style size | `PromptPack.styleSize` | unchanged: PP1 `1024x1536`, PP2 `1152x2048` | | |
| Output format | in `OpenAIClient.edit` | `png` (unchanged) | `jpeg`, `webp` | The picture comes back as base64 in `data[0].b64_json`. There is no URL to download. |
| Images | `image[]` parts, in order | the same data URIs as before | | Image 1 = customer or scene, then the product views, exactly as the prompts number them. |
| Face-read model | `TryOnConfig.visionModel` | **`gpt-4.1-mini`** | `gpt-4.1`, `gpt-4o-mini`, `gpt-4o` | Replaces fal's `google/gemini-2.5-flash`. It is sent `temperature: 0`. The gpt-5 family rejects that, so drop the line if you switch to one of them. |
| Image endpoint | `OpenAIClient.edit` | `POST https://api.openai.com/v1/images/edits` | | `multipart/form-data`. Fields: `model`, `prompt`, `size`, `quality`, `n=1`, `output_format`, `image[]`… |
| Face-read endpoint | `OpenAIClient.vision` | `POST https://api.openai.com/v1/chat/completions` | | JSON. The scan photo goes as an `image_url` data URI with `detail: low`. |
| Timeout | `OpenAIClient.session` | 300 s per request | | A high-quality edit takes about 40 to 150 s and sends nothing until it is done. |
| Retry | `OpenAIClient.edit` | 1 extra try on 429 (busy) and 5xx | | Not on `insufficient_quota` (out of credit), and not on a timeout. |
| Request id | header `x-request-id` | stored in `requestIDs`, as fal's id was | | Quote it to OpenAI support if a call misbehaves. |

### 5.1 New file, one file removed

- Add [`swift/OpenAIClient.swift`](swift/OpenAIClient.swift) to `Features/TryOn/` (target LK2).
- Delete `Features/TryOn/FalClient.swift`.

`OpenAIClient` takes the same inputs as `FalClient` did (the prompt, the images as data URIs in slot order, an optional size). It has two calls:
- `edit(prompt:images:size:)`: sends `POST /v1/images/edits` and returns `(png, requestID)`. OpenAI keeps the order of the `image[]` parts, so "Image 1, Image 2…" in the prompts still match.
- `vision(prompt:system:image:)`: sends `POST /v1/chat/completions`. It is used for the face read.

### 5.2 `Features/TryOn/TryOnTypes.swift`: `TryOnConfig` and `TryOnError`

```swift
/// OpenAI model ID (POST /v1/images/edits).
static let model = "gpt-image-2.6-sunburst"   // fast tier: "gpt-image-2.6-flare" (see 5.0)
/// Reads the face attributes from the scan photo (POST /v1/chat/completions).
static let visionModel = "gpt-4.1-mini"
```

**To test GPT Image 2.5 Sunburst:** change only `TryOnConfig.model` to `"gpt-image-2.5-sunburst"` and rebuild. Nothing else changes. Set it back to `"gpt-image-2.6-sunburst"` to return.

Replace `falKey` with:

```swift
/// The OpenAI key from `Resources/TryOn/TryOnSecrets.plist` (never logged, never shown).
static let openAIKey: String = {
    guard let url = Bundle.main.url(forResource: "TryOnSecrets", withExtension: "plist"),
          let d = NSDictionary(contentsOf: url),
          let k = d["OPENAI_API_KEY"] as? String else { return "" }
    return k.trimmingCharacters(in: .whitespacesAndNewlines)
}()
```

Change the `TryOnError.noKey` text to `"Try-on isn't connected yet. Add the OpenAI key to TryOnSecrets.plist and rebuild."`

### 5.3 `Resources/TryOn/TryOnSecrets.plist` and `TryOnSecrets.example.plist`

Rename the key from `FAL_KEY` to `OPENAI_API_KEY`. In the example file, set the value to `PASTE-YOUR-OPENAI-KEY-HERE`.

### 5.4 `Features/TryOn/TryOnStore.swift`

- Change `isConnected` to `TryOnConfig.stub || !TryOnConfig.openAIKey.isEmpty`.
- In step 4 (Generate), replace the whole `else { let fal = FalClient(...) … }` branch, which handles the ticket, the polling and the download, with:
  ```swift
  } else {
      if attempt == 1 { set(pid, pose, .working(stage: .generating, since: started), scan: scan) }
      let out = try await OpenAIClient(key: TryOnConfig.openAIKey).edit(prompt: prompt, images: images)
      requestIDs.append(out.requestID)
      png = out.png
  }
  ```
- Delete `let pendingFile = …`. It held fal's resume ticket, and any `pending_*.json` left over from older builds is simply ignored.

### 5.5 `Features/Style/StyleStore.swift`

- In `generate(prompt:images:stand:folder:name:)`, keep the stub branch. Replace everything after it, from `let fal = FalClient(...)` to the end of the function, with:
  ```swift
  return try await OpenAIClient(key: TryOnConfig.openAIKey).edit(prompt: prompt, images: images, size: StylePrompt.size).png
  ```
- In the face read, change `FalClient(key: TryOnConfig.falKey).vision(` to `OpenAIClient(key: TryOnConfig.openAIKey).vision(`.

### 5.6 Check

`grep -rn "FalClient\|falKey\|FAL_KEY\|fal\.run" LK2/` must find nothing. `tools/tryon/faltest.swift` and `falrun.sh` are fal-only test tools outside the app. Delete them or leave them.

### 5.7 What behaves differently

- **No queue.** One request returns the finished picture. High quality on Sunburst takes about 40 to 150 s, and the request timeout is 300 s.
- **No resume.** If the app is closed while a picture is generating, that request is lost, and the next launch asks again. fal's ticket could be picked up later; OpenAI's call cannot.
- **Retries.** The client tries once more on 429 (busy) and 5xx errors. It does not retry a timeout, because that request may already be billed. If the account is out of credit, the app says so.
- **Cache.** `cacheVersion` includes the model ID, so Try On pictures already cached are made once more with 2.6.
- **Privacy.** OpenAI does not train on API data by default, and keeps it up to 30 days for abuse monitoring. The fal-only headers (`X-Fal-Store-IO`) are gone with `FalClient`.
- **The key is inside the app.** Anyone with the .ipa can read it. That is fine for internal and TestFlight builds. Before a public App Store release, move these two calls behind a small server.

**Tested on 2 Dec 2026**, on a fictional face:
- `OpenAIClient.swift` compiled with `swiftc`.
- It made one call each on `gpt-image-2.6-sunburst` (15 s) and `gpt-image-2.6-flare` (7 s), both at low quality and 1024×1280 (the PP1 Try On size), with the face and the product in slot order. 1152×2048 was accepted on 1 Dec.
- The face read on `gpt-4.1-mini` answered.
- A wrong key showed the right message.

**Not tested:** a build inside the Xcode project.

## 6. Checklist for the agent

- [ ] 5.1–5.5: `OpenAIClient.swift` in, `FalClient.swift` out, `TryOnConfig.model = "gpt-image-2.6-sunburst"`, `openAIKey`, plist key `OPENAI_API_KEY`, both call sites and the face read switched.
- [ ] 5.6: no fal references left in the app.
- [ ] 4.1: Face lock paragraph, new Pose rule, the 7 theme poses, Shot light (PP1 and PP2), face a third of the width (PP2), recipe `style.p2`.
- [ ] 4.2: front scan photo sent as image 2 in `ensureLook`.
- [ ] 4.3: `StylePrompt.look` renumbered, face reference sentences added.
- [ ] Build. Run `-qa style -tryOnStub 1` in the simulator and read the saved `*.prompt.txt` files: image numbers must match the images sent (5 with a three-quarter view, 4 without).
- [ ] On a phone, **rescan first** if the scan is from before 18 Nov 2026.
- [ ] Make one Party and one Date Night look. Compare face width, jaw, smile and eye colour with the scan photo.

## 7. Status

- **Tested:** the strings above, on one fictional face, Party theme, PID 256691, through the same model and size the app uses (section 3).
- **Tested:** the OpenAI client on GPT Image 2.6 Sunburst and Flare (section 5.7).
- **Not tested:** the Swift build itself (no Xcode run here), the other themes, real customers, and 4.4.
- **The Mac pipeline in `ar-imac2.1/` is unchanged.** 2.3 is a fix for the app's Style tab, written as instructions for its Swift code.
