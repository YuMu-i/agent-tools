# Reference Design Prompt

## Inspect the reference before writing

- Open the site the user named with `browser.browse` and scroll through its major sections instead of judging from the hero or a search snippet. Watch one animation cycle and a hover or tab change when the page has them, since motion is part of the style.

- Separate the transferable system from the brand content. Carry over layout structure, type scale, spacing rhythm, corner radius, border and shadow treatment, component shapes, imagery style, motion timing and overall mood, and describe logos, mascots and copy by their generic role rather than reproducing them as assets.

- Note which single element carries the personality and which elements stay quiet. A prompt that makes everything loud loses the restraint that made the reference work.

- Label sampled colors as visual estimates unless they were read from the site source. Do not present an eyeballed hex value as an extracted token.

## Write the reusable prompt

- Deliver one self contained copy and paste prompt in the language the user asked in, preceded by at most a one line summary of the style. The prompt must work when pasted into another tool without this conversation.

- Define the theme through variables, never as fixed colors scattered through the prompt. Name `--accent`, `--accent-2`, `--bg` and `--glow` with the reference palette as the default values, and state that swapping the theme means changing only those variables.

- Derive gradients, borders, glows, tinted surfaces and active states from the theme variables in the prompt itself. If a component needs its own color, say which variable it derives from instead of giving it a new hex value.

- Keep semantic colors independent of the theme. Success and error states get their own values so a theme swap never makes right and wrong answers look alike.

- Cover layout, typography, components, imagery and motion in that order, with concrete sizes and shapes where they define the look. Include how the layout adapts on a phone, since a desktop only prompt breaks on the first small screen.

- End the prompt with the mood in plain words, so a tool that misses a detail still lands near the right feeling.

## Apply the prompt to an existing page

- Restyle only what the user asked to restyle. Preserve the page function, content and saved progress or data exactly, and say so when handing it back.

- Put the theme variables in one place in the code, such as a single theme stylesheet, and derive the other surface colors from them. Verify no stray hardcoded theme hex values remain outside that place.

- Verify the restyled page before reporting it ready. Check that prior progress or data counts are unchanged, the phone layout has no horizontal overflow, interactive states and feedback colors still read clearly against the new theme, and text stays legible where a web font fails to load and a fallback renders.

- Present the result for the user to look at rather than declaring the look approved. A passing build check proves the page works, not that the user likes how it looks.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a theme variant by changing only the variable values when the user wants the same style in a different color family. Rewriting the whole prompt for a color change reintroduces the hardcoded values the variables exist to prevent.

## Ship theme variants, not just one look

- A single extracted style is not enough. Provide at least a dark and a light variant of the same design language, plus a festive variant when the user wants one (e.g. Chinese New Year), switchable in the page with the choice remembered across reloads.

- Variants share one variable system. Each variant only swaps the values of `--accent`, `--accent-2`, `--bg`, `--glow` and the decorative elements; components never hardcode theme colors.

- Light variant: warm off-white background, white cards, light hairline borders, dark text, accent deepened enough to keep contrast on light surfaces, glow becomes a soft shadow, background texture (grid, orbit rings, sparkles) rendered in pale tones. Primary button flips to dark fill with light text when that reads clearer.

- Festive variant (Chinese New Year example): deep red near-black background, vermilion accent with gold as `--accent-2`, warm gold glow, gold hairline borders and gold primary button. Decorations swap to the festival vocabulary — swaying 福 lanterns, twinkling fireworks, auspicious-cloud patterns, the mascot wearing a small red hat and holding a gold coin. Keep it restrained and premium; do not pile on saturated red and green.

- Semantic feedback colors stay distinguishable in every variant. When the theme itself is red, error feedback needs its own treatment (e.g. rose banner plus icon) so wrong never blends into the theme.
