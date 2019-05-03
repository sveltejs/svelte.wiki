## SVELTE

### I'm new to svelte. Where should I start?

We think the best way to get started is playing through the interactive [Tutorial](https://svelte.dev/tutorial/basics). Each step there is mainly focused on one specific aspect and easy to follow.
And every step has a `Show me`-Button to guide you to current svelte-solution.
Did we mention code is editable?

### How long do I need learning the basics?

5-10 minutes to get up and running. Maybe 1.5 hours to go through the entire [tutorial](https://svelte.dev/tutorial/basics).

### svelte.dev is down?

See [this tweet](https://mobile.twitter.com/tomkersten/status/1120709813313449984) and [what you can do](https://superuser.com/questions/1413402/i-cant-visit-websites-that-have-dev-domain)

### How can I get VSCode to treat .svelte files as .html for syntax-highlighting?

add the following to your vscode-setup:
```
{
  "files.associations": {
    "*.svelte": "html"
  }
}
```

in addition you can treat github to syntax-highlight your .svelte-files by adding a `.gitattributes`-file to your repo containing:
`*.svelte linguist-language=HTML`

### What about Typescript support?

We have no TS support **yet** but it's very much planned - v3 was partly about laying the foundation for it.  You can track progress in [#1639](https://github.com/sveltejs/svelte/issues/1639).

### Why was the label $: chosen?

We bikeshedded that a lot — tried reactive:, compute:, autorun: and so on. but we had a vote and $: won by a signficant margin — it's easy to type, visually distinctive (easier to spot), has a 'watch out, something weird is about to happen' feeling about it, and $ is already being used with stores to signify reactivity. so it all kind of gelled. also the $ kind of looks like an 'S' for 'Svelte'... as for the auto-declarations, we didn't have that initially but it just became very grating to have to 'declare' reactive declarations in two places

### Got it, but does it scale?

answer from [#2546](https://github.com/sveltejs/svelte/issues/2546)
- Theoretically, yes there is an inflection point. Where that inflection point is is the only thing that really matters. In practice, you're unlikely to hit that inflection point on any given page of your app, as long as you're using code-splitting (which Sapper gives you OOTB)
- The incremental cost of Svelte components isn't that high. The code is designed to be readable, but also to minify really well, and it makes use of a shared internal library
- The initial bundle size is the one that really matters. If subsequent bundles are slightly chunkier than they need to be, it's not the end of the world — because by that point we have service workers and preloading and so on
- The beauty of the compiler-centric approach is that we can vary the target output. An example is generating string-concat code for SSR. If it ever became a real problem, we could investigate approaches like Glimmer's, where we generate bytecode instead of raw JS. We could even have different approaches within a single app — imperative JS for a fast initial load, then load the VM and use bytecode for subsequent navigations
- Bundle size is only one facet of the Svelte experience

### Is there ui component library like material, vuetify, etc framework for svelte?

Not yet as far as we know.  If you make one, let us know in the chat room so we can link to it.

### How about unit testing Svelte apps?

We don't have a good answer to this yet but it is a priority, there are a few approaches that people take when testing but it generally involves compiling the component and mounting it to something and then performing the tests.
You essentially need to create a bundle for each component you're testing (since svelte is a compiler and not a normal library) and then mount them. Either you would mount to a JSDOM instance or you can use puppeteer if you need a real browser.
Or you can use a tool like cypress. There is an example of this in the sapper templates.


### Is there a routing solution?

You can use any router lib you want. A lot of people use [page.js](https://github.com/EmilTholin/svelte-routing), there's [svelte-routing](https://github.com/EmilTholin/svelte-routing) which is a declarative HTML approach. There's another [svelte-router](https://github.com/jikkai/svelte-router) lib too, with same approach iirc. Or there's [navaid](https://github.com/lukeed/navaid), which is very similar to page.js.

### How can I update my Svelte-v2 Components?

svelte-upgrade isn't fully working for v2->v3 yet, [but it's close](https://github.com/sveltejs/svelte-upgrade/pull/12)

### Is Svelte-v2 still provided?

It's still used in production at lots of places, but new features aren't being added to it.

### Where are the Svelte-v2 Docs?

[Svelte v2 guide](https://v2.svelte.dev/guide)

---

## SAPPER

### How can I get started with svelte/sapper? Is there a template?

```bash
npx degit sveltejs/sapper-template#rollup
npx degit sveltejs/sapper-template#webpack
```

### Why isn't HMR working?

Track progress in [#2377](https://github.com/sveltejs/svelte/issues/2377)