---
name: awesome-hailuo-prompts
description: Write and adapt Hailuo video prompts using the repository's original prompt catalog, workflow selection, and review rules. Use when a user asks for a Hailuo prompt, wants to improve one, or needs model-aware action, camera, reference, sound, continuity, or final-state guidance.
---

# Create Hailuo prompts

1. Identify the subject, goal, format, aspect ratio, duration, and available references.
2. Choose the closest workflow and catalog pattern below.
3. Preserve the pattern's causal structure while replacing subject, setting, action, camera, light, and sound with request-specific facts.
4. Return a copy-ready prompt in a fenced text block plus a short technique note.
5. Never promise deterministic output; flag placeholders, permissions, claims, disclosures, and review needs.

## Formula

```text
[Subject and action] + [inline camera cue at its trigger] + [physical secondary motion] + [lighting and palette] + [speed, weight, final state].
```

## Operating rules

- Treat bracketed camera commands as inline timing cues, not a shot list.
- Combine no more than three compatible documented movements in one prompt.
- Describe physical weight, speed, and the frame's final state.
- Check current controls before relying on resolution, duration, reference inputs, or sound.

### Documented camera commands

> `[Truck left]` · `[Truck right]` · `[Pan left]` · `[Pan right]` · `[Push in]` · `[Pull out]` · `[Pedestal up]` · `[Pedestal down]` · `[Tilt up]` · `[Tilt down]` · `[Zoom in]` · `[Zoom out]` · `[Shake]` · `[Tracking shot]` · `[Static shot]`
>
> Use the spelling and capitalization shown above. Combine no more than three compatible movements per prompt. Describe orbiting, arcing, and focus changes in ordinary prose rather than inventing bracket commands.
## Choose a workflow

| Workflow | Best for | Prompting note |
|---|---|---|
| Text to video | Best for the complete scenes below. | Place documented commands at the exact action beat they should affect. |
| Image to video | Use when the selected interface accepts a source image. | Preserve source geometry and request a modest action chain. |
| First/last or reference control | Use only when exposed by the current variant. | Describe the intended transition in plain physical prose. |
| Camera-command workflow | Use the documented 15-command vocabulary only. | Combine at most three compatible movements; write orbit, arc, and focus changes as prose. |

## Prompt catalog

<a id="craft-and-product"></a>
## Craft & Product

### 1. Lantern-maker reveal

```text
An elderly lantern maker in an indigo apron bends over a bamboo frame, brushing crimson paper smooth with both palms. The final crease settles [Push in] and warm candlelight glows through the completed lantern, revealing the maker's pleased eyes beyond it. Dust floats in the workshop, stacked lanterns form soft circles in the background, natural hand speed, intimate documentary realism, finish with the lantern centered and still.
```

**Technique note:** The camera cue is attached to the completion beat. Translucent paper creates depth between product and face.

### 3. Tea steam portrait

```text
A chef in a white jacket places a small clay teapot on a dark wooden table. Steam rises and briefly hides the chef's face [Push in]; as the steam thins, the chef looks directly into camera and lifts one eyebrow. Side window light catches the vapor, background kitchen remains dim and quiet, subtle natural performance, realistic ceramic texture, slow contemplative pacing, end on clear eye contact.
```

**Technique note:** Steam motivates the reveal. The push-in is timed to a visual occlusion rather than running aimlessly for the whole clip.

### 6. Tailor's scissors

```text
Macro view of heavy brass scissors cutting through emerald velvet along a chalk curve. Follow the blades [Tracking shot] as the fabric parts cleanly and tiny fibers catch a narrow beam of light. At the final snip [Tilt up], reveal the tailor lifting the finished curved panel against a dress form. Tactile workshop detail, precise but natural hand motion, rich green and warm brass palette, no rushed montage.
```

**Technique note:** The tilt converts a detail shot into context. The action follows a clear physical line across the material.

<a id="landscapes-and-travel"></a>
## Landscapes & Travel

### 2. Canyon rider

```text
A lone rider in a sand-colored cloak gallops along the rim of a red-rock canyon at sunrise. The horse enters from the right at natural speed [Pan left] [Tracking shot] as loose grit kicks from each hoof and the cloak streams behind. The rider slows at the overlook [Static shot], both figures settling into silhouette against the immense valley. Long shadows, dry atmospheric haze, grounded western scale, convincing animal weight.
```

**Technique note:** The tracking pair is compatible; the locked ending lets the motion resolve. The animal performs only a run-to-stop progression.

### 11. Ice cave explorer

```text
An explorer in a red parka squeezes through a narrow blue ice passage and enters a vast crystalline chamber. Follow close behind [Tracking shot]; as the chamber opens, the camera arcs right past the shoulder to reveal a frozen waterfall glittering ahead. The explorer stops and raises a headlamp toward it [Static shot]. Cold volumetric light, falling ice dust, realistic cautious footing, immense quiet scale.
```

**Technique note:** The passage-to-chamber geography motivates two connected moves. Red clothing separates the subject from blue surroundings.

<a id="wildlife-and-nature"></a>
## Wildlife & Nature

### 5. Fox in first snow

```text
A red fox stands alert in a meadow during the first snowfall, breath visible in the blue dusk. Its ears turn toward a sound; it takes three careful steps and pounces nose-first into soft snow [Push in]. Powder bursts around its shoulders, then the fox lifts its head with snow on its whiskers [Static shot]. Long grass bends under fresh snow, realistic animal timing, gentle wildlife-film texture.
```

