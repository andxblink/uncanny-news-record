# MetaHuman 5.9 lets AI agents run Epic's performance capture tool

Epic says MetaHuman Animator can now be run end to end by AI agents or scripts, and its single-camera body capture fixes leaning performers.

Epic Games has released MetaHuman 5.9, the MetaHuman part of Unreal Engine 5.9. The [announcement on Epic's forums](https://forums.unrealengine.com/t/metahuman-5-9-released/2880278), posted on 10 December 2026, says every stage of MetaHuman Animator can now be run by an AI agent or a Python script, "not only by hand in the editor". MetaHuman Animator is the tool that processes a recorded performance into animation for a MetaHuman character.

## Agents in the capture pipeline

According to Epic, the stages that can now be automated are bringing in footage, processing performances from video, depth or audio, calibration, and exporting the finished animation ([Epic](https://forums.unrealengine.com/t/metahuman-5-9-released/2880278)). Epic's example is a studio asking an agent to "process every take from today's shoot onto this MetaHuman", or scripting the whole pipeline to run in batch. The [Unreal Engine 5.9 release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes) describe the same change. They name AI integration through the Unreal MCP server as one focus of the wider release; it lets connected AI agents use the editor's own functions.

The forum post adds that users and AI agents can edit MetaHuman characters together, live in the editor through Python, and see each other's changes before they are saved ([Epic](https://forums.unrealengine.com/t/metahuman-5-9-released/2880278)).

## Fixing a leaning performer

The second change is to Markerless Motion Capture, a free MetaHuman Animator plugin that turns video from a single camera into full-body animation without suits or markers ([release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)). Epic says the animation in 5.9 is more accurate.

A new tilt correction model estimates the camera's pitch and roll, meaning how far it is tipped forward or back and to the side. The release notes say this stops performers from appearing to lean when the background has little texture and the camera estimate fails. The setting is called Enable Tilt Correction, applies to footage from one camera, and is on by default. Epic's announcement says the fix makes performers stand upright, "as they did in real life".

The plugin also changes the skeleton it produces. It now outputs a format Epic calls SMPL-FN instead of an SMPL-X body. Epic says this stays closer to the captured motion, has better-aligned finger joints and transfers more cleanly onto MetaHumans and other characters ([release notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes)). A separate option previews the motion on the Fortnite skeleton without extra setup.

The release notes list limits: Markerless Motion Capture is in Beta and supports one performer, a static camera, and Windows only.

## Why it matters

Tilt correction targets a visible error: a digital character that leans although the actor stood upright. Epic says the changes leave animation from "everyday video" needing less clean-up before it is usable. The agent tools move more of the processing from artists to software; Epic's release notes say artists can then spend their time "on the performance, not on the processing".

## What the notes do not show

These are Epic's own release notes. They give no accuracy figures, no comparison with marker-based capture and no independent test of the agent tools. This story makes no claim about how well either change works in production.

## Sources

- [Epic Games, Unreal Engine forums: MetaHuman 5.9 Released!](https://forums.unrealengine.com/t/metahuman-5-9-released/2880278), 2026-12-10
- [Epic Games, Epic Developer Community: Unreal Engine 5.9 Release Notes](https://dev.epicgames.com/documentation/unreal-engine/unreal-engine-5-9-release-notes), 2026-12-10

*This post was written with AI. Our rule is to check each claim against the linked sources. [About our AI use](https://uncanny.news/legal/ai-disclosure).*
