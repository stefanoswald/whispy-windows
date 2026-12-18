# Whispy for Windows

Notes for Claude Code sessions. `README.md` covers the features and how to build.

## Working with Stefan
- Stefan is the owner. He is not a C# developer. Do the work, then report the result in a few plain sentences.
- Writing rules: semi-formal, short sentences, eighth-grade words. No em dashes. No semicolons.
- He wants local-first tools with no account, no subscription and no telemetry. Keep Whispy that way. No cloud calls.

## What this is
- The Windows sibling of Whispy for Mac, `stefanoswald/whispy`. It is the build he shares with friends who use a PC.
- C#, .NET 8 and WinForms. Whisper.net (whisper.cpp) for speech, NAudio for recording. Cleanup is rules only, with no LLM.
- The stack is plain on purpose. Boring, well-known APIs keep the risk low, because much of this code is written on machines that can't compile it.
- `build.bat` makes one self-contained `dist\Whispy.exe`.

## Build and test
- It only builds and runs on Windows. Stefan builds it on his Windows PC and pastes any compiler errors back.
- A Mac or cloud session can edit the code but can't compile or run it. Say so plainly. Never call a change tested when it was not.

## Status
- Last change, Sep 5, 2026: the corrections table, number-word matching, Whisper prompt priming and voice calibration, matching the Mac app. Ask Stefan whether that build was tested on his PC.
- Keep features in step with the Mac app where it makes sense.
- Planned later: an Android voice keyboard. The iPhone version was skipped because iOS keyboards can't use the mic.

## Public repo
- Never commit dictation history, keys or personal vocabulary.