**Technique note:** Counted steps create anticipation. The locked reaction shot gives the action a charming payoff.

### 13. Storm over rice terraces

```text
A farmer in a woven rain cape walks along a narrow path between vivid green rice terraces as a summer storm approaches. Begin on ripples from the first raindrops [Tilt up], revealing the farmer and dark clouds rolling over the hills. Wind sweeps the cape and bends the rice [Pan left] toward a small shelter where the farmer arrives. Natural weather movement, layered landscape depth, sober rural documentary tone.
```

**Technique note:** The tilt reveals cause above effect below. The pan points toward a destination, giving the weather shot an ending.

<a id="dance-and-crowds"></a>
## Dance & Crowds

### 4. Metro staircase rush

```text
Morning commuters climb a broad concrete metro staircase while one musician carrying a bright yellow cello case moves downward against the flow. From the top landing [Tilt down] [Pan right], follow the yellow case weaving through dark coats without collisions. The musician reaches the empty platform level and pauses [Static shot]. Cool fluorescent light, brisk real-time movement, clean crowd spacing, urban observational cinema.
```

**Technique note:** A color anchor makes the hero trackable in a crowd. Opposing movement produces energy without extra effects.

### 7. Flooded ballroom

```text
A dancer in a silver dress crosses an abandoned ballroom covered by ankle-deep clear water. Each step sends concentric ripples through reflections of broken chandeliers. The camera circles gently to the left with the dancer as she completes one controlled turn; when she stops, the water continues moving [Static shot]. Moonlight through tall windows, peeling gold walls, surreal elegance with realistic water physics, restrained choreography.
```

**Technique note:** The water carries secondary motion after the dancer stops. One turn suits the orbit and avoids tangled choreography.

<a id="abstract-and-macro"></a>
## Abstract & Macro

### 9. Ink in water

```text
Against a luminous white background, one drop of midnight-blue ink falls into a clear glass tank. It enters the surface [Push in] and unfolds into branching clouds that curl downward under gravity. A small gold droplet enters from the opposite side [Pan right] and meets the blue plume at center frame. High-speed macro photography, translucent detail, clean laboratory lighting, elegant abstract product-film finish.
```

**Technique note:** Two colors enter sequentially, so the composition develops rather than starting chaotic. The cues follow the point of interest.

### 12. Record-store discovery

```text
A teenager in a faded denim jacket flips through vinyl records in a cramped shop. One bright orange sleeve catches their eye [Push in]; they pull it free, read the cover, and grin. A shop cat jumps onto the counter behind them, and focus shifts from the sleeve to the cat as it watches. Warm afternoon shafts through dusty windows, relaxed natural gestures, tactile analog nostalgia, finish with person and cat sharing the depth of frame.
```

**Technique note:** The focus shift introduces a secondary joke after the main action. Distinct color guides attention before facial detail matters.

<a id="reveals-and-transformations"></a>
## Reveals & Transformations

### 10. Potter's kiln opening

```text
Inside a dark pottery studio, a ceramicist in heat gloves unlatches a brick kiln. The door opens and orange light spills across the floor [Pull out], revealing rows of newly fired blue bowls. Heat shimmer bends the air; the ceramicist leans closer but stays behind the threshold. Hold the reveal [Static shot]. Heavy door movement, believable heat, deep shadows, grounded artisan documentary style.
```

**Technique note:** Dolly-back motion makes room for the light reveal. The safety boundary also gives the performer a simple, credible action.

### 14. Mechanical bird

```text
On a watchmaker's bench, a palm-sized brass bird unfolds from a compact metal sphere. Tiny plates separate, wings extend, and the head clicks upright while the camera orbits gently to the right while gears remain visibly connected. The bird tests one wing, hops onto a wooden ruler, and settles [Static shot]. Warm task lamp, precise mechanical weight, shallow depth of field, intricate steampunk craft without floating pieces.
```

**Technique note:** The transformation has a logical part sequence and a stable end form. Asking for connected gears discourages arbitrary fragments.

<a id="human-and-emotional"></a>
## Human & Emotional

### 8. Rooftop pigeon release

```text
A young woman in a charcoal hoodie opens a wooden travel crate on a city rooftop at dawn. Twelve pigeons burst upward together [Tilt up] [Pedestal up], crossing a pale orange sky while she shields her eyes. Follow the flock only until it forms one loose spiral, then drift back down to her smile [Tilt down]. Wind moves laundry lines, lively natural wingbeats, hopeful handheld realism.
```

**Technique note:** The vertical move follows the birds and returns to the human reaction. Limiting the flock size keeps the action understandable.

### 15. Train-platform wave

```text
A child in a red knitted hat runs beside a slowly departing vintage train, waving through a cloud of white steam. Track at the child's pace [Truck right]; the train gathers speed, the child stops, and the camera continues briefly until a grandparent appears waving from the last carriage window [Push in]. Soft winter sun, emotional but understated performance, period travel realism, finish on the receding hand.
```

**Technique note:** Camera overshoot becomes the reveal instead of an error. The hat gives the near subject a persistent identity anchor.

## Final review

Review identity, anatomy, physics, geometry, continuity, exact text, audio, permissions, claims, disclosures, and safety as relevant. More production workflows: [Reviral](https://reviral.ai).
