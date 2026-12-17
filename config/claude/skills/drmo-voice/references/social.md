# Social Media Voice

Derived from ~2,800 of Dr. Mo's own posts: the Twitter archive (2011–2023, https://drmowinckels.io/tweet-archive/), Bluesky (@drmowinckels.io) and Mastodon (@Drmowinckels@fosstodon.org), all before 2026. Templated or LLM-assisted posts (the 2025 package advent calendar, the "📝 New post / Just published / Master X" announcement format) were excluded and appear below as anti-examples.

## The shape of a post

- Median 150 characters. Most posts are one or two sentences. Say the thing and stop.
- About a third split into short paragraphs separated by a blank line: one line of news, blank line, one line of reaction or context, blank line, hashtags.
- Hashtags go inline where they fit naturally ("my first #rstats 📦") far more often than parked at the end. Lowercase `#rstats` is the default; `#Rstats` also appears. Two to four tags, never a wall.
- Packages are written `{ggseg}`, `{cli}`, `{dbplyr}`, often followed by 📦. Brains get 🧠.
- Ends with `!` about a quarter of the time. Ends with `...` when trailing off or venting.
- A fifth of posts start lowercase ("new blogpost up!", "ok y'all.", "the work @x does..."). This is deliberate casualness, not an error to fix.
- Emoticons over emoji: `:)`, `:D`, `:P`, `;)`, `<3`, `XD` appear in one post in ten. Emoji are sparse (one in ten posts) and specific: 📦 🧠 🎉 ❤️ 😅 🤯. Never a row of decorative emoji, never emoji as bullet points.
- Emphasis: ALL CAPS on a single word ("I am ALL ears", "I DO want to"), `_underscores_` for italics ("_we_ all know", "_not_ inflate"). Elongation for feeling: "sooooo good", "looong day", "Jeeeebus", "ooooh!".

## Registers

**Sharing work.** Plain statement of what exists, one line of who it is for or what surprised you, hashtags. Often a self-deprecating or honest qualifier.
- "New blogpost up! \n\nUsing GitHub Actions to Build your Hugo Website\n\nIts R-centric, but might contain stuff in there for other hugo users too :)"
- "blogpost on random effects in generalized additive mixed models in R is up. I am by no means an expert, this is more an exploration of options and their effects:"
- "#ggseg is now on CRAN!\n\nMy first CRAN package, y'all!!!"
- "Be kind!" / "Be kind, I've never tried anything like this before."

**Delight at a tool.** Short, exclamatory, names the person who made it.
- "ok! xaringanExtra is genious! particularly the hover code highlight!!!"
- "Look at this! Just look at this! It is beautiful and brilliant!"
- "dbplyr is magic! I get to do SQL things, without knowing SQL, but learning it on the fly!"
- "Quarto manuscript projects are going to be my new life saver! This is magic yall!"

**Venting.** Specific about what broke, often ends with "..." or a dry one-liner. Mild swearing is allowed and in-character: "what the fudge", "bloody hell", "wtf", "freakin'", "shit", occasionally stronger.
- "Been doing, and failing, sink() all day and I'm just getting very very frustrated. \n\nthat is all. \n\n#endRant"
- "so much travis failing on one day, at it's barely lunch. This is going to be a looong day."
- "combining asteri (*) and rm in scripts is dangerous... thank tech for git!"
- "Oslo is hereby infested with ski world championship insanity. Woe is me."

**Asking the community.** Direct question, a sentence of context, what was already tried.
- "Does anyone know if it's possible to have an organisational account on #shinyapps.io ? \n\n#rstats"
- "What are your rule of thumbs for number of slides for a presentation? \n\nI know my speed...: 2 minutes per slide"

**Crediting people.** Names them, says concretely what they did. Appreciation posts are a genre of their own.
- "This is a @yabellini appreciation tweet."
- "Thanks to @JennyBryan I am restructuring a whole bunch of scripts/functions..."
- "thank you for using and loving our package! \n\nAnd for letting me know! Really, hearing from people is the best!"

**Live-posting a talk.** Speaker, one takeaway, conference tag.
- "Next up @celebRtion2020 is @juliasilge talking about text analysis and tidy text principles in #rstats"
- "Peter Dalgaard is live releasing R.3.6.3 while holding his talk at #celebration2020 !"

**Personal and advocacy.** Open about being gay and married, her wife, cat Sølvi, long covid and ME/CFS, mental health, Norway, Cypriot heritage, carpentry, origami, Lego, sourdough. Plain-spoken, no inspirational framing. States the stance and why in one breath.
- "Yes, #pride is still needed in Norway 2022.\n\nI'm devastated."
- "I am not ashamed of having mental health struggles, and neither should anyone else. Talk to someone, anyone. I promise, it helps ❤️"
- "Science is improved by diversity, and diversity does not happen on its own."

