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

## Ship theme variants, not just one look

- Provide at least a dark and a light variant of the same design language. Add a festival variant when the user wants one, and make the variants switchable in the page with the choice remembered across reloads.

- Share one variable system across every variant. Each variant swaps only the values of `--accent`, `--accent-2`, `--bg` and `--glow` plus its decorative elements, and components never hardcode theme colors.

- Build the light variant on a warm off-white background with white cards, light hairline borders and dark text. Deepen the accent enough to keep contrast on light surfaces, turn the glow into a soft shadow, render background texture in pale tones, and flip the primary button to a dark fill with light text when that reads clearer.

- Build a Spring Festival or Chinese New Year variant on a deep red near-black background with a vermilion accent, gold as `--accent-2`, a warm gold glow, gold hairline borders and a gold primary button. Swap decorations to the festival vocabulary, such as swaying 福 lanterns, twinkling fireworks and auspicious cloud patterns, and keep the result restrained rather than piling on saturated red and green.

- Build a 元旦 variant as a modern calendar New Year look, distinct from Spring Festival. Use a deep blue near-black background with champagne gold and ice blue, gold hairline borders, and decorations such as balloons, fireworks, champagne glasses, confetti, starlight and a year marker. Leave out Spring Festival red, 福 characters and lanterns.

- Keep semantic feedback colors distinguishable in every variant. When the theme itself is red, give error feedback its own treatment, such as a rose banner plus an icon, so wrong never blends into the theme.

## Apply the prompt to an existing page

- Restyle only what the user asked to restyle. Preserve the page function, content and saved progress or data exactly, and say so when handing it back.

- Put the theme variables in one place in the code, such as a single theme stylesheet, and derive the other surface colors from them. Verify no stray hardcoded theme hex values remain outside that place.

- Verify the restyled page before reporting it ready. Check that prior progress or data counts are unchanged, the phone layout has no horizontal overflow, every variant switches and survives a reload, interactive states and feedback colors still read clearly against each theme, and text stays legible where a web font fails to load and a fallback renders.

- Present the result for the user to look at rather than declaring the look approved. A passing build check proves the page works, not that the user likes how it looks.

## Available connectors

- [GitHub Repository Limits](~/workspace/custom-connectors/custom.github_repository_limits/CONNECTOR.md) for the repository creation limit and the checks to run before storing or syncing this skill in a repository the user has selected.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a theme variant by changing only the variable values when the user wants the same style in a different color family. Rewriting the whole prompt for a color change reintroduces the hardcoded values the variables exist to prevent.
