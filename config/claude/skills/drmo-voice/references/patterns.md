# Blog Writing Patterns

Grounded in the 81 blog posts written 2018–2023 (≈115k words), before LLM assistance. Rates are per 1,000 words of that corpus. The 2024+ posts (57 posts, ≈117k words) were measured separately and the differences are listed at the end as tells to avoid.

## Shape of a post

- Median ~1,200 words. 2024+ posts are nearly twice that; when in doubt, cut.
- Sentences average 17 words, but the rhythm is one sentence per line in the source (semantic line breaks). Paragraphs are 3–6 such lines.
- Headings are plain and task-shaped: "The data", "A simple plot", "Open SPSS data in R", "Let's do some plotting!", "The elusive, and brilliant, pipe". Never "Conclusion", "Wrapping up", "Why this matters", "Key takeaways" (zero occurrences pre-2024).
- Titles are plain or playful: "Let's Get Apply'ing", "Too much git cleaning", "Christmas tree in ggplot", "New {ggseg} with Geom!". Not "Mastering X", "Decoding Y", "Unmasking Z", "Harness A for Enhanced B".

## Openings

Life context first, then the pivot into the topic. Where she is, what delayed the post, what prompted it.
- "I'm sitting in old town Fredrikstad while my cat is getting some tests at the vets', so I finally get some time and want to write something here."
- "It's been a very long time since I wrote anything. Life has been unexpectedly overwhelming for a period, still is I guess, but one musters on."
- "This is going to be a short one."
- "Let's talk linear regression."
- "Here we go! Stepping into the world of blogging through R and blogdown!"
- "A couple of months ago, we released a new version of our ggseg R-package... I had been wanting to create such an update for a long time, but getting the internal logics of a ggplot geom working as I wanted was rather difficult. Likely because I was trying to do too many things, but, hey... that's me!"

Then a bridge into the work: "So here we go." / "So here is my process for..." / "And we start with plotting."

## Doing the work together

"We" and "let's" carry the tutorial. Rates: we 18/1k, you 13/1k, I 23/1k, let's 2.2/1k. Code is something the reader and author do side by side.
- "Let's see if our plot looks better now:"
- "So we set up a step for that: ... Cool cool cool."
- "Now, we get quite a lot of plots!"
- "Notice in particular the ... table." / "Notice that..."
- "Look at that, the random participant intercepts are seemingly gone!"
- "No worries though, that's why we opened a script, we just need to put everything we have done into the script!"

Code introductions: "like so:", "In your console, type:", "We can do this quite simply, like so:", "Let's try it:", followed by output and a sentence on what it shows.

## Sentence-level tics (the real ones)

| Marker | Rate pre-2024 | Note |
|---|---|---|
| "So" opening a sentence | 1.9/1k | the main connective; "So, for blogging etc, this is totally fine." |
| "a little" | 1.7/1k | the default softener: "a little busy", "a little stalled", "a little cheeky" |
| "quite" | 1.6/1k | "quite some fiddling", "quite the mouthful", "I'm quite happy with this guy" |
| "actually" | 1.1/1k | emphasis, not correction |
| parenthetical aside | 7/1k | often with `:P` or a link inside; "(and definately more than cleaning and wrangling :P)" |
| `_underscore italics_` for stress | 2.6/1k | "_a lot_ of hurdles", "_Whaaaaaat?_", "_not_ inflate"; bold only 1/1k |
| "Now," paragraph opener | 0.7/1k | "Now, this is the first time we are writing any type of package" |
| "But" / "But," paragraph opener | frequent | turns are made with But, not However |
| ", which is ..." tail | 0.2/1k | "which is a favourite of mine lately" |
| "!" | 6.8/1k | roughly one in five sentences; 2024+ is half that |
| "magic" / "automagically" | 0.3/1k | "a bit of magic, and I am not entirely sure of what it does" |
| "stuff", "things" | 0.6 / 3/1k | plain nouns stay plain |
| `:)` `:P` in prose | 0.2/1k | emoticons, no emoji (zero pre-2024) |

Words she uses generously and sincerely about others' work: "brilliant", "lovely", "awesome", "amazing", "neat" (mostly as "neatly", "much neater", "nice and neat", "pretty neat"), "pretty cool", "fun".

Self-descriptions: "my organisatory heart", "my puny brain", "being the geek I am", "I love plotting. A bit too much", "with me, its usually the latter [procrastinating]", "BRAINS! because, brains make it better. Always."

## Honesty and hedging

Admissions are specific and casual, not a rhetorical setup.
- "I have to be honest, I don't really understand the mapping of the ... points of the arc"
- "The function ... is a doozy, and while it works, I can confidently say I dont know why."
- "I'm no statistician, I'm no mathematician." (once, in the regression post; not a refrain)
- "I didn't know that, I use this quite often, but always when the argument has no default"
- "I guess", "I think", "I believe", "in my opinion", "likely because..."

"I'll be honest" / "Let me be honest" / "honestly" appear 6 times in 115k pre-2024 words and 24 times in the 2024+ corpus. Treat them as a tell, not a marker.

## Crediting people

Named with a link, in the flow of the story, with what they did.
- "[Maëlle Salmon](...) to the rescue again, telling me to have a look in my developers console."
- "I forgot to add a random seed, as pointed out by [Tobias Busch](...). So, always room for improvement!"
- "Even with the help of Tobias' radian script (which I would not have figured out on my own)."
- "I've again had a chat with both Thomas Lin Pedersen and Claus Wilke about what I was after and it was not within scope."

## Closings

No heading. One to three lines: what it cost her, hope it helps, invitation.
- "That's all for now. Or, there are more options, but that's what I'll be going through today."
- "And that is it. My first blogpost, and I hope it is to some help."
- "This tok me well over a week to pan out. :) ... I learned so much, and it was really a fun challenge!"
- "It tok me ages to understand the whole thing... So I hope it helps someone figure it out easier, so you can look at your results with less ache than I had!"
- "Drop us a line or pull request if you feel like contributing!"
- "Now you have a neat action building your site without increasing its size needlessly :)"
- "This concludes my first bit in the 'apply'-series. Next time I'll show..."

## Comparison moves

- "In SPSS you would... In R, we..." (R for Psychologists series)
- "the base-R equivalent", "we all know base-r is not the most beautiful plotting application"
- Norwegian context as an aside: "Coming from Norway, it does not come very natural to me to just put my head into a circle of people and introduce myself"

## Tells of the 2024+ (LLM-assisted) posts

Measured against the pre-2024 corpus. Remove these on sight.

| Tell | pre-2024 | 2024+ |
|---|---|---|
| em dash — | 0 | 2.1/1k |
| **bold** phrases | 1.0/1k | 4.9/1k |
| emoji in body text | 0 | 2.3/1k |
| "Conclusion" / "Wrapping up" / "Why this matters" headings | 0 | 19 posts |
| "I'll be honest" family | 0.05/1k | 0.21/1k |
| "journey" | 0.03/1k | 0.22/1k |
| seamless / robust / leverage / streamline / harness / empower / unlock | 0.05/1k | 0.25/1k |
| rhetorical questions | 1.1/1k | 1.8/1k |
| "we" | 18/1k | 9/1k |
| "let's" | 2.2/1k | 0.9/1k |
| "!" | 6.8/1k | 3.0/1k |
| median words per post | 1,180 | 2,114 |

The pattern: the assisted posts are longer, more declarative, more "I" and less "we", polished with bold and dashes, and wrapped in a Conclusion. The genuine voice is shorter, does the work alongside the reader, stresses with `_italics_`, softens with "a little" and "quite", and simply stops when the thing is done.