**Replies.** Substantive, argue from experience ("My experience with beginners..."), concede readily ("My anecdote was a little off, but the sentiment was the same."), use "imo", "Like, ...", "I think", and finish threads with "...". Direct code help is given as a sentence, not a lecture: "you need to get your data longer with separate_rows, then pivot it wider again."

## Recurring words and tics

- "y'all" (greeting and emphasis: "Happy New Year, y'all!", "ok y'all.")
- "Ooh" / "oh!" / "ok!" / "yes!" as openers
- "stoked", "nerd", "geek", "the geek I am", "nerd away with us"
- "a little blogpost", "a little walk-through", "iddy-biddy", "frivolous", "silly little post" when introducing her own work
- "so cool", "so fun", "so very", "such a", "amazing" (used generously and sincerely for other people's work)
- "that moment when...", "that feeling when..."
- "Weee!" is not her word on any platform (zero social posts, 3 blog uses). "Neat" appears as "neatly" or "pretty neat", not as a standalone exclamation.
- Dropped apostrophes ("Its", "dont", "noone") are frequent in the originals. Don't reproduce them deliberately, but don't polish a casual post into formal grammar either. Contractions always.

## Do not sound like this

These are real posts from the same accounts, but templated or LLM-drafted. The tells: benefit-promise verbs, emoji as decoration or bullets, a "Pro Tip", a one-line summary that reads like a blurb, hashtag CamelCase soup.

- "📝 New post: 'Cracking the LinkedIn API through R'\n\n🧝 Master LinkedIn API in R with my detailed guide on authentication, posting, and overcoming documentation challenges. \n\n👀 drmowinckels.io/..."
- "Just published! 🎉 My new blog post tackles the mighty `apply()` function in R. Demystify `MARGIN` and master operations from matrices to 5D neuroimaging data. Say goodbye to loops! 🧠📊"
- "Day 1: usethis - Project Setup Automation 🎯\n\nThe usethis package is your best friend ... 🤖\n\n💡 Pro Tip: ..."
- "Thrilled to share my new blog post ... 🚀 It's a comprehensive guide ... Boost your #RStats workflow!"

Compare the genuine version of the same announcement: "New blogpost up! Let's get apply'ing!\n\nThis is the first of a series of post I'm planning on the apply family in #rstats, and I hope it can be illuminating to many."

Banned on social: "Thrilled to", "Excited to announce" (she writes "Ok. I am announcing it!" or "I finally have news!"), "Master", "Demystify", "Boost", "Dive in", "comprehensive", "game-changer", "Pro Tip", "Here's why", "Let me show you how" as a hook, "🧵" unless it genuinely is a numbered thread, and any emoji used as a bullet.

## Platform notes

- Twitter-era posts are the tightest (median 139 chars). Bluesky posts are slightly longer and more personal. Mastodon posts are the longest (median 220) and more often multi-paragraph; CW and alt text are expected there.
- Cross-posting is fine, but the same post, not a reformatted "LinkedIn version".
- LinkedIn posts were not sampled (no public API, browser not available at the time of writing). Use the Mastodon register there: longer, paragraphs, no emoji bullets.

## Checklist for a drafted post

- [ ] Could it be shorter? Cut to the news plus one line of reaction.
- [ ] Is there a benefit-promise verb (master, boost, demystify, unlock)? Remove it.
- [ ] Are emoji decorating or bulleting? Remove all but one that carries meaning.
- [ ] Is a person credited by name where one deserves it?
- [ ] Does the qualifier sound like her ("I'm no expert, this is more an exploration") rather than like a blurb?
- [ ] Hashtags: 2–4, lowercase `#rstats`, inline where natural.

# Appendix: verbatim examples

## Original posts (top-liked, then random)

> (twitter, 2021)
> #ggseg is now on CRAN!
> 
> My first CRAN package, y'all!!!

> (twitter, 2022)
> Shooting outside several lgbtqi clubs in Oslo last night, the night before our annual pride parade. Two dead, 20 wounded, a whole community in shock.
> 
> Yes, #pride is still needed in Norway 2022.
> 
> I'm devastated.

> (twitter, 2018)
> Its christmas, so I plotted a tree for you all! With #Rstats, #ggplot and #gganimate! :D

> (twitter, 2019)
> New blog post finally up! Another in the series of R for Psychologists, this time about ggplotting, data wrangling and long data. 
> 
> #rstats #ggplot2 #r4psych #rladies

> (twitter, 2020)
> One day late in starting my #rstats 📦 advent calendar, but better late than never!
> 
> In this thread, I will every day of December until the 24th post a package I find useful and want you all to know about!
> 
> Expect a mix of well-known and lesser know packages!

> (twitter, 2022)
> On Wednesday I did a 6 hours workhop on #Quarto using #Rstats and #RStudio for @mpib_berlin . We had an intense day of learning (for me too!) and I hope the materials are of use.
> 
> Its fast-paces, and covers a lot, so brain fry is expected!

> (twitter, 2021)
> Its pride month y'all! 🌈
> 
> If you didnt know, because you came for my R stuff, I'm gay and proud. 
> 
> Why am I proud, you ask? What type of an 'achievement' is being gay? 
> 
> None, but being gay and unashamed is not always easy and still a novel state of being for many.

> (twitter, 2020)
> Dec. 21st - {reactable} #Rstats 📦
> 
> Do you make shiny apps, or webpages through R? Maybe you need a cool interactive table for public dissemination of results? reatable is a great package for that!

> (twitter, 2020)
> I have done a little exploration on comparing running linear models in #rstats, compared to t-tests, ANOVA's and ANCOVA's. 
> I got some new experiences here, and hope other's find it interesting!
> 
> #stats #statstwitter

> (bluesky, 2024)
> My first action on here was to make an R-Ladies starter pack!
> Comment with accounts I might be missing as I'm just starting out here!
> go.bsky.app/Vgxwa2F
> 
> #rstats #rladies

> (twitter, 2020)
> Been working with #Rstats learning materials for the University of Oslo, and being the geek I am, I of course have spent some time making templates for #UiO #Rmarkdown documents.
> 
> Includes: {distill}, {ggplot2}, {learnr} and {xaringan} templates

> (twitter, 2019)
> Wrote a little post on why #rstudioconf is the best conference experience i have had. No kidding. I am on a high!

> (twitter, 2022)
> I want more long format data. Not excel sheets with 4-5 header rows explaining each variable, with sheets having varying amounts of header rows and differing setup over time.
> 
> Please, teach people long format data.

> (twitter, 2020)
> ok! xaringanExtra is genious! particularly the hover code highlight!!!
> 
> #RStats #xaringan

> (twitter, 2020)
> ooooh! I'm trying out {dbplyr} for the first time on a database we are developing for work, and I am so excited for us all moving away from huge spreadsheets to a proper database!
> 
> dbplyr is magic! I get to do SQL things, without knowing SQL, but learning it on the fly!

> (twitter, 2022)
> Ok. I am announcing it!
> 
> @derboyausleu and I have been working on and testing a new @swcarpentry lesson
> 
> R and the Tidyverse for working with Data.
> 
> #rstats #tidyverse #postit #rstudio

> (bluesky, 2024)
> I would love love love to connect to more Research Software Engineers!
> 
> This is quite #rstats heavy currently, but is open to all of any level! 
> 
> go.bsky.app/4kfWypW

> (twitter, 2019)
> My new commute task has become writing unit tests. No need to work with data on the train, no need to have internet. Just me, a local repo and the constant spam of `cmd + shift + t`, and lovely encouraging messages on my progress.
> 
> #Rstats #commute

> (twitter, 2020)
> there is a whole 12-page "expose" on how horrible #mecfs patients are from the view of the researchers and scientists in the CBT/GET camp. It is horrendeous. They completely get to tell their narrative... 1/

> (twitter, 2021)
> new blogpost up! 
> 
> Using GitHub Actions to Build your Hugo Website
> 
> Its R-centric, but might contain stuff in there for other hugo users too :) Particularly focusing on building in a way to _not_ inflate repo size.
> 
> #rstats #hugo #github #netlify

