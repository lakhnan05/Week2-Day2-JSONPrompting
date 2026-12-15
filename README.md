# Week 2 - Day 2: JSON Prompting

This project demonstrates how structured JSON prompts can produce more consistent, controllable, and detailed AI image or video output.

The examples in this repository generate a realistic rural Tamil Kabaddi scene for a village Pongal tournament. They show how to describe subjects, court positions, actions, camera framing, lighting, and unwanted elements in separate JSON fields.

## What Is JSON Prompting?

JSON prompting means organizing a prompt as key-value pairs instead of writing one large paragraph.

Example:

```json
{
  "Subject": {
    "main_focus": "A rural Tamil Kabaddi match"
  },
  "Composition": {
    "camera_angle": "Low-angle mid-wide sports shot",
    "aspect_ratio": "16:9"
  }
}
```

This structure helps the generation model understand:

- Which elements are most important
- Where players and objects should appear
- What action happens and in what order
- Which visual style and camera viewpoint to use
- Which results must be avoided

## Why Use JSON?

JSON prompts offer several benefits:

- **Clarity:** Each instruction belongs to a named category.
- **Control:** Important details are less likely to be mixed or omitted.
- **Consistency:** Reusing the same structure makes repeated results more predictable.
- **Editing:** One field can be changed without rewriting the full prompt.
- **Negative guidance:** An `Avoid` section explicitly defines unwanted content.

## Recommended JSON Structure

A useful prompt can be divided into these sections:

| Section | Purpose |
|---|---|
| `Subject` | Main scene, people, teams, costumes, and positions |
| `Composition` | Camera angle, framing, depth of field, and aspect ratio |
| `Action` | Ordered event sequence and crowd reactions |
| `Motion` | Movement, timing, physics, scoring, and player behavior |
| `Location` | Court, environment, landscape, and surroundings |
| `Aesthetic` | Visual style, quality, lighting, color, and texture |
| `Avoid` | Distorted anatomy, impossible positions, and unwanted objects |

## Example Prompt Files

| File | Description |
|---|---|
| [tamil_base_prompt.json](tamil_base_prompt.json) | Basic Kabaddi match prompt |
| [tamil_prompt_change1.json](tamil_prompt_change1.json) | Top-down camera variation |
| [tamil_prompt_change2.json](tamil_prompt_change2.json) | Raider jump-and-roll variation |
| [tamil_video_prompt.json](tamil_video_prompt.json) | Detailed, continuous raid sequence for video generation |

## Kabaddi Raid Sequence

The [tamil_video_prompt.json](tamil_video_prompt.json) prompt describes a complete and realistic raid sequence:

1. The raider starts with the green-and-yellow team on the left side.
2. The defending team stays on the red-and-white team side.
3. The raider enters the defence side and makes a clear touch.
4. Defenders attempt to stop or chain-tackle the raider.
5. The raider uses a jump escape and avoids the tackle.
6. The raider returns across the center-line to the team side.
7. The raider rejoins teammates and celebrates.
8. The sideline referee confirms the point after the safe return.

The prompt also keeps referees outside the court so that only players participate in the physical action.

## JSON Prompting Best Practices

- Use one key for one idea.
- Define the subject and team positions before describing motion.
- Write actions in a chronological sequence.
- Specify the starting and ending position of major subjects.
- Use physical and visual terms, such as `bare feet`, `low stance`, `white center-line`, or `warm directional sunlight`.
- Add `timing` for video prompts.
- Explicitly state what side or direction each team occupies.
- Use `Avoid` for anatomy, extra objects, incorrect scores, or teleporting.
- Validate the file as JSON before submitting it to a model.
- Test one change at a time to identify which field affects the output.

## Example Improvement Workflow

For a base prompt:

1. Add a clear team layout.
2. Describe the raider's first action.
3. Add the defender reaction.
4. Describe the escape and safe return.
5. Add the point and celebration.
6. Define the referee and crowd behavior.
7. Add an `Avoid` section for unrealistic movement or anatomy.

This approach is especially useful for video generation, where small timing or position errors can change the meaning of the scene.

## JSON Validation

Always use double quotes around keys and string values. Do not add comments or trailing commas.

On Windows PowerShell, validate a prompt with:

```powershell
Get-Content -Raw -Encoding UTF8 tamil_video_prompt.json | ConvertFrom-Json
```

A valid prompt produces no JSON parsing error.