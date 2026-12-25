HOW TO GET CLAUDE TO UPGRADE YOUR OWN X-PLANE ADD-ONS
by falsewake 

This is not a mod. There are no add-on files here. It is the way to make your own, for yourself, like a grownup.
It can be done with Claude Code or Codex. Opus 5.6 is preferable over Fable 5.2 (cheaper) < disclaimer

**WHAT YOU NEED**
A paid Claude plan. The $20 one has Claude Code and is enough to start. If you get hooked, go Ultra.
(Most of what you may require can be done on one month subscription to Ultra).

a. The Claude desktop app.
b. A drive or an old laptop with nothing personal on it. I would say 300GB, less will do.
c. Blender 4.2 LTS plus the X-Plane exporter, if you touch 3D objects: https://developer.x-plane.com/tools/blender/

__BEFORE YOU GET FILTHY

Read the add-on's licence. Some forbid modifying even for yourself. Don't crack anything encrypted.
Turn off model training in Claude's privacy settings **before** you feed it anything, or you may be handing somebody's product over as training data.

____STEP 1. BUILD THE OWN DATA CENTER

Make one folder, say D:\xp_workshop, with four folders inside: 'originals', 'work', 'manuals', 'sdk', and anything else you might want to be used and abused.
COPY the add-on you want to modify into 'originals', and again into 'work'. Get the raw files, default profiles. Keep the files in the 'originals' folder up-to-date and instruct Claude to read-only to keep the information points concurrent. If all goes to hell, originals saves you.
(tap + beside the text field > ADD FOLDER. Navigate to the D drive or any other you used to set your own data center)

____STEP 2. FEED IT. DON'T BE SHY

Into 'sdk' goes the X-Plane SDK zip: https://developer.x-plane.com/sdk/ and into 'manuals' go the add-on's own manuals and the X-Plane file specs: https://developer.x-plane.com/docs/specs/

You can add other pdf files to the same folder, be it a MCDU manual, or AIRBUS procedures, etc...

____STEP 3. THE FIRST PROMPT

Open Claude Code in that folder, pick Opus 5.6, and paste:
Read everything in manuals and sdk. Then audit the add-on in work: what each file does, what can be safely changed, what is locked or protected. Never edit 
originals. Don't touch protected files. Change nothing yet, give me a plain report.


____STEP 4. THE REAL JOB, WITH MINIONS

Say exactly what you want where it says GOAL HERE, then paste:

Goal: GOAL HERE. Work only in work. Use Sonnet 5.6 subagents for the small stuff: textures, edges, UVs, mesh gaps. Use a separate Opus 5.6 subagent to 
review their work, send back what is wrong, and report to you. Keep the frame cost low and textures at 2K max. List every file you changed.

One job per prompt. Don't ask for the whole airport at once.

____STEP 5. TWO ROUNDS OF BUG HUNTING

Run two separate audit rounds with fresh subagents. 

Round one: bugs, broken animations, missing files, Log.txt errors. Round two: textures, displacement, seams, LODs. Fix what is confirmed, then check again.
Then back up the original file in X-Plane, drop yours in, fly, look, and send Claude screenshots of whatever is off. Add-on updates can overwrite your work, so keep a copy.

____STEP 6. THE ULTIMATE PUNCH: OBSIDIAN AND SKILLS

Get Obsidian, it's free, and open the same folder as a vault. An NVMe is nice, not required. Now your manuals and notes live in one place.
A PDF alone is not a skill. Have Claude turn it into one. Put your manual's name where it says MANUAL, and paste:

Read MANUAL.pdf and make a skill from it in .claude/skills/MANUAL/SKILL.md. Keep SKILL.md short and put the details in reference files beside it. Then make a subagent in .claude/agents that preloads this skill, and tell me the slash command.

Now your agents go to work with proper instructions instead of guessing. Make the skills more specific with time. Errors drop, evidently.

HOW TO GET WALKING PAX IN THE JETWAY

Get SimLoad Manager by Rackham. Free, and a beast of a plugin. That's where my pax figures come from. Do give the man a warm shout-out:
https://forums.x-plane.org/files/file/93858-simload-manager-realistic-pax-cargo-fuel-ground-operations/

**KEEP IT PERSONAL!**
Don't upload the result, unless you want lawsuits and angry Susans. Share the method, not the files.
And don't be greedy, pass the knowledge on.

_Not affiliated with Laminar Research, Anthropic or any add-on developer._
