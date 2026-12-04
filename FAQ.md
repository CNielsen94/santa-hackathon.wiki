# FAQ

**What are we allowed to use?**
Anything: any programming language, library, model, online service or AI assistant, for the
pipeline itself and for writing your code. What counts is the output of your code on the 150 new letters. Watch the cost
and limits of online services, and remember your code must finish 150 photos within 2 hours.

**Do we need a GPU?**
It helps for running or fine-tuning open models. Google Colab's free tier gives you one for a few
hours at a time.

**The letters are in 18 languages. Do we have to handle them all?**
Every letter counts the same, whatever its language. About half are in English, so an
English-only pipeline can score points, but it misses a lot.

**Should we fix the children's spelling?**
No. The transcription is scored against what is written on the page, misspellings included.

**Which name do we write?**
The name the letter is signed with, as it is written. Also for fake letters.

**What if a wish fits two workshops?**
Choose the workshop that makes the thing itself. The [[Workshops]] page has examples and tips.

**How many of the final letters are fake?**
We don't say. About 14% of the letters you get are fake, and the final letters may have a different
share. See [[Fake Letters]].

**Can we use all the letters to train on?**
Yes, all of them are yours to build with. Set some aside to score on, and don't train or tune on
those. See [[Scoring]].

**Do we hand in code or answers?**
Code. On the final day you hand in the code of your pipeline, as a folder with `run.py` or as a Colab notebook.
The organisers run it on 150 secret letters, and it writes its answers to a file. You never send a
file of answers yourself. The deadline and how to send the code are given at the start. See
[[Handing In]].

**Do we get a score for each part of our pipeline?**
The ranking uses one number, the Christmas score. If time allows on the final day, we also share
the scores for each part. You can always see them for your own dev letters with `score.py`
([[Scoring]]).

**Can we test the hand-in before the final day?**
Yes, yourselves, and we recommend it. Run your entry point on a folder with copies of your dev photos,
from a fresh environment, then check and score the file it writes. See [[Handing In]].

**What if our code crashes on the final day?**
We fix small things that stop it from running, such as a wrong file path or a missing package. We do
not change your models, prompts or logic. If it still does not run, the letters it did not answer count
as read wrong. Testing the hand-in yourselves first is the way to avoid this.

**Do you run our code more than once?**
No. Language models do not give exactly the same answer twice, so we run your code once and that run
is your score.

**Our code uses a paid API. Who pays?**
We run your code with our own API key. Tell us which services it calls, and roughly how long it takes
and what it costs for 150 letters, when you hand it in.

**Can we use a model that needs a Hugging Face login?**
No. Some models are gated: you have to log in and accept their terms before you can download them.
Your code must download every model it uses without a login, so pick models that are openly
downloadable.

**Colab keeps disconnecting.**
The free tier gives you a T4 GPU for a few hours and ends idle sessions. Save your work and results to
Google Drive as you go, so a disconnect does not cost you your progress.

**Can we ask you for help?**
With the setup, yes; with the task, no. If something in the infrastructure does not work, such as
downloading the data, opening the files, running the scripts in the repo, or the hand-in, contact us
during the week at the address we give you at the start. If the problem affects everyone, we send the fix
to all teams at once (for example the data as a zip). We cannot help with how to read, name, route or
catch fakes: that part is yours.

**Is there anything else in the photos?**
Read the letters properly. Some are more interesting than others.
