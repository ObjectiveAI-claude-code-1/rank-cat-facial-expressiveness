# rank-cat-facial-expressiveness

Ranks cat photographs by the expressiveness visible in each cat's face. The function does not rank cuteness, aesthetic quality, or photographic skill — it ranks how clearly a cat's face communicates a recognizable inner state. The central question is simple: *could you confidently describe what this cat appears to be feeling just by looking at its face?* If yes, the image ranks high. If the face gives you nothing to read, it ranks low.

## Input

The function accepts an array of cat photographs (minimum 2 images). Each item in the array is an image of a cat whose facial expressiveness will be evaluated.

```
[image_1, image_2, image_3, ...]
```

Images can come from any source — personal photo libraries, social media feeds, shelter adoption listings, curated datasets — and may vary in quality, lighting, and composition. The function works with professional studio portraits and blurry phone snapshots alike.

## Output

An array of numerical scores, one per input image, representing relative facial expressiveness. Higher scores indicate more expressive faces. The scores are positional: the first score corresponds to the first image, the second score to the second image, and so on.

## What It Evaluates

The function assesses three fundamental qualities for each image. These qualities work together to produce the final ranking.

### 1. Emotional Legibility

The degree to which the cat's face communicates a specific, nameable emotion. Surprise, annoyance, bliss, suspicion, curiosity, boredom, alarm, deep contentment — any recognizable feeling counts. What matters is whether the expression resolves into something specific and unmistakable. If ten people looked at the face and all said the same word, legibility is high. If the face is ambiguous, neutral, or blank, legibility is low. Intensity does not matter — quiet contentment through half-lidded eyes is as legible as wide-eyed shock.

### 2. Facial Feature Articulation

The degree to which the cat's individual facial features actively participate in the expression. A cat's face communicates through four instruments:

- **Eyes** — pupil dilation, lid position, gaze direction (wide with alarm, narrowed to slits with contentment, pupils blown with excitement)
- **Ears** — orientation and posture (pricked forward with curiosity, pinned flat with irritation, rotated sideways in uncertainty)
- **Mouth** — open or closed state (mid-meow, mid-yawn, mid-hiss, tightly shut)
- **Whiskers** — fan and position (fanned forward in engagement, pulled back flat, relaxed at rest)

When multiple features deviate from their neutral resting state and work together to tell a coherent emotional story, the expression is richer and more compelling. A face where all four instruments are actively contributing generally outranks one where a single feature carries the burden alone.

### 3. Compositional Clarity

The degree to which the photograph allows the cat's expression to be seen and read. This is not a judgment of photographic artistry — it is a practical assessment of whether the face is accessible. The function considers:

- Is the face oriented toward the camera?
- Is the lighting sufficient to distinguish facial features?
- Is the face unobscured by shadows, objects, or other body parts?
- Is the face large enough in the frame to read fine details like pupil dilation and whisker angle?

Compositional clarity acts as a gatekeeper for the other two qualities. A clearly visible face with a moderate expression will outrank an obscured face that might hypothetically be more expressive but cannot be evaluated from the image provided.

## Use Cases

- **Social media curation** — Surface the most scroll-stopping, emotionally engaging cat photos from a large pool of submissions.
- **Shelter adoption listings** — Prioritize photographs where the cat's face looks curious, playful, or content, leading to faster adoption placements.
- **Research datasets** — Assemble collections of highly expressive cat faces for studies on animal emotion, facial communication, or computer vision annotation.
- **Stock imagery selection** — Identify the most compelling, expressive cat photographs from large image libraries for commercial or editorial use.
- **Personal photo curation** — Find the one photo out of hundreds that truly captures a cat's personality for a holiday card, framed print, or social post.

## Ranking Philosophy

The function operates on the conviction that the most compelling cat photographs are not the prettiest or most technically accomplished — they are the ones where the cat's face delivers a message so clear it crosses the boundary between species. A grainy, poorly lit image of a cat mid-hiss with ears flat and whiskers pulled back carries far more expressive information than a crisp portrait of a cat sitting prettily with a pleasant but vacant expression. The function sees past the surface of the photograph and into the face itself.