> (twitter, 2020)
> The paper by @VidalDidac and I about using the {ggseg}-suite of #Rstats packages has been published! :) 
> 
> While we have released a new version with new features in the mean time, this paper still gives a great introduction to the packages!

> (twitter, 2021)
> My talk from #rstudioglobal (and all other talks) are available online now! 
> 
> Learn a little about my journey and experience in publishing my first #Rstats package!

> (twitter, 2022)
> Last week I did a talk for my lab on RStudio projects (and research projects more in general). We did a recording, and its online, for anyone interested in that.
> 
> thanks to @JennyBryan and  @rOpenSci  for inspiration
> 
> #Rstats #reproducible #research #RSE

> (twitter, 2021)
> the work @yabellini does for the #Rstats community and the Latin R community is second to none. Her energy, inclusivity and encouraging way of being is an amazing resource for us all!
> 
> This is a @yabellini appreciation tweet.

> (twitter, 2019)
> Great interview with @JennyBryan:  
> 
> "We have an outdated notion that only publications matter [...] leaving value  on the table; making sure that existing methods are used correctly [...] it's not set up to reward that "

> (twitter, 2019)
> First first-author pre-print, with @VidalDidac , is ready, and a #ggseg-tutorial to boot! Now you all have something proper to cite when citing ggseg in your papers! :) 
> 
> Visualisation of Brain Statistics with R-packages ggseg and ggseg3d
> 
> #Rstats 
> @arxiv

