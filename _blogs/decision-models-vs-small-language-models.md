---
title: "Decision Models vs. Small Language Models"
date: 2026-12-10
layout: blog
---

{::nomarkdown}
<style>body { --bg: #fff; }

.blog-post-content a,
.blog-post-content a:visited {
  color: #2684c7;
  text-decoration: underline;
  text-underline-offset: 3px;
}
.blog-post-content a:hover,
.blog-post-content a:focus-visible {
  color: #17649c;
}
.article-toc summary::after {
  content: "−";
  display: grid;
  width: 1.5rem;
  height: 1.5rem;
  place-items: center;
  flex: 0 0 auto;
  border: 1px solid var(--line);
  border-radius: 50%;
  color: var(--muted);
  font: 14px/1 "SFMono-Regular", Consolas, monospace;
}
.article-toc summary p { margin: 0; font: inherit; }
.article-toc:not([open]) summary::after { content: "+"; }
.article-intro-grid { display: grid !important; grid-template-columns: minmax(0, 1fr) 18rem !important; gap: 2rem; align-items: start; margin-bottom: 2.5rem; }
.article-intro-grid > .article-toc { grid-column: 2; }
@media (max-width: 760px) {
  .article-intro-grid { grid-template-columns: 1fr !important; }
  .article-intro-grid > .article-toc { grid-column: auto; }
}

table.median-fees {
  width: 100%;
  max-width: 38rem;
  margin: 1.5rem auto;
  border: 1px solid #111;
  border-radius: 6px;
  border-collapse: separate;
  border-spacing: 0;
  background: transparent;
  color: #111;
  font: 1.25rem/1.45 "Computer Modern Serif", "Latin Modern Roman", "Times New Roman", serif;
  text-align: left;
}
.median-fees tr, .median-fees th, .median-fees td {
  border: 0;
  background: transparent;
}
.median-fees th, .median-fees td { padding: .65rem clamp(.6rem, 3vw, 1.5rem); }
.median-fees th { border-bottom: 1px solid #111; font-style: italic; font-weight: normal; }
.median-fees tbody tr + tr td { border-top: 1px solid #bbb; }
.median-fees td:last-child { text-decoration: underline 2px #123bff; text-underline-offset: .2em; }
.slm-table-wrap { overflow-x: auto; }
table.slm-roles { max-width: 100%; }
.slm-roles td:last-child { text-decoration: none; }
</style>
<section id="section-1"><h2>Introduction: Smaller Does Not Mean Smarter</h2>
<div class="article-intro-grid"><div><p>Multiple choice benchmarks like ARC-Challenge (science) or MathQA (math) all display the question with the answers it should choose from. How hard is it for a language model to pick the right answer? Jev swept ARC-Challenge in October, outperforming all other 19 language models, but only landed 17.7 percentage points below the median performance of frontier language models on MathQA.</p>
<p>Multiple choice questions aren’t just a language model benchmark. By 11 November Google released their Decisions API for Gemini, letting developers predefine answers.</p>
<p>Multiple choice seems to have its place in customer service!</p>
<p>As an example, let’s imagine we’re using language models to help categorise support tickets (and imagine for the moment that we already know what queues we want tickets classified in).</p>
<p>Example ticket:</p>
<p>"The transfer failed, so I tried again. Now I see two charges."</p>
<p>"The transfer failed"</p>
<p>So what does “failed” mean to our customer? Probably that they received an error on their phone. But what happened in the payment processor? Perhaps the first transfer actually went through just as their app timed out. Without some digging our support agent won’t be able to answer their customer confidently, no matter how eloquent!</p>
<p>Let’s say our support agent digs around and finds out there are 2 transfers associated with the ticket:</p>
<ul>
<li>one transfer went through (is “posted”)</li>
<li>one transfer is “pending”</li>
</ul>
<p>Now our support agent has enough context to reply with something like:</p>
<p>"One transfer has gone through. The second entry is still pending. We’ve flagged it for follow-up."</p>
<p>Each sentence provides useful information to the customer, what’s happened, what hasn’t happened yet and what the support team is doing about it. I could imagine using a smaller language model to write the ticket response here as this isn’t asking much of it!</p>
<p>Back to deciding what context to give our language models…</p>
<p>In this example I think the context of whether there’s 1 or 2 transactions (and whether those transactions are posted or pending) is key and could be dealt with with a simple rule:</p>
<ul>
<li>1 transaction found, investigate further!</li>
<li>2 transactions found and both are posted, escalate to payments specialist (duplicate charge?)</li>
<li>1 transaction pending &amp; 1 transaction posted, reply with message above</li>
</ul>
<p>The ticket above might not be multiple choice (especially if our customer describes their two transfer attempts differently, uploads some receipts etc.), but I can imagine us asking a language model to score options for what to do with the ticket (escalate, escalate to payments specialist, refer for manual review…).</p>
<p>I’d probably measure performance on decisions like this separately from the quality of responses sent to customers:</p>
<ul>
<li>did tickets get routed correctly?</li>
<li>did customers understand what was happening?</li>
</ul>
</div><details class="article-toc" open><summary>Table of contents</summary><ul><li><a href="#section-1">Introduction: Smaller Does Not Mean Smarter</a></li><li><a href="#section-2">What Is a Small Language Model?</a></li><li><a href="#section-3">What Is a Decision Model?</a></li><li><a href="#section-4">Decision Models vs. Small Language Models</a></li><li><a href="#section-5">When to Use a Decision Model</a></li><li><a href="#section-6">When to Use a Small Language Model</a></li><li><a href="#section-7">How to Train a Decision Model</a></li><li><a href="#section-8">Benchmarking Decision Models Against SLMs</a></li><li><a href="#section-9">Limitations and Open Research Questions</a></li><li><a href="#references">References</a></li></ul></details></div></section>
<section id="section-2"><h2>What Is a Small Language Model?</h2>
<p>What counts as a smaller language model?</p>
<p>For me a language model is “small” if I could reasonably expect it to run quickly enough on an everyday piece of consumer hardware to interact with for my own personal use case. Obviously what counts as “small” depends on the task &amp; hardware though! On my laptop I could imagine generating a paragraph or two of text (like the ticket response above) in reasonable time but would probably struggle if I tried to generate a more in-depth ticket history.</p>
<p>Other ways to make language models smaller</p>
<ul>
<li>decoder-only transformer language models (many (small) language models are transformers that are pretrained autoregressively (given some tokens, predict the next one) where a token could be a letter(s), word(s) or punctuation), meaning when they generate text they predict the next token, add it to the generated text, use the new generated text to predict the next token and so on… autoregression! Both “The second entry is pending” &amp; “the second entry will clear tomorrow” could be valid autoregressive extensions, only one is backed up by transaction history though!</li>
</ul>
<figure class="blog-figure"><img src="/assets/images/next-token-diagram.svg" width="800" height="510" alt="Appending pending updates the reply. A later prediction of a clearing date goes beyond the verified record."><figcaption>Generating a reply one token at a time from two verified transaction records.</figcaption></figure>
<ul>
<li>distillation, instead of training a small language model you could learn from a (presumably) larger “teacher” language model, imitating it’s outputs (data or predictions) with a smaller “student” language model</li>
<li>quantisation, represent language model parameters using less bits, meaning even with the same amount of parameters your language model could be significantly reduced in size</li>
</ul>
<p>Questions to ask ourselves</p>
<ul>
<li>if I remove transaction reference #2 above does my language model still generate “pending” transactions without checking (i.e. swap “unknown” for “pending”)?</li>
</ul>
</section>
<section id="section-3"><h2>What Is a Decision Model?</h2>
<p>What counts as decision making?</p>
<p>I’d expect decision making from a language model to mean passing some kind of decision-making context (text, image(s) etc.), question and list of answers to the model. The model then discriminates between the answers and provides some kind of score for each answer given the context &amp; question. Our application could then act on these decisions or ask the model for some more information.</p>
<p>Decision making as above is a discriminative task (assessing predefined answers given some context) whereas generating a response to send back to the customer in this example is a generative task.</p>
<figure class="blog-figure"><img src="/assets/images/decision-model-overview.svg" width="800" height="240" alt="Text and image inputs flow into a decision model, which scores the available choices."></figure>
<p>Decision making example 1:</p>
<ul>
<li>context: ticket content</li>
<li>question: “Can you see a transaction reference?”</li>
<li>answers: yes/no</li>
</ul>
<p>Decision making example 2:</p>
<ul>
<li>context: ticket content</li>
<li>question: “Who should handle this?”</li>
<li>answers: support queues</li>
</ul>
<p>Decision making example 3:</p>
<ul>
<li>context: ticket content</li>
<li>question: some question with a gradation</li>
<li>answers: scale to indicate gradation</li>
</ul>
<p>Back to the missing reference. Asking the customer for it makes sense until they attach a legible receipt that already contains it. Now we can look up both attempts. If two debits have posted for the same intended transfer, payments review becomes a better choice. A <em>decision boundary</em> separates the cases where one action scores highest from those where another does. Examples of tickets paired with appropriate actions can teach the model that distinction.</p>
<figure class="blog-figure" style="max-width: 32rem; margin-inline: auto"><img src="/assets/images/recognized-transfer-reference.png" alt="Printed transfer receipt with a blue recognition box around transaction reference TR-7842-0619."><figcaption>The highlighted reference is the value I’d use to look up the transfer.</figcaption></figure>
<ul>
<li>assess calibration, if language model says likelihood of transaction reference #2 being visible in receipt is 80% and I collect receipts with transaction reference #2 visibility scores around 80% do ~80% of receipts show transaction reference #2 (as judged by humans)?</li>
</ul>
</section>
<section id="section-4"><h2>Decision Models vs. Small Language Models</h2>
<p>Decision making &amp; language generation can have the same outcome, say returning the ID of the support queue to route ticket to! Either minimise the negative log probability of the correct queue given labelled ticket routing data or use a language model to generate constrained JSON outputting the ID of the most appropriate support queue given a description of each queue, my ticket routing application doesn’t care which approach was used!</p>
<p>Assessing decision making ability</p>
<ul>
<li>train a classifier using labelled data (ticket, correct action) pairs, minimising the negative log probability of the correct action</li>
<li>hold out some data to assess performance on, tickets where queues have similar descriptions could be interesting edge cases!</li>
</ul>
<p>Assessing language generation ability</p>
<ul>
<li>train a language model on example responses, accumulating token prediction errors as it learns</li>
<li>hold out some data to assess performance on!</li>
</ul>
<p>Decision making vs language generation benchmark</p>
<p>In October 2026 decision making &amp; language generation were benchmarked together! Four decision making models &amp; five language models were compared over 6,662 decisions!</p>
<p>Mammoth-1 outperformed Gemini 3.5 Flash Lite by 11.3 percentage points on decision making (Banking77) whereas Gemini 3.5 Flash Lite outperformed Mammoth-1 by 6.8 percentage points on detecting prompt-injections! Depending on whether I wanted a language model to help route tickets within the payments team (decision making in Banking77) or scrutinise text received by my application (detecting prompt-injections) I’d be happy to report a different model winning the benchmark!</p>
<figure class="blog-figure"><img src="/assets/images/routing-accuracy-comparison.svg" width="760" height="340" alt="Mammoth-1 and Gemini scored 93.0% and 81.7% on Banking77, and 84.3% and 91.1% on prompt-injection detection."><figcaption>Two models from the same benchmark, evaluated on the same items within each task. Values are accuracy percentages.</figcaption></figure>
<p>Decision making vs language generation latency &amp; cost</p>
<p>For hosted models in the benchmark median end-to-end latency was 139 ms for Jev &amp; 158 ms for Mammoth-1 compared to 618-1,111 ms for language models! Direct decision making avoids generation of multiple tokens &amp; hosting of decision making models can affect latency! If customer was awaiting a response about their missing money transfer I’d care about end-to-end latency, % of the time application successfully parsed a queue ID decision made by model &amp; % of the time model made correct decision!</p>
<p>Across decisions benchmarked cost per thousand decisions was 2.4 cents using Mammoth-1 &amp; 2.7 cents using Gemma 4! Cost varies with the number of choices, decision making on Banking77 involved choosing between 77 possible intents &amp; cost per thousand decisions was ~10 cents using Mammoth-1 &amp; 5.5 cents using Gemma 4, different order of preference! I’d want to estimate cost based on decisions my application would make!</p>
<figure class="blog-figure"><img src="/assets/images/gateway-cost-per-1000.svg" width="800" height="430" alt="Historical gateway charges in US cents per 1,000 decisions: Laya 0, Kev 0.9, Jev 2.3, Mammoth 2.4, Gemma 2.7, Qwen 6.4, Haiku 8.5, GPT nano 9.1, Gemini Flash Lite 14.6."><figcaption>Laya’s gateway waived charges during the run and Laya completed five of the six tasks. Mammoth-1’s cost comes from a repeat run on its paid endpoint.</figcaption></figure>
</section>
<section id="section-5"><h2>When to Use a Decision Model</h2>
<p>Pointwise vs setwise decision making</p>
<p>When to use a decision making model? When choices available at any given time are known &amp; we have some means of understanding appropriateness of choices e.g. selecting tool to use or next UI element to click!</p>
<p>Should a decision making model score choices independently or consider the choices together?</p>
<ul>
<li>independently, pointwise decision making</li>
<li>together, setwise decision making</li>
</ul>
<p>Imagine an application deciding whether best response to request about weather tomorrow involves using weather forecast tool or calculator. Description of weather forecast tool combined with request indicates appropriateness of tool choice &amp; calculator can be assessed in similar fashion, pointwise decision making scores each choice given request independently &amp; choice with highest score wins!</p>
<p>What if request was to select tool with fee in middle? Focusing on fees of <span>$</span>20 &amp; <span>$</span>50 only third fee differs between scenarios!</p>
<table class="median-fees" aria-label="Illustration of median-fee selection"><thead><tr><th scope="col">Available fees</th><th scope="col">Middle fee</th></tr></thead><tbody><tr><td><span>$</span>10, <span>$</span>20, <span>$</span>50</td><td><span>$</span>20</td></tr><tr><td><span>$</span>20, <span>$</span>50, <span>$</span>80</td><td><span>$</span>50</td></tr></tbody></table>
<p>Using fee of <span>$</span>20 more appropriate in scenario 1 whereas using fee of <span>$</span>50 more appropriate in scenario 2, pointwise decision making presented with same request &amp; fee in both scenarios wouldn’t be able to swap which choice given higher score based on unseen fee! Setwise decision making takes into account all possible choices although still needs to be trained as to what to do with this extra information!</p>
<p>Setwise decision making outperforms pointwise decision making on BFCL function selection 93.41% accuracy using setwise head tuned on language model vs best pointwise 91.14%! On Mind2Web subset of requests where correct element retrieved setwise outperforms using 16 choices whereas pointwise outperforms using 64 choices, introducing attention between choices doesn’t always outperform independent scoring!</p>
<p>Using fee scenario as inspiration if given same request &amp; 2 choices but altering another choice resulted in different more appropriate choice we’d want to keep such scenarios together! Training decision making models to recognise such relationships on controlled decision making tasks improved generalisation to distribution shift; it’s not good enough for model to make plausible choice but able to make correct choice on both scenarios!</p>
</section>
<section id="section-6"><h2>When to Use a Small Language Model</h2>
<p>Summarising dialogue to be read by human</p>
<p>When money transfer ends up with Payments team human on other end of decision making application!</p>
<p>I tried to transfer money for rent on 14th May. My screen froze so I did it again. Why have I been charged twice?</p>
<p>Needs succinct summary of situation, customer could describe scenario in any number of ways but summarisation more constrained, potentially suitable application for small language model given dialogue &amp; any information established as fact!</p>
<p>Given information from looking up transactions might summarise dialogue as:</p>
<p>Customer reports retrying a rent transfer on May 14 after the screen froze.</p>
<p>Ledger shows one posted entry and one pending entry for the same amount.</p>
<p>rather than Customer was charged twice, succinct summary but mistake turning allegation into fact! Relatively easy to evaluate whether summary stuck to two bullet points but more difficult to establish information preserved meaning during compression!</p>
<p>Generating response to customer</p>
<p>This isn’t everything Payments team would do using example of suitable application for each kind of model:</p>
<div class="slm-table-wrap"><table class="median-fees slm-roles" aria-label="Small models by role in a transfer inquiry"><thead><tr><th scope="col">Role</th><th scope="col">Job in this workflow</th><th scope="col">Example model</th></tr></thead><tbody><tr><td>Classification</td><td>Tag a message as a transfer inquiry.</td><td>ModernBERT</td></tr><tr><td>Routing</td><td>Choose between routine lookup and case review.</td><td>Arch-Router</td></tr><tr><td>Embedding</td><td>Find help passages matching “seeing it twice.”</td><td>BGE-M3</td></tr><tr><td>Reranking</td><td>Move the passage about pending entries above one about fees.</td><td>Qwen3-Reranker</td></tr><tr><td>Extraction</td><td>Capture the date the customer actually supplied.</td><td>NuExtract</td></tr><tr><td>Evidence check</td><td>Flag a clearing date absent from the record.</td><td>LettuceDetect</td></tr><tr><td>Safety check</td><td>Screen the draft against the service’s response policy.</td><td>Granite Guardian</td></tr><tr><td>Text generation</td><td>Write the handover or a short customer reply.</td><td>Phi-4-mini</td></tr></tbody></table></div>
<p>Only last stage involves free text generation!</p>
<p>Where transfer did happen can point to posted transaction! Can’t say whether pending transfer will happen before Friday from transactions, summarise posted &amp; pending transaction in layman’s terms using small language model! If answer dependent on variable piece of information could augment generation with relevant part of document rather than risk learning historic examples! Training data might capture style of response but unlikely to guarantee up-to-date behaviour!</p>
<p>Where both transfers show as posted but only one in transaction provider system might summarise situation for further investigation using small language model, could utilise large language model to assist human specialist in analysing larger context but still unresolved with given facts!</p>
<p>Could hold-out selection of resolved scenarios including examples where customer changed date originally given, didn’t provide transaction reference or asked model to commit to action information didn’t back-up! Would want to analyse cost &amp; duration to generate acceptable response allowing for iterations &amp; validation! If backlog of queries might warrant additional engineering but handful of one-off scenarios per month existing solution might be adequate!</p>
</section>
<section id="section-7"><h2>How to Train a Decision Model</h2>
<p>Data collection</p>
<p>Pausing scenario at point action required from Payments team! Would see transfer posted &amp; customer saying charged extra on first response, transaction reference supplied an hour later so shouldn’t leak this into prompt when training as making task trivially easier! Would want options available, facts established &amp; indication of ideal subsequent action!</p>
<p>Include hard negative such as send confirmation message for double charge, appears helpful but only sensible action in absence of transaction reference is to request this! Modify scenario so customer supplied reference in initial request so sensible to check details of transfers instead of redundantly requesting transaction reference! Would allocate pair of scenarios to same partition for training &amp; evaluation so don’t risk near-duplicate in evaluation dataset!</p>
<p>Action recommendation</p>
<p>Might initialise from Qwen with LoRA to final 12 out of retained 20 of 28 decoder-only transformer layers! Head to score each action, softmax to convert scores to distribution over actions, cross-entropy loss against action selected by Payments team member encourages likelihood allocated to correct action, still learning signal if correct action ranked second!</p>
<p>Evaluate effect of permuting order of actions for unseen scenario, does score allocated to check details of transfers move accordingly! May memorise common ordering of actions if correct one presented in particular location, can mitigate by randomising position actions appear &amp; preventing actions attending to one another when fed into decoder-only transformer!</p>
<figure class="blog-figure" id="reviewer-choice-training"><img src="/assets/images/reviewer-choice-training.svg" width="920" height="280" alt="The reviewer selects Ask for second reference. Loss on that choice updates the scoring head and LoRA adapters; the base weights stay frozen."><figcaption>The less probability the model assigns to the reviewer’s choice, the larger the training loss.</figcaption></figure>
<p>Supervised fine-tuning from validated paths sufficient initially! Could use likelihoods calculated by more capable model to train smaller model paying particular attention to scenarios with conflicting predictions! Preference data if Payments team member can order two sensible actions! Reinforcement learning might prove advantageous if performing action influences subsequent facts, agentic framework like Prime Intellect’s Verifiers allows experimentation &amp; assessment! Might encourage Payments team member to check details of transfers when transaction reference not established whilst discouraging requesting transaction reference when customer already supplied one!</p>
<p>Calibration</p>
<p>Slice unseen scenarios by likelihood recommended action predicted &amp; work out frequency correct per bucket! Liquid AI state error when predicting likelihood of correct response of 0.8 percentage points for d1.2-ultra given 22,505 scenarios! Would apply similar analysis particularly for challenging scenarios given likelihoods will drive which scenarios referred on!</p>
</section>
<section id="section-8"><h2>Benchmarking Decision Models Against SLMs</h2>
<p>Both models identify three emails out of eleven to investigate relating to double debit scenario, notification of investigation opened, transaction reference supplied for subsequent debit &amp; communication informing customer of transactions posted to account! Browser agent opens emails as directed supplying contents to language models prior to eliciting decisions &amp; motivations!</p>
<figure class="blog-figure"><video controls playsinline preload="metadata" width="1604" height="660" style="display:block;width:100%;height:auto" aria-label="Side-by-side replay of Jev and Ministral reviewing the fictional inbox"><source src="/demos/mailbox/mailbox-inline.mp4" type="video/mp4"><a href="/demos/mailbox/mailbox-inline.mp4">Open the mailbox video</a></video><figcaption>At 00:23, both panes show the second reference. Teal marks the evidence Jev chose from supplied sentences. Purple marks the text Ministral quoted in its response. The toolbar timers come from a separate classification trial.</figcaption></figure>
<p>Both models investigate pertinent emails! Jev recommends transaction reference supplied subsequently whilst Ministral cites text but disregards communication deeming not significant, unprompted! Payments team member utilising recommendation from Ministral misses out on customer subsequently supplying transaction reference!</p>
<table class="median-fees slm-roles" aria-label="Mailbox retrieval results"><thead><tr><th scope="col">Measure</th><th scope="col">Jev 1.14</th><th scope="col">Ministral 3B</th></tr></thead><tbody>
<tr><td>Relevant emails found</td><td>3 of 3</td><td>2 of 3</td></tr><tr><td>Precision</td><td>100%</td><td>100%</td></tr><tr><td>Recall</td><td>100%</td><td>66.7%</td></tr><tr><td>F1</td><td>1.00</td><td>0.80</td></tr><tr><td>Recorded model cost for the inbox task</td><td><span>$</span>0.00007115</td><td><span>$</span>0.0004473</td></tr><tr><td>Final decision time, including client startup for Ministral</td><td>0.314 s</td><td>37.869 s</td></tr></tbody></table>
<p>Precision</p>
<p>Both models stick to emails pertinent to double debit scenario equating to ideal precision!</p>
<p>Recall &amp; F1 more pertinent for Payments team, extent to which pertinent emails communicated!</p>
<p>Ministral recommends correct action in 10 of 11 situations!</p>
<p>Average accuracy across six tasks &amp; 6,662 decisions. Jev 1.14 slightly leads on by 77.2% compared to Gemma 4 76.5% &amp; Qwen3.6 75.0% albeit narrow 0.7 percentage points separating Jev &amp; Gemma! Gateway costs comparable 2.3¢ &amp; 2.7¢ per 1,000 decisions! Median response time 139 ms for Jev compared to 618 ms for Gemma!</p>
<div class="slm-table-wrap" id="published-latency-cost"><table class="median-fees slm-roles"><caption>Published benchmark · October 2026 gateway measurements</caption><thead><tr><th scope="col">Model</th><th scope="col">Median latency</th><th scope="col">95th-percentile latency</th><th scope="col">Cost per 1,000 decisions (US¢)</th></tr></thead><tbody>
<tr><td>Jev 1.14</td><td>139 ms</td><td>209 ms</td><td>2.3¢</td></tr>
<tr><td>Kev-4B</td><td>333 ms</td><td>502 ms</td><td>0.9¢</td></tr>
<tr><td>Laya 421M</td><td>400 ms</td><td>1,126 ms</td><td>0¢</td></tr>
<tr><td>Mammoth-1</td><td>158 ms</td><td>606 ms</td><td>2.4¢</td></tr>
<tr><td>Claude Haiku 5.5</td><td>1,111 ms</td><td>1,472 ms</td><td>8.5¢</td></tr>
<tr><td>Gemini 3.5 Flash Lite</td><td>666 ms</td><td>863 ms</td><td>14.6¢</td></tr>
<tr><td>GPT-5.4 nano</td><td>709 ms</td><td>1,111 ms</td><td>9.1¢</td></tr>
<tr><td>Qwen3.6 35B-A3B</td><td>713 ms</td><td>2,243 ms</td><td>6.4¢</td></tr>
<tr><td>Gemma 4 26B-A4B</td><td>618 ms</td><td>2,156 ms</td><td>2.7¢</td></tr>
</tbody></table></div>
<p>Laya engaged in respect of five tasks whilst service utilised at nil expense via gateway! Cost for Mammoth-1 ascertained whilst using paid-for gateway second time around!</p>
</section>
<section id="section-9"><h2>Limitations and Open Research Questions</h2>
<p>Subsequent debit transaction reference subsequently communicated via email without subject heading possibly would not be investigated by either model! Case summary would not be exhaustive despite impeccable recommendations once emails opened! Might repeat recommendation task given emails investigated vs entire correspondence to gauge potential uplift!</p>
<p>Only given ‘advise customer of situation’ &amp; ‘potential duplicate transaction requires investigation’ options within which to opt means likelihood distributed accordingly when subsequent transaction reference sought! Might append ‘seek transaction reference’ option &amp; compare recommendations including transaction reference vs not! Could reverse order of options to ascertain recommendations reflective of notification analysed in lieu of position options enumerated!</p>
<p>Accuracy when likelihood &gt;0.9 (nine recommendations out of ten correct say!) Could deploy language model &amp; cut-off in respect of emails pertaining to disagreements escalated for investigation alongside emails overall to analyse accuracy pertaining to high likelihood recommendations! Emails comprising correspondence directed onwards &amp; notifications only partially visible! Aggregate statistics may mask underperformance pertaining to particular assortment of communications!</p>
<p>Recommendation likelihood pertaining to favoured option comparatively speaking scanty difference between likelihood pertaining to favoured option compared to subsequent option! Given comparable error percentages pertaining to recommendations enacted autonomously which approach encompasses greater volume of emails! Might commence analysis pertaining to emails wherein transaction reference contained therein subsequently emails spread across correspondence subsequently debit subsequently reversed! Additional information gathering &amp; involvement from Payments team member potentially outweighs expedience!</p>
</section>
<p>Far from everything boils down to generating text! Arguably most effective form of artificial intelligence pertains to ascertaining recommendations!</p>
<section id="references"><h2>References</h2>
<ul>
<li><a href="https://arxiv.org/abs/2610.11978v1">Specialized Decision Models vs. General-Purpose LLMs: Benchmarking Jev Across Knowledge, Reasoning, and Multilingual Tasks</a>.</li>
<li>Google (November 2026). <a href="https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/">Introducing the Gemini Decisions API</a>.</li>
<li><a href="https://arxiv.org/abs/2506.02153v3">Small Language Models are the Future of Agentic AI</a>.</li>
<li><a href="https://www.liquid.ai/blog/d1-decision-model">Introducing d1: The most capable decision model, now with vision</a>.</li>
<li><a href="https://pournasserian.com/writing/decision-models-vs-small-llms-2026">Decision models against small LLMs: Jev, Kev, Laya and Mammoth-1 on 6,662 decisions</a>.</li>
<li><a href="https://arxiv.org/abs/2611.20335v2">When Should Decision Models Compare Candidates?</a> (version 2).</li>
<li>Seema Shah (October 2026). <a href="https://www.deepset.ai/blog/small-language-models-vs-llms">Small Language Models vs LLMs: How to Get Frontier Results Without Frontier Costs</a>. deepset.</li>
<li><a href="https://www.youtube.com/watch?v=sF3CNPbWA8o">Decision-model training walkthrough</a> (video transcript).</li>
<li><a href="https://github.com/primeintellect-ai/verifiers/releases">Prime Intellect Verifiers release notes</a>.</li>
<li><a href="https://www.liquid.ai/blog/d1-2">d1.2: State-of-the-Art Omnimodal Decision Models</a>. Liquid AI.</li>
<li><a href="https://www-nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-unranked-retrieval-sets-1.html">Evaluation of unranked retrieval sets</a>. <em>Introduction to Information Retrieval</em>.</li>
<li><a href="https://www.bitfilter.org/issues/1/articles/01/">Decision models with typed, probabilistic answers</a>. bitfilter, November 2026.</li>
</ul>
</section>
{:/nomarkdown}
