# FAQ

### SVELTE

**I'm new to svelte. Where should I start?**
We think the best way to get started is playing through the interactive [Tutorial](https://svelte.dev/tutorial/basics)
Each step there is mainly focused on one specific aspect and easy to follow.
And every step has a "Show me"-Button to guide you to current svelte-solution.
Did we mention code is editable?

**svelte.dev is down?**
See [this tweet](https://mobile.twitter.com/tomkersten/status/1120709813313449984) and [what you can do](https://superuser.com/questions/1413402/i-cant-visit-websites-that-have-dev-domain)

**When will Typescript-Support going to happen?**
We have no TS support **yet** but it's very much planned - v3 was partly about laying the foundation for it.

**Why was the label $: chosen?**
We bikeshedded that a lot — tried reactive:, compute:, autorun: and so on. but we had a vote and $: won by a signficant margin — it's easy to type, visually distinctive (easier to spot), has a 'watch out, something weird is about to happen' feeling about it, and $ is already being used with stores to signify reactivity. so it all kind of gelled. also the $ kind of looks like an 'S' for 'Svelte'... as for the auto-declarations, we didn't have that initially but it just became very grating to have to 'declare' reactive declarations in two places

**Is there ui component library like material, vuetify or ……. framework for svelte?**

**Is there a routing solution?**
You can use any router lib you want. A lot of people use [page.js](https://github.com/EmilTholin/svelte-routing), there's [svelte-routing](https://github.com/EmilTholin/svelte-routing) which is a declarative HTML approach. There's another [svelte-router](https://github.com/jikkai/svelte-router) lib too, with same approach iirc. Or there's [navaid](https://github.com/lukeed/navaid), which is very similar to page.js.

**Is Svelte-v2 still provided?**

**How can I update my Svelte-v2 Components?**

**Where are the Svelte-v2 Docs?**
[Svelte v2 guide](https://v2.svelte.dev/guide)

---

### SAPPER

**Sapper seems to be outdated? Does it support Svelte v3?**
There are rollup-v3 and webpack-v3 branches in the sapper template which use Svelte 3 and the latest alpha version of Sapper. But there are still rough edges and the Sapper documentation's not been updated yet for the changes. High priority on our list.

**How can I get started with svelte/sapper? Is there a template?**
```bash
npx degit sveltejs/sapper-template#rollup-v3
npx degit sveltejs/sapper-template#webpack-v3
```

**Why isn't HMR working?**

---

Hey all,
reading throught the channels at discord and recognizing a flood of new users there, I recognize the same questions asked over and over again.

I tried to collect some of them, and tried to answer with what I found.
The unanswered ones should IMO be answered by members more capable  ;D

Maybe it's the easiest way to put it in the Wiki and refer to that?
Would we like to have it in the site?
Are sapper questions integrated for now?

In any case it would help to answer most frequent stuff.
Discord pinning, searching or scrolling is a real mess.

Just a thought.

PS: If things get messy we can do:
<details>
  <summary>Why was the label $: chosen?</summary>
  <p>We bikeshedded that a lot — tried reactive:, compute:, autorun: and so on. but we had a vote and $: won by a signficant margin — it's easy to type, visually distinctive (easier to spot), has a 'watch out, something weird is about to happen' feeling about it, and $ is already being used with stores to signify reactivity. so it all kind of gelled. also the $ kind of looks like an 'S' for 'Svelte'... as for the auto-declarations, we didn't have that initially but it just became very grating to have to 'declare' reactive declarations in two places.</p>
</details>
