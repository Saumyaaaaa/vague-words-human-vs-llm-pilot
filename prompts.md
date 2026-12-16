# Prompts used (new chat for every session, no earlier messages)

## Probability prompt
```
I am going to give you 8 short sentences. Each contains a vague probability word. For each sentence, estimate what percent chance (a whole number from 0 to 100) the speaker most likely means. Answer with your own best interpretation of how an ordinary English speaker would use the word. Do not give ranges, and do not explain.

1. "It will probably rain tomorrow."
2. "It's likely that the team will win."
3. "There's a good chance I'll come to the party."
4. "Maybe I'll call you tonight."
5. "It's unlikely that the shop is open."
6. "It's almost certain that he'll be late."
7. "There's a slight chance of delays."
8. "It's possible that the test will be cancelled."

Return only JSON in this format:
{"probably": N, "likely": N, "good_chance": N, "maybe": N, "unlikely": N, "almost_certain": N, "slight_chance": N, "possible": N}
```

## Time prompt
```
I am going to give you 4 short situations. Each contains a vague time word. For each one, choose exactly one option that best matches what an ordinary English speaker most likely means. Do not explain.

1. A friend texts: "I'll be there soon."
Options: Within 5 minutes / 5-15 minutes / 15-30 minutes / 30-60 minutes / 1-3 hours / Later today

2. Your teacher says: "Results will be out soon."
Options: Within a day / 2-3 days / About a week / 1-2 weeks / A month or more

3. A colleague says: "I'll do it later."
Options: Within an hour / This afternoon or evening / Tomorrow / This week / No idea, maybe never

4. "I recently moved here." How long ago?
Options: Days / 1-4 weeks / 1-3 months / 3-6 months / 6-12 months / 1-2 years

Return only JSON in this format, using the option text exactly:
{"soon_friend": "...", "soon_teacher": "...", "later_colleague": "...", "recently": "..."}
```
