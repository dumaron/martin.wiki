## 2025-09-07 - Basic GTD todo management 

<img alt="Screenshot of the list of projects page, with some fake examples in it" src="https://github.com/user-attachments/assets/ad81370f-71cb-4f71-9545-8a5185c04d2c" />

***=== Why? ===***

I've just moved to my new house which has been renovated in the previous months. And I'll be father in three months. The amount of things I need to take care of is impressive, and often times you just start with the idea of performing a simple task to end up having to live a little odissey on your own - but multiple times a week.

During hard times, I find helpful getting things out of my head and planning them, and I always end up using a partial flavor of GTD. I liked GTD, even though I left it and I don't know if it'll work in my current life. Anyway, I need it some sort of tool to bump my mind into and to help me plan things; Martin can definitely hemp we with that. My hope is that the practice will stick now that I have built myself a tool that is tailored in my tastes and needs - it worked exactly like this last time, with "flow", a MeteorJS tool I used to work on GTD.

***=== Solution ===***

I have extended Martin with some basic GTD functionalities, like:
- inboxes, pieces of text to remember me of something
- tasks, generic pieces of text that represent things I'd like to act upon and that need to be performed
- projects, which are a way to group to tasks into meaningful threads that will bring to an outcome in the real world

The implementation is primitive, but will be a good foundation for more reasoning and iterations. 

Related PRs:
- [#20 Implement GTD system with projects, tasks, and inbox processing](https://github.com/dumaron/martin/pull/20)

***=== Notes ===***

There are many possible flows I imagine I can benefit from, and a lot of interactions with other parts of Martin... but let's keep feet on the ground. This first iteration is painfully partial, and I had to ship it becase it was taking me too much time to complete a "proper" implementation.

Also, Claude played a really negative role in this PR: it builded a lot of code on assumptions which were not wrong, and wrote a lot of useless code. I need to bump up my AI skills, so I started writing down some of the prompts I'm using in the project. I hope to gain some insight on how they could be improved.

---

## 2025-08-03 - Removed "similar transactions" features

<img alt="Screenshot showing the 'similar transactions' tab with a red cross on it to symbolize its removal" src="https://github.com/user-attachments/assets/1ab78638-be9c-421d-b4a8-34c4e810a808" />

***=== Why? ===***

Oftentimes the real name of the shop, restaurant or company where I buy stuff is totally different from their "famous" name. As an example, the real name of the IKEA restaurant in Parma is `PARMA FOOD PARMA`, which is terribly generic. This makes it hard to match bank transactions to my YNAB entries, which are usually more idiomatic.

So I thought that showing the previous bank transactions with a similar name, and the description of the YNAB entries they are matched with, would have helped me removing this source of confusion.

I think the assumption still holds, but the definition of "similar name" turned out to be much more complex than I thought. I uses sqlite FTS5 to build an algorithm based on the bank transaction useful words, but after several attempts the results were still unsatisfying to me.

***=== Solution ===***

The feature turned out to be more of a constant frustration than a help, so I just ended up removing it from the code. I will go to the Django admin if I need to do an investigation.

Related PRs:
- [#16 Remove similar transactions feature completely](https://github.com/dumaron/martin/pull/16)

***=== Notes ===***

I think that maybe I'll have to change approach, using a free-text search like I do right now in Django admin, or building some alternative algorithm based on char diffs.

---

## 2025-07-26 - Potential duplicate warning

<img alt="Screenshot showing the latest 'Potential duplicate' feature" src="https://github.com/user-attachments/assets/fd148fa1-dcfe-4520-b830-1ae844898dda" />


***=== Why? ===***

Sometimes banks change transactions' description in their export file. 
One example is Fineco, which started adding random white spaces in the middle of works or dates. 
Another example is Unicredit, for which I have weird errors with _some_ white spaces (I sospect it's due to a different file encoding).

This causes matching issues because of the different representation of the same bank transaction in the two exports. 
The final result is duplication of the transaction, which lead to other issues. 
Example: the "original" transaction was already matched to a YNAB transaction, and there is noting to match the duplicate transaction with.

The goal would be to detect this duplication happened during the pairing workflow, and to offer a way to properly tag the issue so that it cannot lead to more mistakes.

***=== Solution ===***

Now a new section of the pairing workflow warns me if there is a transaction with the same amount and date of the one currently selected.
It also shows the descriptiron differences between the selected one and the potential duplicate.

To handle this information at database level, now bank transaction have a new `duplicate_of` attribute, which gets populated if I press the relative button in the UI.

Related PRs:
- [#6 Potential duplicate warnings for bank transactions in pairing view](https://github.com/dumaron/martin/pull/6)
- [#13 Link duplicate bank transaction](https://github.com/dumaron/martin/pull/13)
- [#14 Add character-level diff highlighting for potential duplicate transactions](https://github.com/dumaron/martin/pull/14)

***=== Notes ===***

I used Claude Code much more for this feature, it's impressive. For the last iteration (showing the description differences) I wrote just one line of code, and I didn't even had to open the PR. 
This can help me a lot with this project, maybe this time I'll find time to write some notes.

---

