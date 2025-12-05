Now that all the dialogues in the transcript matched my audio, I was more than halfway through.

I was curious to see how the classification would turn out to be, so I prompted the model with a short chapter like "**11. Monoco's Station**", so that the output was quickly available and short enough to read. And surprisingly, the outcome was what I was expecting! All the lines were properly evaluated, none was missing, there were no data quality issues like the sum of all emotions not being 1.0, the model classifying emotions I didn't ask it to... Pretty good! Now, let's see a longer chapter like the first one, "**0. The Gommage**". It was about 25 minutes of dialogues, compared to Monoco's Station 4 minutes.

And... the prompting failed. Or, better said, it did not complete due to the response exceeding the maximum amount of tokens for `gpt4-audio`, which are 16k.

So I tried shorter chapters, like "**4. Flying Waters**" which is about 12 minutes. And it did complete. However, the results were very low quality: most of the lines were classified as 0.5 emotion A and 0.5 emotion B, which to me looked like a clear indication of **attention diluition** due to the model having a very big amount of information to process.

Since shorter chapters tended to be classified correctely and longer chapters tended to either fail or be low quality estimates, I came up with the solution of **splitting** longer chapters in chunks of 3-5 minutes. I thought it was still important to preserve dialogue context, meaning I couldn't simply split the dialogue mid-sentence.

# 1. Splitting both audio and transcript
So, just to be clear, for each chapter longer than 5 minutes I need to
1. find a timestamp that would not cut a dialogue in two chunks that wouldn't make sense separately
2. find the related line index in my transcript
3. create a rule that associates a timestamp with that line index
4. repeat until I have split a long audio into chunks of 3-5 minutes each

This was definetely easier and quicker than the previous processing step, the editing part. I tackled it the same way, by creating a [JSON ruleset](https://github.com/DavMrc/ClairObscurSentimentAnalysis/blob/main/data/0_data_manip_cfg/split_rules.json) that would indicate where to split the transcript and where to split the audio. Then the [splitter.py](https://github.com/DavMrc/ClairObscurSentimentAnalysis/blob/main/splitter.py) module would read it and perform these actions. Every split was saved separately with an incremental suffix to indicate which part of the original it was.

Moreover, when splitting I would also **convert WAV files to MP3** since `gpt4-audio` performs better with MP3 and also the format, being compressed, saves a lot of tokens.

# 2. Prompting with a split
I prompted the model with the first split of "**Flying Waters**" and compared it to the relevant first lines of the previous, full prompt. Needless to say, the result was *exactely* what I expected: a better, more coherent and less "lazy" evaluation for each line.

And, for some reason, cheaper: based on OpenAI cost breakdown, the **completition tokens** of the full chapter of "**Flying Waters**" were about 8000 tokens, whereas the first split was around 2200. I decided to split that chapter in 3 splits, so if every split costed equal tokens, I would have saved around 2000 tokens. But I never did that test, mostly because I was still testing and did not care about costs at that point.