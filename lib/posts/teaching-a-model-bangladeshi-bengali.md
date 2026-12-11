---
title: "Teaching a voice model Bangladeshi Bengali: what the numbers missed"
date: "2026-12-12"
summary: "I fine-tuned an open text-to-speech model to speak Bengali the way people in Bangladesh do. The error rate dropped 8 times. My ear still caught a word it got wrong. Here is what I learned about data, metrics and a GPU that kept crashing."
tags: ["Machine Learning", "Model Training", "Voice AI", "Bengali", "Evaluation"]
---

I wanted a voice agent that speaks Bengali the way people in Bangladesh speak it. Not the West Bengal accent you hear in most open Bengali voices. The Bangladeshi one.

So I fine-tuned a text-to-speech model at home, on one 16 GB gaming GPU. This is the short version of how it went: what worked, what broke, and the one word that no metric could see.

## The setup

I started from **F5-TTS**, an open speech model, using its public weights as the starting point. I added the Bengali characters to its vocabulary and checked that every character in my data could be represented. Zero missing.

The data was the first problem. Most free Bengali speech data is Indian Bengali. My first training set was 23 hours of audio, and only **12.7%** of it was Bangladeshi. The rest came from an Indian Bengali studio dataset. I knew this was a risk, but I wanted the model to learn to speak clearly first and fix the accent later.

## The GPU kept crashing

Training on a home PC sounded simple. It wasn't.

The machine hard-reset about 20 times in three weeks, almost always during training. No warning, no error from the GPU. Temperatures were 20 to 40 °C below their limits. I ran a memory test for about 14 hours with zero errors. I ruled out heat, RAM settings, the SSD and the data loader, one by one.

I never proved the root cause. My best guess is the power supply, but that is a guess from the pattern, not a measurement. Later the crashes stopped on their own for weeks, and I still can't say why.

What I *could* do was make crashes cheap:

- Save a checkpoint every 50 updates, about 2.5 minutes of work.
- Run training as a system service with a supervisor that resumes from the last checkpoint at boot.

After that, a crash cost **49 seconds** from reset to training again, with nobody touching the machine. That changed everything. I stopped fighting the hardware and let the model train.

## The loss told me nothing

During training I watched the loss. Over 7,500 updates it moved from 0.563 to 0.548. That looks like nothing is happening.

For this kind of model, that's normal. The loss flattens long before the voice gets good. So I needed a real test.

## Building a test I could trust

I wrote a small evaluation harness:

- **30 sentences the model never saw** in training. I checked that none of them overlapped with the training text.
- **Character error rate (CER):** generate the audio, transcribe it with Whisper large-v3, and compare it with the original sentence. Lower is better.
- **Speaker similarity:** how close the generated voice sounds to a real Bangladeshi speaker.

Then I ran the same transcription on **real human recordings**. They scored 0.36 and 0.26, not zero. Whisper itself is weak at Bengali. Without that check, I would have had no idea what a "good" number looks like.

## The bug that the loss hid

The first results made no sense. The untrained model scored a CER of 1.41. The trained model scored 0.97. Better, but barely.

Then I tested the raw training weights instead of the default copy. **CER 0.18.** That's an 8 times improvement, and better than the human-recording baseline.

The default copy was an averaged version of the weights (called EMA). Its settings came from pretraining, where it averages over about 100,000 steps. I had trained for 11,250. So it had only moved about 7% away from where it started. Two of my test scripts were loading that copy by default. If I had exported it, I would have shipped a model that barely learned anything.

The training loss could never have shown me this. Only a separate test could.

## The word my ear caught

The numbers said the model was good. So I listened.

The accent was fine. But the word **ছোট** ("small") came out as "chot". Bangladeshi speakers say "choto", with a vowel at the end.

I checked the data. ছোট appeared 85 times in the training set, and only **once** in the Bangladeshi audio. The model had learned the Indian way to say it.

And CER could not see this. Whisper writes ছোট correctly for both pronunciations. The metric was blind to the exact thing I cared about.

## Stage 2: only Bangladeshi audio

So I trained a second stage on Bangladeshi audio only. I found more data in a public Bangladeshi Bengali dataset (OpenSLR 53, CC BY-SA 4.0).

Then my own filter got in the way. I had a rule to drop clips with too much silence. It kept only 686 of 1,891 clips from my best source. The median clip in that source had more silence than my cap allowed. So the filter was throwing away good audio. I recalibrated it, and the usable data grew from **8.3 hours to 25 hours** (24,220 clips).

Stage 2 ran for 8 epochs and finished in 3.5 hours. The machine crashed 5 times during it, and the supervisor resumed it every time.

Results on the same held-out test:

| | Stage 1 | Stage 2 |
|---|---|---|
| Character error rate | 0.180 | **0.164** |
| Error rate on a vowel-ending test set | 0.094 | **0.078** |
| Speaker similarity | 0.742 | **0.759** |

Better on every number. Then I listened again. ছোট still said "chot".

## What I'm trying next

More audio didn't fix it. The model reads characters, and in written Bengali the final vowel in ছোট isn't spelled out. So the model has to guess.

The next path is to give the model sounds instead of letters. I've started a second track on a smaller open model that reads phonemes, with a rule-based step that turns ছোট into ছোটো before the model ever sees it. That model also has a licence I could use commercially one day. The F5-TTS base weights are research-only, so this first model is a research project, not a product.

## What I'd tell anyone fine-tuning a model

- **Build the test before you trust the loss.** A held-out set, a metric, and a check that the two don't overlap.
- **Measure the metric's floor.** Run it on real data. If real humans score 0.36, a 0.36 isn't a failure.
- **Know which weights you're testing.** Raw or averaged. Check the default.
- **Read your filters' output, not just their code.** Mine threw away two thirds of my best data.
- **Make failure cheap.** Frequent checkpoints and auto-resume beat a perfect machine.
- **Listen.** A metric only sees what it was built to see. Ears are still part of the test.

The model works. It speaks clear Bengali with a Bangladeshi voice. It just doesn't say "small" right yet. I'll write the next part when it does.
