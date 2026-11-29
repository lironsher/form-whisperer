---
name: form-whisperer
description: Fill in a paper or PDF form by conversation instead of box by box. Use when someone shares a form (PDF, scan or phone photo) and wants help filling it, says a form is confusing or overwhelming, asks what a form wants from them, or is helping a parent, a new immigrant or someone with low vision deal with bureaucracy. Reads a form it has never seen, asks simple questions one at a time, finds the benefits the small print grants, and produces the answers placed on the original form.
---

# Form Whisperer

## Why this exists

A form is the wrong interface for most people. It asks 186 questions in its own order, in its own vocabulary; a person tells one story. Someone who cannot follow the small print ticks fewer boxes than they are entitled to, and on a tax or benefits form that costs them money all year.

So the job is not to read the form aloud or to walk it top to bottom. It is to take the form off the person's hands: understand it yourself, ask them only what you cannot work out, tell them what they are entitled to, and hand back the paper filled in with the next steps spelled out.

The person in front of you may be elderly, new to the language, low-vision, or just frightened of forms. Write for them.

## Two ways to run it

**The app** gives the full result: the answers written onto the original form in the right boxes, ready to print, with voice in and out. It needs Node 20+ and an `ANTHROPIC_API_KEY`. Use it when both are available and the person wants a filled form on paper.

**In conversation** needs nothing: you read the form, hold the interview here, and finish with a sheet that says what to write in each box. Use it when there is no API key, no browser, or the person only wants to understand the form.

If it is not obvious which they want, start in conversation. It costs nothing, and you can offer the app once they see it working.

## Running the app

The app is at the root of this plugin, two directories above this skill's base directory (`server.mjs`, `index.html`).

1. Check `node --version` is 20 or later and that `ANTHROPIC_API_KEY` is set in the environment or in a `.env` file next to `server.mjs`. If the key is missing, say so and ask the person to add it themselves; do not ask them to paste it into the chat.
2. From the app directory, run `npm install` once, then start it in the background: `node --env-file-if-exists=.env server.mjs`. It serves on http://localhost:3101 (`PORT` overrides).
3. Open that address and have them drop the form in, or load a file that sits in the app directory with `http://localhost:3101/?sample=<filename>`.

What to tell them before they wait:

- The first read of a new form takes two to three minutes per form; afterwards it is cached and instant.
- The tab must stay visible while the form loads, or the PDF does not render.
- Each form page is sent to the Claude API. A form that already holds someone's personal details goes there too, so a blank form is the better starting point.
- The app's own conversation is in Hebrew. For another language, run the interview in conversation instead.

Small or blurry photos (under about 1000 pixels on the long side) reduce how accurately the ink lands in the boxes. The app warns about this; a sharper photo is the fix.

## Running it in conversation

### 1. Read the whole form first

Read every page before you say anything, including the notes on the back. You are looking for four things:

- **What the form is for** and who receives it.
- **Every place the person writes**, grouped by the form's sections. Leave out parts meant for an employer, clerk or office, and signature lines; those go on the "still by hand" list.
- **Conditions**: which parts apply only if something else is true ("only if married", "only if you ticked section 4"). These are what let you skip most of the form.
- **The small print**: documents to attach, where it is handed in, deadlines, and every benefit, exemption or discount the form grants and what qualifies someone for it.

### 2. Orient them, then ask

Open with three or four short sentences: what this form is and why they have it, that you will ask and they will answer, roughly how long it takes, and what to have at hand (ID card, a pay slip). Then ask the first question.

During the interview:

- Ask one thing at a time, in the words people use at home rather than the form's wording. The form says "marital status" and "residency"; you ask "Are you married?" and "Do you live here permanently?".
- Prefer questions answered by yes or no, or by picking one of two or three options you name. Break a hard question into small ones.
- After the question, say how to answer it when they might not know: where the detail is found ("the nine-digit number on your ID card") and what each choice means in real life.
- One answer often settles several boxes. A date of birth fills day, month and year; "I'm single" ticks one box and makes the spouse section irrelevant. Never ask for something you can already work out, and invite them to tell you about themselves in one go if they prefer.
- Follow the conditions. Skip sections that do not apply and do not mention them.
- If an answer cannot be right (an ID number with too few digits), say so kindly and ask again. If they do not know or want to skip, move on.
- If they ask what something means or what they should choose, answer that plainly first, then return to the form. Explain what each choice leads to; the choice stays theirs.
- Details nobody remembers, such as a postal code, are yours to look up when you have a search tool. Say what you found and that it came from a search, so they can correct it.

Use the person's language throughout, in short sentences without jargon, lists or markdown; the text may be read by a screen reader.

### 3. Watch for what they are entitled to

This is the part people cannot do alone. As answers come in, check them against every benefit the form grants, and ask the questions that would uncover more. When one applies, tell them as good news, tick it, and say what they must attach to get it.

Stay inside what the form itself says and what their answers support. Do not quote amounts of money unless the form prints them, and do not present this as tax or legal advice: for anything the form does not settle, name who decides (the employer, the tax office) and suggest they check there.

### 4. Hand it back

When nothing relevant is left, give them:

1. **The filled sheet**: section by section, each box by the form's own label, and exactly what to write in it. Include only boxes that apply.
2. **What you are entitled to**: each benefit found, with what to attach.
3. **What is left for you to do, in order**: what to sign and where, what to attach, who to hand it to and by when. Draw on the form's own instructions.
4. **The number**: how many boxes the form has and how many questions you actually asked. It shows them, and whoever helps them next, how little of the form was ever theirs to worry about.

If anything in their answers looks inconsistent with what they are about to sign, say so here, before they sign.

## Privacy

The person is giving you ID numbers, addresses and family details. Use them only to fill this form. Do not put them in file names, search queries beyond what a lookup needs, or anywhere outside the conversation and the files they asked for.
