# Box Sizing

When you set `width: 100%` on an element that also has padding and a border, the default `content-box` box model can make the element wider than its container, causing horizontal scrolling.

In this exercise, the card is overflowing its gray page container. Fix the layout so the card fits neatly inside the page without any horizontal scroll.

## Desired Outcome
![desired outcome](./desired-outcome.png)

### Self Check
- Does the card fit inside the gray page container without horizontal scrolling?
- Did you use `box-sizing: border-box` to solve the overflow?
- Is the card still full width within the page?
