---
title: "How prompt caching cuts LLM costs, and why it silently misses"
subtitle: "What providers store between calls, four experiments on the Claude API, and where caching pays off"
description: "What prompt caching actually stores (the attention keys and values for your prompt's prefix), four small experiments on the Claude API that show when it hits and when it silently misses, and where it pays off in real systems."
tags: [ai, llm]
---
Every time you call an LLM, the provider recomputes the model's internal state for
your whole prompt, even a 4,700-token system prompt it processed a few seconds ago.
Prompt caching stores that state and reuses it. In my experiments, reading a prompt
from cache cut its input cost by **90%**, and the whole call cost **65%** less.

Getting those hits was the hard part. Turning caching on is one line, but in one of my
experiments a new question on an identical, just-cached system prompt read **zero**
tokens from cache, with no error. This post explains what is actually cached, then
walks through four small experiments (11 API calls, $0.0053 in total) that show when it
works and when it silently doesn't.

<figure markdown="0"><div class=""><svg viewBox="0 0 640 230" role="img" aria-label="Request 1 processes and saves a 4,678-token system prompt; request 2 with a different question reads it from cache and sends only the question fresh">
<text x="0" y="18" class="b">Request 1: nothing saved yet</text>
<rect class="w" x="0" y="30" width="500" height="44"/><text class="on" x="14" y="57">System prompt (on-call runbook) · 4,678 tokens</text>
<rect class="u" x="506" y="30" width="134" height="44"/><text class="od" x="573" y="57" text-anchor="middle">Question 1</text>
<polygon class="bp" points="494,21 506,21 500,30"/>
<text x="0" y="96" class="m">Prefill runs on every token; K and V up to ▼ are saved (billed 1.25×).</text>
<text x="0" y="136" class="b">Request 2, seconds later: same opening, new question</text>
<rect class="r" x="0" y="148" width="500" height="44"/><text class="on" x="14" y="175">Same 4,678 tokens, read from cache</text>
<rect class="u" x="506" y="148" width="134" height="44"/><text class="od" x="573" y="175" text-anchor="middle">Question 2</text>
<polygon class="bp" points="494,139 506,139 500,148"/>
<text x="0" y="214" class="m">Only the 27-token question is new. Stored K and V load at 0.1×.</text>
</svg></div><ul class="key"><li><i class="r"></i>read from cache (0.1×)</li><li><i class="w"></i>written to cache (1.25×)</li><li><i class="u"></i>sent fresh (1×)</li></ul><figcaption>The pattern this post builds up to: an explicit marker ▼ at the end of the part that stays the same.</figcaption></figure>

## What actually gets cached

A transformer processes your prompt in a step called **prefill**. Every token passes
through every layer of the model. In each layer's attention step, the model computes
two vectors of numbers (activations) for that token: a **key (K)** and a **value (V)**.
Every later token, including each token of the answer, looks back at those keys and
values to decide what to pay attention to. One key and one value per token, per layer:
that collection is the **KV cache**.

