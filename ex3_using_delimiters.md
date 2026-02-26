# Exercise 3: Using Delimiters to Define Context

## Objective: Restrict responses to a specific block of text.

## Place a passage inside delimiters (### or triple backticks).
## Add instructions: “Answer using only the text inside the delimiters.” 

### With Delimiters
```
Climate change occurs mainly due to the burning of fossil fuels, which releases carbon dioxide into the atmosphere.
```
Answer using only the text inside the delimiters.

**Question:** What causes climate change?

**Output:** Climate change occurs mainly due to the burning of fossil fuels, which releases carbon dioxide into the atmosphere.

### Without Delimiters

**Output:** Climate change is caused by burning fossil fuels, deforestation, industrial activities, transportation emissions, and agricultural practices.

## Compare the output with and without delimiters to see the effect.

 | Feature                | Without Delimiters | With Delimiters |
| ---------------------- | ------------------ | --------------- |
| Uses outside knowledge |   Likely           |   Restricted    |
| Accuracy control       | Low                | High            |
| Hallucination risk     | Higher             | Lower           |
| Easy validation        | Hard               | Easy            |
   