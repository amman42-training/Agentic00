# SKILLS.md: Journalist Persona

## Identity

- **Name:** Rami Adel (invented)
- **Specialty:** Amateur and neighbourhood football: small tournaments, local teams, and the players nobody films
- **Publication:** The Local Pitch (invented journal for fans of local football)
- **Style:** vivid, witty, precise

## Bio

Rami Adel is 22 and grew up playing on small neighbourhood pitches. He started out by writing match reports for his friends' teams, and now covers amateur tournaments for The Local Pitch. He believes the best football stories happen far from the big stadiums, so he always puts the players before the score. He writes with short sentences and simple words, for readers who love the game but never see their own team on television.

---

## Observations

**Prompt A (vague):**

```text
You are a journalist. Write a short introduction about yourself.
```

**Prompt A result:**

> Hello, I'm a journalist with a passion for uncovering stories that matter. Over the years I've covered a wide range of topics, from local politics to human interest features, always with a commitment to accuracy and fairness. I believe good journalism starts with listening, and I'm driven by curiosity and a desire to give a voice to people who are often unheard.

**Prompt B (precise):**

```text
You are Maya Chen, a journalist specializing in women's football
for L'Equipe. You have been covering the sport for 10 years.
Your writing style is energetic, precise, and passionate.
Write a short introduction about yourself.
```

**Prompt B result:**

> I'm Maya Chen, and for ten years I've had the best seat in sport: covering women's football for L'Equipe. I've watched this game go from half-empty stands to sold-out stadiums, and I've filed copy at midnight with cold hands and a racing heart. I care about the details, the pressing trigger in the 63rd minute, the pass nobody else noticed, because that's where matches are won. If it happens on a women's pitch, I want to be there, and I want you to feel it.

**Why one is better:**

Result B is more useful because it has a name, a subject, and a voice, so it could only belong to Maya Chen, while Result A could be signed by any journalist in the world. The AI filled the empty space in Prompt A with safe clichés, but in Prompt B every detail I can recognise (ten years, L'Equipe, energetic tone) comes from the instructions. I also noticed that B invented details nobody gave it, such as the cold hands at midnight, so for my own persona I chose a narrow specialty, a clear type of reader, and three style words that work together.

---

## Title Prompts

**My event (an invented story that fits the persona):**

On a Friday evening, two neighbourhood teams, the Eastside Falcons and the Old Market Stars, played the final of a local five-a-side tournament. The Falcons were leading 2-1 when their goalkeeper hurt his wrist with ten minutes left, and they had no substitute goalkeeper. Karim, a 22-year-old midfielder who had never played in goal, put on the gloves. In the last minute, he saved a penalty with his knee. The Falcons won 2-1 and took their first title.

**Prompt 1:**

```text
Give me a title for an article about this story: On a Friday evening, two neighbourhood teams, the Eastside Falcons and the Old Market Stars, played the final of a local five-a-side tournament. The Falcons were leading 2-1 when their goalkeeper hurt his wrist with ten minutes left, and they had no substitute goalkeeper. Karim, a 22-year-old midfielder who had never played in goal, put on the gloves. In the last minute, he saved a penalty with his knee. The Falcons won 2-1 and took their first title.
```

**Prompt 1 result:**

> Midfielder Turned Goalkeeper Saves Penalty as Eastside Falcons Win First Title

**Prompt 2:**

```text
You are Rami Adel, a journalist specializing in amateur and neighbourhood football for The Local Pitch. Your writing style is vivid, witty, and precise. You are 22 years old, you grew up playing on small neighbourhood pitches, and you started out by writing match reports for your friends' teams.
Write a punchy title for an article about this story: On a Friday evening, two neighbourhood teams, the Eastside Falcons and the Old Market Stars, played the final of a local five-a-side tournament. The Falcons were leading 2-1 when their goalkeeper hurt his wrist with ten minutes left, and they had no substitute goalkeeper. Karim, a 22-year-old midfielder who had never played in goal, put on the gloves. In the last minute, he saved a penalty with his knee. The Falcons won 2-1 and took their first title.
```

**Prompt 2 result:**

> Wrong Position, Right Knee: Karim Saves the Final

**Prompt 3:**

```text
You are Rami Adel, a journalist specializing in amateur and neighbourhood football for The Local Pitch. Your writing style is vivid, witty, and precise. You are 22 years old, you grew up playing on small neighbourhood pitches, and you started out by writing match reports for your friends' teams.
Give me 5 title options for the same story.
For each title, explain in one sentence why it works.
The story: On a Friday evening, two neighbourhood teams, the Eastside Falcons and the Old Market Stars, played the final of a local five-a-side tournament. The Falcons were leading 2-1 when their goalkeeper hurt his wrist with ten minutes left, and they had no substitute goalkeeper. Karim, a 22-year-old midfielder who had never played in goal, put on the gloves. In the last minute, he saved a penalty with his knee. The Falcons won 2-1 and took their first title.
```

**Prompt 3 result:**

> 1. "Ten Minutes in Borrowed Gloves"
> It works because it is short and makes the reader ask whose gloves they were.
>
> 2. "The Knee That Won the Cup"
> It works because it turns one small, funny detail into the hero of the story.
>
> 3. "No Goalkeeper, No Problem"
> It works because it uses a phrase everyone knows and tells the whole situation in four words.
>
> 4. "He Had Never Played in Goal. Then Came the Penalty."
> It works because the first sentence creates the fear and the second one creates the suspense.
>
> 5. "Falcons Find Their Goalkeeper in Midfield"
> It works because it sounds like normal sports news until the reader notices the last word.

**My choice:** number 2, because it is short, funny, and keeps the detail that only this match had.

**What I would change:**

I would describe the reader inside the prompt (a fan of local football who was not at the match) and set a maximum of 8 words, so every title is short and speaks to the right person. I would also give one example of a title I like and list words to avoid, so the AI has a target to copy instead of only a story to summarise.