Normally the KV cache is thrown away when the response ends. **Prompt caching keeps the
K and V tensors for a prefix of your prompt in the provider's memory for a few
minutes.** A later request that starts with the same tokens loads them and runs prefill
only on the new tokens. The answer is unchanged, because the model would have computed
exactly the same numbers again.

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 760 266" role="img" aria-label="The KV cache: a key and a value vector per token per layer. The prefix's K and V are loaded from cache; only the new tokens are computed">
<text x="110" y="18" class="b">Prompt tokens →</text>
<text x="130" y="48" text-anchor="middle" class="m">t1</text><rect class="r" x="110" y="58" width="40" height="30"/><text x="130" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="110" y="94" width="40" height="30"/><text x="130" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="110" y="130" width="40" height="30"/><text x="130" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="110" y="166" width="40" height="30"/><text x="130" y="186" text-anchor="middle" class="on sm">K V</text><text x="174" y="48" text-anchor="middle" class="m">t2</text><rect class="r" x="154" y="58" width="40" height="30"/><text x="174" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="154" y="94" width="40" height="30"/><text x="174" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="154" y="130" width="40" height="30"/><text x="174" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="154" y="166" width="40" height="30"/><text x="174" y="186" text-anchor="middle" class="on sm">K V</text><text x="218" y="48" text-anchor="middle" class="m">t3</text><rect class="r" x="198" y="58" width="40" height="30"/><text x="218" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="198" y="94" width="40" height="30"/><text x="218" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="198" y="130" width="40" height="30"/><text x="218" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="198" y="166" width="40" height="30"/><text x="218" y="186" text-anchor="middle" class="on sm">K V</text><text x="262" y="48" text-anchor="middle" class="m">t4</text><rect class="r" x="242" y="58" width="40" height="30"/><text x="262" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="242" y="94" width="40" height="30"/><text x="262" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="242" y="130" width="40" height="30"/><text x="262" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="242" y="166" width="40" height="30"/><text x="262" y="186" text-anchor="middle" class="on sm">K V</text><text x="306" y="48" text-anchor="middle" class="m">t5</text><rect class="r" x="286" y="58" width="40" height="30"/><text x="306" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="286" y="94" width="40" height="30"/><text x="306" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="286" y="130" width="40" height="30"/><text x="306" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="286" y="166" width="40" height="30"/><text x="306" y="186" text-anchor="middle" class="on sm">K V</text><text x="350" y="48" text-anchor="middle" class="m">t6</text><rect class="r" x="330" y="58" width="40" height="30"/><text x="350" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="330" y="94" width="40" height="30"/><text x="350" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="330" y="130" width="40" height="30"/><text x="350" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="330" y="166" width="40" height="30"/><text x="350" y="186" text-anchor="middle" class="on sm">K V</text><text x="394" y="48" text-anchor="middle" class="m">t7</text><rect class="r" x="374" y="58" width="40" height="30"/><text x="394" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="374" y="94" width="40" height="30"/><text x="394" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="374" y="130" width="40" height="30"/><text x="394" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="374" y="166" width="40" height="30"/><text x="394" y="186" text-anchor="middle" class="on sm">K V</text><text x="438" y="48" text-anchor="middle" class="m">t8</text><rect class="r" x="418" y="58" width="40" height="30"/><text x="438" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="418" y="94" width="40" height="30"/><text x="438" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="418" y="130" width="40" height="30"/><text x="438" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="418" y="166" width="40" height="30"/><text x="438" y="186" text-anchor="middle" class="on sm">K V</text><text x="482" y="48" text-anchor="middle" class="m">t9</text><rect class="r" x="462" y="58" width="40" height="30"/><text x="482" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="462" y="94" width="40" height="30"/><text x="482" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="462" y="130" width="40" height="30"/><text x="482" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="462" y="166" width="40" height="30"/><text x="482" y="186" text-anchor="middle" class="on sm">K V</text><text x="526" y="48" text-anchor="middle" class="m">t10</text><rect class="r" x="506" y="58" width="40" height="30"/><text x="526" y="78" text-anchor="middle" class="on sm">K V</text><rect class="r" x="506" y="94" width="40" height="30"/><text x="526" y="114" text-anchor="middle" class="on sm">K V</text><rect class="r" x="506" y="130" width="40" height="30"/><text x="526" y="150" text-anchor="middle" class="on sm">K V</text><rect class="r" x="506" y="166" width="40" height="30"/><text x="526" y="186" text-anchor="middle" class="on sm">K V</text><text x="586" y="48" text-anchor="middle" class="m">q1</text><rect class="u" x="566" y="58" width="40" height="30"/><text x="586" y="78" text-anchor="middle" class="od sm">K V</text><rect class="u" x="566" y="94" width="40" height="30"/><text x="586" y="114" text-anchor="middle" class="od sm">K V</text><rect class="u" x="566" y="130" width="40" height="30"/><text x="586" y="150" text-anchor="middle" class="od sm">K V</text><rect class="u" x="566" y="166" width="40" height="30"/><text x="586" y="186" text-anchor="middle" class="od sm">K V</text><text x="630" y="48" text-anchor="middle" class="m">q2</text><rect class="u" x="610" y="58" width="40" height="30"/><text x="630" y="78" text-anchor="middle" class="od sm">K V</text><rect class="u" x="610" y="94" width="40" height="30"/><text x="630" y="114" text-anchor="middle" class="od sm">K V</text><rect class="u" x="610" y="130" width="40" height="30"/><text x="630" y="150" text-anchor="middle" class="od sm">K V</text><rect class="u" x="610" y="166" width="40" height="30"/><text x="630" y="186" text-anchor="middle" class="od sm">K V</text><text x="674" y="48" text-anchor="middle" class="m">q3</text><rect class="u" x="654" y="58" width="40" height="30"/><text x="674" y="78" text-anchor="middle" class="od sm">K V</text><rect class="u" x="654" y="94" width="40" height="30"/><text x="674" y="114" text-anchor="middle" class="od sm">K V</text><rect class="u" x="654" y="130" width="40" height="30"/><text x="674" y="150" text-anchor="middle" class="od sm">K V</text><rect class="u" x="654" y="166" width="40" height="30"/><text x="674" y="186" text-anchor="middle" class="od sm">K V</text><text x="0" y="78" class="b">layer 1</text><text x="0" y="114" class="b">layer 2</text><text x="0" y="150" class="b">layer 3</text><text x="0" y="186" class="b">layer N</text>
<path d="M110 206 L110 214 L546 214 L546 206" class="br-r"/>
<text x="328" y="234" text-anchor="middle" class="tr">prefix: K and V loaded from cache, not recomputed</text>
<path d="M566 206 L566 214 L694 214 L694 206" class="br-m"/>
<text x="694" y="256" text-anchor="end" class="b">new tokens: computed now</text>
</svg></div><ul class="key"><li><i class="r"></i>stored key and value vectors (reused)</li><li><i class="u"></i>computed in this request</li></ul><figcaption>Every cell is two vectors of numbers. The new tokens (and later the answer) attend back to all the stored K and V in every layer, exactly as if the prefix had just been computed.</figcaption></figure>

