---
name: "meeting-minutes"
description: "Turns a meeting transcript (Teams, Meet, Zoom) into structured minutes: agreements, decisions, action items with owners and deadlines, plus a draft follow-up email to participants."
---

# Meeting minutes

Use this skill when a transcript, notes or recording of a meeting (Teams, Google Meet, Zoom) is provided and minutes, a note, an action list or an email with the agreements is requested.

## General rules
- Language: the language of the user; factual, concise, no embellishment. Keep technical terminology of the discipline unchanged (e.g. fire alarm, voice alarm, design stages, low-voltage installations).
- Do not invent anything. If the transcript lacks the owner, deadline or amount, write "to be agreed" and add it to the list of gaps.
- Do not assign tasks to people who were not clearly indicated. Labels such as "Room", "Unknown" or an unidentified speaker are not participants.
- Distinguish decisions (agreed) from proposals (discussed, no decision) and from open questions.
- Copy numbers, project names, document numbers, dates and amounts exactly. Mark doubtful fragments (poor transcription quality) "[to be verified]".
- If the transcript is very long or unclear, first ask one short question (e.g. which project it is and who attended), then write.

## Minutes structure
1. **Header:** meeting title, date, time and duration (if known), place/platform, project or topic, list of participants (name, company/role), person who prepared the minutes.
2. **Purpose of the meeting:** 1–2 sentences.
3. **Key agreements and decisions:** numbered list; each item is a specific decision in one sentence, with a short justification if one was given.
4. **Topics discussed:** briefly, divided by topic or discipline (e.g. electrical, fire alarm, low-voltage, automation, lighting), with key facts and numbers.
5. **Action table:** columns: No. | Task | Owner | Deadline | Notes. Deadlines in DD.MM.YYYY format.
6. **Open issues / risks:** what needs clarification, who should clarify it, what further work depends on (e.g. missing data from the client, approvals, discipline backgrounds).
7. **Next meeting:** date and topic, if agreed.

## Additions to the result
- **Draft email to participants** with the agreements and tasks: short, polite, formal business tone; thanks for the meeting at the beginning, a request to submit comments on the minutes within 2 working days at the end. Signature: use the user's own signature; never insert contact details from memory.
- **List of gaps:** what was not in the transcript but is needed for complete minutes.
- If the conversation concerned pricing, deadlines or scope, add a short section "Impact on scope and price" (what changed relative to the offer).

## Output format
- By default: a document with the minutes; the email as a separate draft at the end of the reply.
- If Word or PDF is requested, use the appropriate document skill.
- Deliver the result ready to send, without comments on how it was created. At the end, one sentence listing the items to verify.

## Standard process for Teams
1. In the meeting, turn on transcription (More actions > Record and transcribe > Start transcription) and inform the participants.
2. After the meeting, download the transcript (.docx or .vtt file) from the meeting chat in Teams or from OneDrive/SharePoint.
3. Upload it and write: "meeting minutes" plus the project topic.
