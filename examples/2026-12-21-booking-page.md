# Handoff — Salon booking page

> Fictional example, to show a filled-in handoff.

- **Date:** 2026-12-21
- **Written by:** Agent 1 (stopped because it ran out of credits)
- **Handed to:** Agent 2
- **Owner:** the salon owner

## 1. Goal
A one-screen page where a client picks a service and sends a booking request over WhatsApp.

## 2. Context
The salon only works by appointment, Tuesday to Saturday. Most clients arrive from Instagram, on their phones. The owner wants fewer messages asking about prices.

## 3. Done
- [x] Page copy approved by the owner — `page/approved-copy.md`
- [x] Services and prices — `page/services.md`
- [x] Page structure in HTML, unstyled — `page/index.html`

## 4. To do
1. Apply the brand colors and font to `index.html` — owner: Agent 2
2. Make the button open WhatsApp with the chosen service already in the message — owner: Agent 2
3. Test on a phone and send a screenshot to the owner — owner: Agent 2
4. Publish — owner: salon owner

## 5. Fixed rules
- The copy in `approved-copy.md` goes in word for word.
- Prices come only from `services.md`. Nothing invented.
- Nothing goes live without the owner's approval.

## 6. Definition of done
- Opens on a phone with no sideways scrolling.
- Each service, when picked, opens WhatsApp with the right message.
- The owner saw the screenshot and replied "approved".

## 7. Return
- **Did:** items 1 to 3 under Done.
- **Where:** `page/` folder.
- **Pending:** items 1 to 4 under To do.
- **Needs a decision:** which WhatsApp number goes on the button, the personal one or the salon's.