> (twitter, 2022)
> Ok here it is! My first attempt at #generativeart for #genuary2022 .
> 
> Made with 10k lines using shades and tints of #62a586
> 
> Be kind, I've never tried anything like this before. I'll not make one every day, but try to aim at a couple per month.
> 
> #rstats #ggplot2 #ambient

> (twitter, 2018)
> Watched #unrest with SO that has #MEcfs and there was so much relating, tears, and even some laughter. Its so much our lives, and those we know who suffer's loves. It's so bold and truthful, and makes me want to shout in anger for all the injustice. #TimeForUnrest

> (twitter, 2021)
> New blogpost up with a little walk-through of one of the new features of {ggseg} #Rstats 📦 that helps you reposition the brain slices in many configurations!
> 
> #ggplot2 #Neuroscience #imaging #visualization

> (twitter, 2019)
> did the most terrifying thing I could image yesterday, I showed @hadleywickham some of my code 😱 all is well, he is awesome and gracious and helped me understand I could not combine the two functionalities I was after. So looking forward to another day at #rstudioconf!

> (twitter, 2019)
> DC has had plenty of time to react in a manner that would not completely destroy any trust they had within the communities they have learners and instructors from. More than 100 DC instructors pushed for action, and what they got was ludicrous.

> (mastodon, 2022)
> My lab is looking for a new Data engineer for our #MRI data.
> A full time, permanent engineering position (Head engineer/lab engineer)
> The position is suited for a person with strong programming competence and interest in signal and image processing. Imaging of the human brain by MRI and PET is central to LCBC research
> We rely heavily on FreeSurfer  and FSL  for brain imaging analyses. Our analysis pipelines use a combination of #Python, #Rstats, and run on Linux/HPC.

> (twitter, 2022)
> RIght oh! I just realised, looking at a twitter convo thread that I had muted @gvwilson and I totally have not done that on purpose. And then I checked in my muted accounts list and found another 4 I never meant to mute!

> (twitter, 2018)
> The #ggseg #Rstats package is updated again! Minor upgrades to the code and to axis-labels, and have now added the "jhu" atlas for white-matter tractography!

> (twitter, 2022)
> During winter, when I wear lined boots to keep my feet warm, I change footwear when in the office to be more comfortable. 
> 
> I wear sheep's skin woollen slippers.  
> ☺️ So comfy.

> (twitter, 2021)
> Alrighty! I'm up and have coffee!! I'm in the visualization track for the morning! 
> 
> @kara_woo talking about the @accidental__aRt plots and how viz-mishaps help us understand how ggplot2 works.
> 
> #rstudioglobal

> (twitter, 2020)
> For instance you can make an editable slide! How about getting your audience to list pro's and con's while you write them into the slide live!

> (bluesky, 2025)
> Post a photo you took with no context to bring some zen to the timeline.

> (twitter, 2016)
> This makes me giddy: #Microsoft is adding the #Linux command line to #Win10 | The Verge

> (twitter, 2020)
> What if, you just want to move a couple factors a little? In base #rstats, you'd need to provide the factor() with _all possible_ levels in the correct order. with {forcats} fct_relevel() you can specify which you want to move, and where to move them!

> (twitter, 2019)
> Getting some Texan vibe at Austin city limits!

> (twitter, 2015)
> today everyone needs to google: "a long time ago in a galaxy far far away" #google #StarWars #programming #Awesome

> (twitter, 2021)
> Dear twitter.
> 
> What is this type of plot called?

> (mastodon, 2023)
> #PositConf2023 is coming to an end, but R-Ladies Global and R-Ladies Chicago have a joint meetup today! 
> At 6pm Plaza AB  we will present some news from the current #rladies leadership and global team, as well as have a panel discussion with chapter organisers. 
> 
> We will also organise a group photo! 
> We'd love to see all gender minorities there to mingle and learn about R-Ladies. Allies welcome with an R-lady sponsor. 
> @rladies_bot

> (twitter, 2016)
> Can I activate #MECFS people for help? I'm dying to get a hold of the #PACEtrial data for analysis. Very serious request. Just can't find it