**Why it has to be an exact prefix.** Attention is causal: a token's K and V depend on
that token and every token before it, never on tokens after it. So the stored numbers
for token 500 are valid only if tokens 1 to 500 are identical. Change token 3, and the K
and V of every later token change too. Experiment 2 below shows this happening.

**How big it is.** Anthropic doesn't publish Claude's architecture, so here is an open
model for scale. Llama 3 70B has 80 layers and stores 8 key-value heads of 128 numbers
per layer: 2 × 80 × 8 × 128 = 163,840 numbers per token, about 320 KB at 16-bit
precision. My 4,700-token runbook would need about 1.5 GB of KV cache on a model that
size. That explains the pricing. Keeping it costs memory, so entries are short-lived
and writing costs a bit extra. Loading stored numbers is far cheaper than recomputing
them through every layer, so reading costs a tenth.

According to Anthropic's docs, your prompt text isn't stored: the KV representations
and a cryptographic hash of the prefix are held in memory and deleted after the entry
expires.

Turning it on takes one line:

```python
client.messages.create(
    model="claude-haiku-5-5",
    max_tokens=400,
    cache_control={"type": "ephemeral"},   # automatic caching
    system=LONG_RUNBOOK,
    messages=[{"role": "user", "content": question}],
)
```

## Three rules from the docs

Every result below follows from these
([Claude prompt caching docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)):

1. **It's a prefix match, in a fixed order:** tools → system prompt → messages. A hit
   needs every token from the very start up to a marker to be identical.
2. **Saving only happens at a marker** (a "breakpoint", set with `cache_control`). One
   request saves one entry per marker, keyed by a hash of everything up to that point.
   Nothing is saved anywhere else.
