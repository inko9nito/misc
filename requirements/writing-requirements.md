# How to write requirements

Requirements say what people are trying to get done, and how we'd know we helped. They don't describe the product. The order is always the same:
agree on the requirements, design, try it with a real person, then build.

These rules are for any project. The examples all come from one: FlipSync, an app that puts a kid's Spotify music on the Flip, their music player. In
them, a parent is getting an album onto the Flip.

## Find the jobs

1. **Start with what people are trying to get done.** That's a job. It was there before the product, and it would still be there without it.
   - Not a job: "Sync an album."
   - A job: "Get the kid the music they asked for." ([NN/g][nng3])
2. **Name one main job, and say when it's finished.** It's often later than it seems.
   - It isn't finished when the sync ends. It's finished when the kid is listening to the album. (Our own rule)
3. **Look at the moment, not only the person.** The same person needs different things at different times.
   - A parent getting ready for a trip and a parent whose kid is asking right now have different jobs. ([Intercom][ic])
4. **Say what people do today, and what could stop them from changing.** They might be used to it, or worried about something.
   - Today, they play the album on the Flip and add it by hand in the player's own app. They might worry about replacing something the kid loves.
     ([Intercom][ic2])
5. **Say what we know and what we're guessing.** If it didn't come from the person whose job it is, it's a guess until we ask them.
   ([GOV.UK][gov1])

## Write each job

6. **Use one sentence: "When…, I want…, so…".** It gives the moment, what they want, and why it matters. If the "so" is hard to write, it may not be a
   real job.
   - "When my kid asks for an album, I want them to have it soon, so they don't lose interest." ([Intercom][ic], [GOV.UK][gov2])
7. **Leave the solution out.** Don't name features, screens, buttons or apps. If there's only one way to do what the sentence says, it's describing a
   solution.
   - Has a solution in it: "I want to add the album to a list and sync it."
   - Doesn't: "I want them to have it soon." ([NN/g][nng1], [SVPG][svpg])
8. **Say how we'd know it worked.** Write something we could watch happen, and how it should feel.
   - It works when the kid can play the album within ten minutes of asking. It feels effortless. ([NN/g][nng3], [GOV.UK][gov2])
9. **Follow the job from start to finish.** Ask what happens before it, after it, and when it goes wrong. That's where jobs get missed.
   - What if the album is the wrong version? What if the kid doesn't like it? (Our own rule)

## Decide what matters

10. **A must-have is something the main job can't be done without.** Everything else is important or can wait. Then put them in order.
    ([SVPG][svpg])
11. **Keep every requested feature next to the job it does.** A feature without a job gets questioned, never dropped quietly. A job without a
    feature shows us what's missing. (Our own rule)
12. **Keep it short.** If two jobs happen at the same moment for the same reason, they're one job. ([SVPG][svpg])

## What the list contains

1. The main job, and when it's finished.
2. What people do today.
3. Each person's jobs, in order, with how we'd know each one worked.
4. The requested features, each next to its job.
5. What we're leaving out, and why.
6. What we can't change, such as another company's rules.
7. What we're guessing, and what we need to ask.

[svpg]: https://www.svpg.com/assets/Files/goodprd.pdf
[nng1]: https://www.nngroup.com/articles/user-need-statements/
[nng3]: https://www.nngroup.com/articles/personas-jobs-be-done/
[gov1]: https://www.gov.uk/service-manual/user-research/start-by-learning-user-needs
[gov2]: https://www.gov.uk/service-manual/agile-delivery/writing-user-stories
[ic]: https://www.intercom.com/blog/accidentally-invented-job-stories/
[ic2]: https://www.intercom.com/blog/using-job-stories-design-features-ui-ux/
