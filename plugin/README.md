# Form Whisperer

Fill in any paper or PDF form by conversation instead of box by box.

Forms are a wall for many people: older people, new immigrants, people with low vision or a cognitive disability, and anyone facing a tax form in January. A form asks hundreds of questions in its own order and vocabulary. A person tells one story.

## Install

```
/plugin install form-whisperer --marketplace lironsher/form-whisperer
```

## What the skill does

Share a form with Claude (a PDF, a scan or a phone photo) and ask for help with it. Claude then:

1. **Reads the whole form first**, including the small print, with no template.
2. **Explains and asks.** It says what the form is for and what to have at hand, then asks one simple question at a time, in everyday words. One answer often settles a dozen boxes, and sections that do not apply are skipped.
3. **Finds what you are entitled to.** Benefits, exemptions and discounts hidden in the small print are surfaced as you answer, with what to attach for each.
4. **Hands it back.** A sheet of exactly what to write in each box, your entitlements, and the next steps in order: what to sign, what to attach, who to hand it to.

Everything happens in the conversation. The skill installs nothing, runs no code and sends nothing outside your Claude session.

## Limits

- It is not tax or legal advice. For anything the form does not settle, it tells you who decides.
- Signatures stay yours to do by hand.
- Very small or blurry photos are harder to read; a sharper photo helps.

## Related

A separate open-source web app that writes the answers onto the original form for printing lives in the same repository: https://github.com/lironsher/form-whisperer

## License

MIT