3. **Lookups only find what an earlier request saved.** The API checks for an entry at
   the request's marker, then steps back block by block (up to 20). It's looking for a
   place where a *previous request put a marker*, not for text that happens to match.

Plus the practical details: entries live **5 minutes**, and each hit restarts the clock
for free. Haiku 5.5 won't cache anything under **512 tokens**, and it doesn't raise an
error about it. Writing costs 1.25× the normal input price; reading costs 0.1×.

## The setup

A small Python script against the raw Claude API (`claude-haiku-5-5`, no framework).
The system prompt was a realistic 4,683-token runbook for on-call engineers: eight
services, seven checks each. The first question was *"An alert fires daily at 02:00 UTC
on checkout-api. What do I check first?"* The code and the raw output of every run are
in [08_prompt_caching.py](https://github.com/akashs-india/ai-engineering/tree/main/exercises/E01-chat-cli/steps/08_prompt_caching.py).

**Caveat up front:** one model, one day, eleven calls. The numbers illustrate the
mechanics; they are not a benchmark.

## Experiment 1: the same prompt, twice

I sent the identical request twice without caching, then twice with it.

<figure markdown="0"><div class="bars"><div class="row"><span>A1 · no caching</span><div class="track"><span class="u" style="width:61.6%"></span><span class="o" style="width:19.0%"></span></div><b>$0.000616</b></div><div class="row"><span>B1 · first cached</span><div class="track"><span class="w" style="width:77.0%"></span><span class="o" style="width:23.0%"></span></div><b>$0.000765</b></div><div class="row"><span>B2 · cache read</span><div class="track"><span class="r" style="width:6.3%"></span><span class="o" style="width:21.8%"></span></div><b>$0.000214</b></div></div><ul class="key"><li><i class="u"></i>input at full price</li><li><i class="w"></i>input written to cache</li><li><i class="r"></i>input read from cache</li><li><i class="o"></i>output (never discounted)</li></ul><figcaption>Cost per call, measured. The first cached call costs more than no caching at all (the 1.25× write); the second costs about a third. The premium is earned back on the first reuse.</figcaption></figure>

Without `cache_control`, the response had no cache fields at all. With it, call 1 wrote
4,707 tokens and call 2 read 4,707. Input cost fell from $0.000471 to $0.000048:
**exactly 90% less**, matching the 0.1× read price.

What surprised me was **where the money went next**. Once the input was cached, output
made up about **78% of the bill**. Caching shrinks the input side so much that output
becomes the real cost. After caching, the next saving is shorter answers, not more
caching.

Speed didn't change in any way I could see: about 1.1 s to the first token either way.
Prefill for 4,700 tokens takes only about 30 ms (I measured prefill at roughly 150k
tokens/s in an earlier step); most of the wait was the model *thinking*, which caching
doesn't touch. The latency win shows up with prompts of tens or hundreds of thousands
of tokens.

## Experiment 2: change one line at the top

The runbook started with a version line, `Runbook version: 3f9a…`. I changed only that
line and sent the same question again.

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 900 176" role="img" aria-label="Changing the first line of the system prompt makes the whole 4,702-token prompt miss and be rewritten">
<text x="0" y="28" class="b">Before (B2)</text>
<rect class="r" x="150" y="6" width="90" height="34"/><text class="on" x="195" y="28" text-anchor="middle">v 3f9a</text>
<rect class="r" x="244" y="6" width="560" height="34"/><text class="on" x="258" y="28">rest of the runbook (identical)</text>
<rect class="r" x="808" y="6" width="92" height="34"/><text class="on" x="854" y="28" text-anchor="middle">question</text>
<text x="0" y="92" class="b">After (C1)</text>
<rect class="w hl" x="150" y="70" width="90" height="34"/><text class="on" x="195" y="92" text-anchor="middle">changed</text>
<rect class="w" x="244" y="70" width="560" height="34"/><text class="on" x="258" y="92">rest of the runbook (identical text, different prefix)</text>
<rect class="w" x="808" y="70" width="92" height="34"/><text class="on" x="854" y="92" text-anchor="middle">question</text>
<path d="M195 112 L195 140" class="ln"/>
<text x="195" y="160" text-anchor="middle" class="b">one line changed here…</text>
<text x="540" y="160" text-anchor="middle" class="tw">…so everything after it misses: 0 read, 4,702 rewritten</text>
</svg></div><figcaption>A version stamp, a timestamp, a user's name or a request ID near the top of a prompt has the same effect: no cache hit, ever.</figcaption></figure>

A complete miss. The other 99.9% of the prompt was byte-for-byte the same, but the K
and V of every token after the change were different, so nothing matched. This is why
the order **stable first, changing last** matters so much.

(I put a random stamp first on purpose, so that rerunning the script within 5 minutes
wouldn't read the last run's cache. The trick that keeps an experiment clean is exactly
the mistake that ruins caching in production.)

## Experiment 3: the surprise

Same 4,683-token system prompt that the previous request had just cached, automatic
caching on, but a *different* question: *"payments-worker latency doubled after lunch.
Where do I start?"*

**Guess first.** The system prompt was saved seconds ago. How many tokens will be read
from cache?
{: .note }

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 900 372" role="img" aria-label="Automatic caching saved an entry at the end of question 1 only, so a new question finds nothing; an explicit marker on the system prompt saves an entry there, and a new question reads it">
<text x="0" y="20" class="b">Automatic caching: the marker goes on the last block</text>
<text x="0" y="64" class="b">B1</text>
<rect class="w" x="60" y="40" width="560" height="36"/><text class="on" x="74" y="64">System prompt</text>
<rect class="w" x="624" y="40" width="130" height="36"/><text class="on" x="689" y="64" text-anchor="middle">Question 1</text>
<polygon class="bp" points="748,30 760,30 754,39"/><text x="770" y="64" class="m">entry saved here</text>
<text x="0" y="130" class="b">D1</text>
<rect class="w" x="60" y="106" width="560" height="36"/><text class="on" x="74" y="130">System prompt (same as above)</text>
<rect class="w" x="624" y="106" width="130" height="36"/><text class="on" x="689" y="130" text-anchor="middle">Question 2</text>
<polygon class="bp" points="748,96 760,96 754,105"/><circle class="gh" cx="622" cy="124" r="13"/>
<text x="622" y="168" text-anchor="middle" class="tw">nothing was ever saved at "system prompt only": read 0, write 4,699</text>
<line x1="0" y1="196" x2="900" y2="196" class="ax"/>
<text x="0" y="226" class="b">Explicit marker on the system prompt</text>
<text x="0" y="270" class="b">F1</text>
<rect class="w" x="60" y="246" width="560" height="36"/><text class="on" x="74" y="270">System prompt</text>
<polygon class="bp" points="614,236 626,236 620,245"/><rect class="u" x="624" y="246" width="130" height="36"/><text class="od" x="689" y="270" text-anchor="middle">Question 1</text>
<text x="770" y="270" class="m">35 fresh</text>
<text x="0" y="336" class="b">F2</text>
<rect class="r" x="60" y="312" width="560" height="36"/><text class="on" x="74" y="336">System prompt, read from cache: 4,678 tokens</text>
<polygon class="bp" points="614,302 626,302 620,311"/><rect class="u" x="624" y="312" width="130" height="36"/><text class="od" x="689" y="336" text-anchor="middle">Question 2</text>
<text x="770" y="336" class="m">27 fresh</text>
</svg></div><ul class="key"><li><i class="r"></i>read from cache (0.1×)</li><li><i class="w"></i>written to cache (1.25×)</li><li><i class="u"></i>sent fresh (1×)</li></ul><figcaption>With automatic caching, B1's only entry sits at the end of “system + question 1”. A different question never produces that hash, and the step-back lookup finds nothing at the end of the system prompt because no request ever put a marker there.</figcaption></figure>

Zero. A complete miss: 4,699 tokens written again. Then I moved the marker by hand onto
the system prompt, and a different question read all 4,678 system-prompt tokens from
cache. Only the question (27 tokens) was sent fresh.

This was the most useful finding of the day. **Automatic caching helps within one
conversation. It does not help separate questions that share a system prompt.** If your
app answers lots of independent questions on the same instructions (a support bot, a
classifier, an extraction pipeline), put an explicit marker on **the last block that
stays the same**:

```python
system=[{
    "type": "text",
    "text": LONG_RUNBOOK,
    "cache_control": {"type": "ephemeral"},   # marker on the stable part
}],
messages=[{"role": "user", "content": question}],   # changes every time
```

## Experiment 4: a three-turn conversation

Now the case automatic caching was built for: a growing chat, where every turn resends
the whole history.

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 900 214" role="img" aria-label="In a three-turn chat each turn reads everything the previous turn saved and writes only the new reply and question">
<text x="0" y="36" class="b">Turn 1</text>
<rect class="r" x="80" y="14" width="600" height="34"/><text class="on" x="94" y="36">system + Q1 · 4,707 read</text>
<text x="692" y="36" class="m">read experiment 1's entry</text>
<text x="0" y="102" class="b">Turn 2</text>
<rect class="r" x="80" y="80" width="600" height="34"/><text class="on" x="94" y="102">system + Q1 · 4,707 read</text>
<rect class="w" x="684" y="80" width="53" height="34"/><text x="745" y="102" class="tw">+414 written</text>
<text x="0" y="168" class="b">Turn 3</text>
<rect class="r" x="80" y="146" width="657" height="34"/><text class="on" x="94" y="168">system + Q1 + answer 1 + Q2 · 5,121 read</text>
<rect class="w" x="741" y="146" width="47" height="34"/><text x="796" y="168" class="tw">+372</text>
<text x="80" y="206" class="m">4,707 + 414 = 5,121: each turn reads exactly what the previous turn saved.</text>
</svg></div><figcaption>Bars drawn to scale. The cached part grows with the conversation; the fresh part is only the latest reply plus the new question.</figcaption></figure>

The chain held. Each turn read the previous turn's prefix and wrote only the new reply
plus the next question. One bonus: turn 1 was byte-for-byte identical to experiment 1's
request, so it *read experiment 1's entry*. A cache isn't tied to one chat or session;
any request with the same prefix, in the same workspace, can use it.

## What I learned

1. **Caching fails silently, so check the usage fields.** Total prompt =
   `input_tokens` + `cache_creation_input_tokens` + `cache_read_input_tokens`, and
   `input_tokens` only counts what comes *after* the last marker. Track
   **cache hit rate = cache read ÷ total prompt tokens**.
2. **Order the prompt from stable to volatile:** tools, instructions, reference
   material, history, new message. Timestamps, names and IDs go last.
3. **Put a marker on the last block that stays the same.** Automatic caching suits
   chats; independent questions on a shared prompt need an explicit marker.
4. **The write premium pays for itself on the first reuse** (1.25 + 0.1 = 1.35, versus
   2.0 for two uncached calls). After that, output is most of the bill.
5. **Expect a speed gain only with long prompts.** At 4.7k tokens I saw none.

For a real-world reference point, I read the log of one of my long Claude Code
sessions: a **95% cache hit rate** on a ~32k-token fixed prefix (system prompt plus tool
definitions), while resending ~170k tokens per call late in the session. It missed only
after idle gaps of more than an hour. At that hit rate, input costs roughly a seventh of
what it would without caching.

## Where prompt caching pays off

The pattern behind every good use: **a large chunk of prompt that's identical across
many requests that arrive close together.** Lay the prompt out for it:

<figure markdown="0"><div class="fig-sc"><svg viewBox="0 0 900 174" role="img" aria-label="Recommended prompt layout from slowest-changing to fastest-changing, with markers after the stable parts">
<rect class="w" x="20" y="40" width="120" height="48"/><text x="80" y="69" text-anchor="middle" class="on">Tools</text><rect class="w" x="143" y="40" width="170" height="48"/><text x="228" y="69" text-anchor="middle" class="on">Instructions</text><rect class="w" x="316" y="40" width="230" height="48"/><text x="431" y="69" text-anchor="middle" class="on">Reference docs, examples</text><polygon class="bp" points="540,28 552,28 546,37"/><text x="546" y="20" text-anchor="middle" class="b">explicit marker</text><rect class="r" x="549" y="40" width="190" height="48"/><text x="644" y="69" text-anchor="middle" class="on">Conversation history</text><polygon class="bp" points="733,28 745,28 739,37"/><text x="739" y="20" text-anchor="middle" class="b">automatic</text><rect class="u" x="742" y="40" width="130" height="48"/><text x="807" y="69" text-anchor="middle" class="od">New message</text>
<text x="20" y="112" class="m">shared by every user and chat: cache it</text><text x="546" y="112" class="m">per chat: grows each turn</text>
<line x1="20" y1="134" x2="880" y2="134" class="ax"/><polygon points="880,129 890,134 880,139" class="bp"/>
<text x="20" y="162" class="m">changes rarely</text><text x="880" y="162" text-anchor="end" class="m">changes on every request</text>
</svg></div><figcaption>Markers after the parts that are shared and stable; automatic caching for a growing conversation. Anything personal or time-stamped goes at the end.</figcaption></figure>

- **Customer support bots.** Cache tools, policies and help-centre articles (often
  10k–50k tokens) with an explicit marker after the docs, and use automatic caching for
  the chat. Expect one rewrite whenever the docs change.
- **Coding agents.** The system prompt and tool definitions plus a growing transcript
  of file reads and edits. Every agent step resends the history with a few new blocks,
  so automatic caching does most of the work (the 95% above).
- **Chat with a document.** A contract, paper, manual or meeting transcript, with a
  marker right after the document. Use the 1-hour lifetime if people pause to read
  between questions.
- **Extraction and classification at scale.** A long schema, labelling guide and 20+
  worked examples, with a marker on the system prompt (the fix from experiment 3). Send
  one request first, then fan out. Many examples become cheap: each extra example
  costs a tenth of what it would.
- **Evals and LLM-as-judge.** The same rubric and reference answers across thousands of
  items. Run in waves that stay within the lifetime, or use the 1-hour lifetime.
- **Multi-tenant SaaS.** Shared product instructions first, per-customer config after,
  with a marker after each. Never put tenant details above the shared part.
- **RAG.** Cache the fixed instructions, and put retrieved chunks after the marker,
  since they change per query.

**When it won't help:** prompts under the minimum size, prompts personalised near the
top, traffic too sparse to come back within 5 minutes, and bills that are mostly
output. And requests sent in parallel to a cold cache all miss, because an entry exists
only once the first response has started: send one request first, then the rest.
{: .warn }

## References

- Anthropic, [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching): breakpoints, lookback, lifetimes, pricing, minimum sizes
- Meta, [Llama 3 model card](https://github.com/meta-llama/llama3/blob/main/MODEL_CARD.md) and config: layers and key-value heads used for the size estimate
- My exercise code and raw run logs: [08_prompt_caching.py](https://github.com/akashs-india/ai-engineering/tree/main/exercises/E01-chat-cli/steps/08_prompt_caching.py), and a follow-up on layered markers and keep-alives, [08b_breakpoints.py](https://github.com/akashs-india/ai-engineering/tree/main/exercises/E01-chat-cli/steps/08b_breakpoints.py)

*Measured with `claude-haiku-5-5` on the Claude API, 5 December 2026, at $0.10 per
million input tokens and $0.50 per million output. Prices and behaviour change quickly;
check the current docs before relying on any number here.*
