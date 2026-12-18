YouTube Edit Director

A reusable AI skill that turns a rough YouTube script into a retention-focused script and a cut-by-cut video edit plan. Built for health and educational channels, but it works for any talking-style video. Works with Claude and ChatGPT.

What it does

Give it a script, transcript, or outline. It returns:

Diagnosis: the video's single promise, likely drop-off points, and the biggest weakness.
3 hook options: bold truth, relatable problem, and concrete stakes.
Edited script: tightened, written for the ear, with your voice and facts preserved.
Edit plan table: time, spoken line, visual, B-roll or graphic, on-screen text, sound, and the reason for each cut.
Packaging: 5 title options and 3 thumbnail directions.
Accuracy flags: every claim marked SOURCED, NEEDS SOURCE, or OPINION, plus disclaimer text.
Change log: the top 5 changes and why they were made.
Why it is different
It never invents statistics or claims that are not in your script.
It flags a suspected error instead of silently changing a fact.
It runs a health accuracy pass on every health video: no cure claims, no diagnosing the viewer, no medication advice, and a clear disclaimer.
Every cut or deletion comes with a reason, so you can review the edit quickly.
Repository structure
youtube-edit-director/
├── README.md
└── SKILL.md

SKILL.md is the skill itself. Rename your downloaded youtube-edit-director-SKILL.md to SKILL.md before committing.

Installation
Claude Code

Copy the skill folder into your skills directory:

bash
mkdir -p ~/.claude/skills/youtube-edit-director
cp SKILL.md ~/.claude/skills/youtube-edit-director/SKILL.md

For a single project, use .claude/skills/youtube-edit-director/ inside that project instead.

Claude (chat)

Paste the full contents of SKILL.md at the start of a chat, or save it in a Project's instructions so it applies to every chat in that Project. Then send your script.

ChatGPT

Paste the contents of SKILL.md into a Custom GPT's instructions (or into Custom Instructions), then send your script.

Usage

Start your message with something like:

Use the youtube-edit-director skill.
Audience: US women 40-50 with perimenopause symptoms.
Length: 9 minutes.
Here is my script:

[paste script]

If you leave out the audience, length, or style, the skill asks at most 3 short questions and then continues with stated assumptions.

Example output (edit plan excerpt)
Time	Spoken line	Visual	B-roll / graphic	On-screen text	Sound	Why
0:00	Hook line	Close-up, direct to camera	none	Key phrase	Music bed in	Promise stated in the first 5 seconds
0:08	Setup line	Punch-in zoom	Simple diagram	Key number	Soft whoosh	Visual change to reset attention
Health content disclaimer

This skill helps with editing and accuracy flagging. It does not replace review by a qualified medical professional. For sensitive health topics, have a doctor or registered dietitian review the final script, and follow YouTube's medical misinformation and health content policies.

Customization

Open SKILL.md and change:

Defaults: target length (8-10 minutes) and style (calm, trustworthy, plain English).
Edit plan columns: add or remove columns to match your editor's workflow.
Cut pace: the "change the visual every 5-8 seconds" rule.
Contributing

Issues and pull requests are welcome. Please describe the video type you tested the change on.

License

Add a license of your choice (for example MIT) as a LICENSE file in the repo root.