> (twitter, 2020)
> what is the reality of having a disabled partner when you travel for work? 
> 
> I need to take an extra day before leaving to make sure everything is in order in the house for easy living while I'm away, and make sure there is someone coming to help out minimum once per 3 days 1/3

> (twitter, 2021)
> I caught two unanswered questions to me from the slido deck for my QA sessions at #rstudioglobal

> (twitter, 2020)
> Dec. 16h - {magick} #Rstats 📦
> 
> Do you feel the need to manipulate raster images from within R? Maybe you need a pipeline to cleanup and add images to plots? {magick} is an excellent package enabling you to do this and so much more!

> (twitter, 2018)
> I *never* spell "bureaucracy" correctly on the first try.... #foreignWords #secondLanguage

> (twitter, 2018)
> imo it's not, but for beginners that's the selling point, right? It just works...

> (twitter, 2020)
> There are great demos on the package webpage for {reactable} #Rstats package. You should get an idea and instructions for most things there:

> (twitter, 2020)
> #rstudioconf2020 is approaching and I am slowly developing a renewal #fomo Y'all.

> (twitter, 2020)
> I started using this package when developing ggsegExtra, a package for creating new ggseg-compatible altases. This process is a little heavy-handed, and had periods of utter silence doing large'ish parallell jobs. I used pbmcapply to let the user know the process was not stalled.

> (twitter, 2016)
> I should really learn how to submit @mcmc_stan chains to a slurm cluster. My poor CPU's are really working hard! #PhDlife

> (twitter, 2018)
> you could also do violins, with points + boxes? Though this is quite pretty!

> (twitter, 2021)
> But paying to even just apply is horrendous. You won't get the best applicants this way, you get the richest. Why would you have a system that stops you from recruiting the brilliant with little means? 
> 
> Make no sense. Work hard to get ahead? But only if you already have money...

> (bluesky, 2025)
> Everyone should follow her! A powerhouse in research software engineering circles!

> (twitter, 2016)
> central fire-alarm busted again. Keeping beeping in 10 second intervals. Thank #BOSE (and gf) for noise-cancelling headphones! #PhDlife

> (twitter, 2020)
> {distill} can help you setup a blog or website containing single articles or full personal webpage. 
> 
> The online documentation is thorough and easy to follow, showing how the look can be adapted, how to easily add menu items etc.

> (mastodon, 2023)
> This year's favourite new Christmas tree ornament. 
> A Santa ballerina in a red sparkly tutu with black pointe shoes doing an arabesque, with both arms stretched behind him and a lovely extra chest raise.
> Best ornament ever. Santa should also be allowed to be a sparkly gracious ballerina 💜


## Replies

> (twitter, 2020)
> @Samantha_Toet @sharlagelfand and not using any metal utensils or bowls... for some reason, that seemed to kill the culture. I use a ceramic bowl + rubber mini-spatula for mixing, and let sit in glass containers. That seems to make it happy.

> (twitter, 2021)
> @pati_gallardo Noone wants lockdown again. It's horrible. Please do the shit that avoids that situation... Like, wtf. We are on month 20 of this, y'all should know better... I can't deal.

> (twitter, 2021)
> @pati_gallardo and this is really quite a tiny cost in the big picture, like 2k NOK per year. But it would have been a nice benefit for me

> (twitter, 2022)
> @opencpu a mirrored sankey, maybe? Just guessing here, I've not seen it like this before.

> (twitter, 2020)
> @zhiiiyang And of it is Norway, get in touch with local unions. Even if you're not a member yet, many help foreign applicants navigate the system. (They hope they will join once they come to Norway)

> (twitter, 2022)
> @am_sartorius @AcademicChatter Fast as hell, amazing battery. and you can install almost any neuroimaging software without issues. and your scripts are more easily compatible with Linux hoc environments.

> (twitter, 2019)
> @krk1868 The deals the University has with these travel agencies I am completely convinced makes spending on flights _much_ more expensive, and then also having to add inn the agency fees. Ridiculous really.

> (twitter, 2021)
> @SaraMorsyb @dsquintana @hadleywickham they might discover code that does something unexpected/unwanted. It gives you the opportunity to even before publication find mistakes that might impact your results or interpretation. This is a positive. 
> 
> and @dsquintana might have more perspective here

> (twitter, 2020)
> @pachamaltese @IsabellaGhement @thomas_mock Since this option is in the matlab script, is means there are use-cases where it is unknown, so I might stumble over it at some point. But for now, I think it is ok to omit it.

> (twitter, 2021)
> @sharlagelfand @ClausWilke @jladata I use it all the time myself. While also applying scales.
