# waiter

**Claude starts cooking before it takes your order.** This makes it take the order first.

![Order ticket: 60% of what the user wanted reached the code without waiter, 94% with it](waiter.png)

## The whole thing

```
Before you write anything, interview me: ask your questions in rounds and wait for my answers, then write down what we decide in the repo.
```

That's it. You can copy that line, close this tab and never come back.

## Or install it

```
npx skills add driftproofhq/waiter
```

Then put `/waiter` in front of whatever you were going to ask:

```
/waiter add a nightly job that deletes dead accounts
```

Without it, you find out later what Claude thought "dead" meant. With it, Claude asks.

## Does it work?

We gave Claude 8 small coding jobs where the user wanted things they hadn't mentioned, and counted how many made it into the finished code. 48 runs each way.

| | What the user wanted, in the code |
|---|---|
| Just asking | 60% |
| The sentence, typed | **94%** |
| `/waiter`, installed | **91%** |
| [grill-with-docs](https://github.com/mattpocock/skills), from a 350k-star repo | 84% |

Before you screenshot that last row: one of our 8 jobs was badly written and cost grill-with-docs points it deserved. Leave that job out and it's 62%, 93% and 92%. Call it a tie.

Grill-with-docs also writes a glossary and decision records, which we didn't score. If you want those, use it. Asking in rounds is an idea we borrowed from it.

Small print: Claude Opus 5.5 at medium effort, a simulated user, small jobs. Every run, every number and everything we got wrong: [Report 022](https://driftproofhq.com/reports/022/).

## Questions

**Is this a joke?** The name is.

**Couldn't I just type that myself?** Yes.

**When shouldn't I use it?** When the job is small and you've already said everything. Nobody needs a waiter for a glass of water.

**Who made this?** [Driftproof](https://driftproofhq.com). We test whether AI skills do anything. Some don't.

MIT licence.
