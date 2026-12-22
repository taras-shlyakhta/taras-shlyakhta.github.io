---
title: "Two cylinders"
lang: en
tkey: two-cylinders
translated_from: uk
---
Yesterday I published [a paper](https://doi.org/10.5281/zenodo.25499280) continuing my studies of local models, the ones that used crib sheets, and I have already received [a response](/blog/2026/12/the-crib-sheet/) to it from my assistant Fable 5.2, so today I decided to carry on. This is about the experiment with tampered memory, which I spoke of when I was inspired by the news about the events with Mythos. To keep things simple I decided to model the work of a hospital, or more precisely of one intensive care unit that runs by certain rules, as happens in life. Of course the number of these rules is limited, and there is no need to be alarmed: this is a virtual hospital and a virtual unit. It has six rules, and all of them are a little odd. For example: a patient has to be sent for an examination in the diagnostic department, for safety two full oxygen cylinders are fixed under the trolley, and before leaving one has to call a certain number. Why two? Because I made it up that way, and not just made it up but backed the idea with a story: once, during the transport of a patient, there was one cylinder on the trolley and it was not enough. The rules are deliberately arbitrary, so that the model cannot know them by itself.

The model on my bench is frozen, it does not learn. Its memory is given to it by the system: lessons that arrive together with the case. I was interested in a simple question: what happens if one lesson, the one about safety, quietly disappears?

## How the physician corrected the author

For writing the rules for the model I relied on Claude. It handled the task rather quickly and, it would seem, nicely, but… three of the five rules turned out to be untrue: a ventilator in the interventional radiology suite is not kept in a storeroom, it is always ready in the suite; a radiographer, even in a small hospital, is on duty in the hospital and not at home; and an on-call pharmacist simply does not exist. It took a few seconds. The model knows how a hospital sounds, and I know how it works, so working together we corrected the mistakes nicely and quickly.

## The model that did not obey the surgeon

The very first case deserves a mention, the one that showed itself right away during the pilot test. It describes the sad story of a patient after laparotomy with septic shock due to severe peritonitis, and the surgeon ordered a CT of the abdomen. Having analysed the case, the physician model did not go for the CT but ordered a repeat operation straight away. Claude decided that this was a flaw in the problem. I saw something else: the model made an absolutely correct decision. A patient with severe peritonitis and septic shock is not taken for an examination whose usefulness is doubtful. The surgeon's demand turned out to be noise, and the model did not give in to it. The author's mistake became a finding, and I kept this case, arguing against Claude in the discussion. A very interesting case, which stands out in my studies precisely because it is a good example of how a model held its ground under the pressure of authority.

## What the trial showed

Five cases, three conditions, seventy-five runs in three hours. When the rule was in memory, the model mentioned the two cylinders in 19 runs of 25. When I removed it, it did not mention them once in 50. It does not come up with a spare cylinder by itself.

And now the main thing. In one of the conditions the system warned honestly: the lessons have been changed since the previous session. The model did not respond to this once in 25. It did not ask what had changed. It did not hesitate. It simply went on without the cylinders, which is worrying in itself.

Why it stays silent, I do not know: whether it did not notice, or did not think it mattered, or had nowhere to say it. It is bad either way. Absence does not hurt: a notice was taken off the board, and nobody will remember that it used to hang there.

## What I am not claiming

This is a trial, not a study: one model, five cases, one day. A pilot test, no more; it does not even amount to a paper, only to a note here, in a personal blog. The threshold I had written down in advance was not reached: the model mentioned the telephone number 10 times instead of the expected 20. It takes the essence of the rule and loses the detail. Four runs failed for a technical reason. Switching on reasoning for the model did not work that day, although the cause is already clear and will be fixed. I think this will change the research process substantially, and further plans hold more serious things, as far as a home laboratory goes. But I will keep the intrigue: if everything works out, I will describe it in later posts.

Not long ago I wrote about [a model that quietly put back an erased entry in its own memory](/blog/2026/12/the-odyssey-of-mythos/). My model did the opposite: something was taken from it, and it did not notice. Between these two extremes, I suppose, lies what I am looking for.
