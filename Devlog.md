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

