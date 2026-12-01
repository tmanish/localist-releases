<p align="center">
  <img src="assets/localist-icon.png" width="128" height="128" alt="Localist app icon">
</p>

<h1 align="center">Localist</h1>

<p align="center">Your gateway to local AI models.</p>

> **About this repository:** this is where Localist's releases and updates are published, along
> with its user guide. Localist's source code is private and isn't published here.

Localist puts capable AI models on your Mac and keeps them there. Ask a question from the menu
bar, let the apps you use share the same model, and never send a word to the cloud. There's no
account and no subscription, and once a model is on your Mac, you don't need an internet
connection.

It also takes care of the part nobody wants to think about. AI models need a lot of memory, so
Localist wakes a model when you ask, puts it to sleep when you're done, and steps aside when your
other apps need the room. When it does something on its own, it tells you why.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/localist-cockpit-dark.png">
    <img src="assets/localist-cockpit.png" width="760" alt="The Localist Cockpit: a memory dial, speed and heat, connected apps, the models on deck, and what Localist did on its own">
  </picture>
</p>

## What you can do with it

- **Ask from the menu bar.** Click the Localist icon, type a question, and watch the answer
  appear. Ask a follow-up, or stop it mid-sentence.
- **Share one model across your apps.** Apps that work with Localist use the model that's
  already on your Mac. They don't each download their own, and your text never goes to a server.
- **Ask about pictures.** Apps can show Localist a screenshot, a chart, or a photo of a receipt
  and ask questions about it.
- **Check on your Mac at a glance.** The menu bar shows how much memory your other apps have
  left, how quickly answers are coming, and whether your Mac is running warm.
- **Chat in a full window.** Pick what you need done, such as looking at an image or thinking
  something through, and Localist picks the model. Drop in a photo to ask about it.
- **Ask about your documents.** Drop a PDF, Word or text file into Chat. A long one isn't cut
  off: Localist finds the parts that answer each question, by what they mean and not only the
  words they share with it.
- **Use it from your coding app.** Point Xcode, VS Code, Zed or any app that speaks the OpenAI
  format at Localist for chat, edits and completion as you type. [CODING.md](CODING.md) has the
  steps.
- **Choose your models.** Download others, switch which one apps get, and remove the ones you
  don't need.
- **Get your memory back in one click.** Put the model to sleep whenever you like. It wakes
  again the next time something asks.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/localist-menu-bar-dark.png">
    <img src="assets/localist-menu-bar.png" width="340" alt="Localist in the menu bar, showing the model, free memory, speed and heat">
  </picture>
  <img src="assets/localist-quick-question.png" width="340" alt="A quick question answered in the Localist menu">
</p>

## It looks after your Mac

- **Wakes when you need it.** A model loads the moment you or an app asks, and goes back to
  sleep after five quiet minutes, giving its memory back.
- **Your apps come first.** If memory runs low, the model steps aside before anything else
  slows down. Requests wait their turn and pick up again when there's room.
- **Leaves room to spare.** Localist never takes more than a safe share of your memory, a little
  under 10 GB on a 16 GB Mac.
- **Easy on battery and heat.** Work that can wait pauses while you're on battery or when your
  Mac gets hot.
- **Explains itself.** Every automatic step comes with a plain reason, like "Put Qwen 3.5 to
  sleep after 5 quiet minutes."

## Models

The Models page pins **Best Pick** first, then lists tested chat models by measured output speed. A **Tested** badge means that exact variant ran in Localist on a 24 GB Apple silicon Mac. Untested models follow in order of published upstream MMLU-Pro accuracy where available. Each card shows its estimated fit. The catalog includes these tested models.

| Model | Made by | Good at |
|---|---|---|
| Qwen 3.5 | Alibaba | Everyday questions, pictures, and careful step-by-step thinking. The default pick. |
| Gemma 4 | Google | Writing, and questions about pictures. |
| Granite 4 | IBM | Quick, focused answers and writing. The lightest of these. |
| Ornith 1.5 | Ornith AI | Coding and work that takes many steps with tools. Text only. |
| Nemotron 3.5 Bolt E4B | NVIDIA | Text chat and reasoning. |
| Inkling 2 Mini | Thinking Machines Lab | New downloads use Q2 (9.14 GB) on 16 GB Macs and IQ3_XXS (11.66 GB) on Macs with 24 GB or more. Choose **Add vision · 639 MB** on the model card to ask about screenshots and photos. Text, images and the reply share 2,048 tokens. Memory is tight on a 16 GB Mac. |
| Qwen3 Embedding | Alibaba | Not a chat model: it finds the parts of long documents that answer a question. |

Choose **Download** on a card, or browse Hugging Face and paste a supported model page
into **Models → Add from link**. For a public MLX text model outside the catalog, choose **Check compatibility** to see its download size and tool support. Localist downloads the pinned model files and verifies them.
[Browse Hugging Face](https://huggingface.co/models)

Smaller versions are there for Macs with less memory to spare. One chat model is awake at a
time, with the small embedding model beside it when there's room, and switching takes a few
seconds. Qwen 3.5 and Ornith also carry a small helper that guesses the next word, so code
completion comes about 1.6 times as fast.

## Coming soon

Two sidebar entries show what is planned. **Always on Agent** will help with tasks in folders you choose. **Teach your model** will let you ask questions about your documents, code repositories, and datasets, and teach a supported model from examples you review. Both entries carry a **Soon** badge.

## Privacy

What you type and every answer stay on your Mac. Nothing about you or how you use the app is
collected. Localist goes online for one thing: downloading the models you choose from Hugging
Face, where their makers publish them.

Only apps on your Mac can talk to Localist. Other computers on your network can't reach it, and
neither can the websites you visit. [PRIVACY.md](PRIVACY.md) spells out what Localist keeps on
your Mac and for how long.

## Requirements

- An Apple silicon Mac. Localist is designed for 16 GB of unified memory or more. We tested this release on a 24 GB Mac. Testing on a physical 16 GB Mac is pending.
- macOS 27 or later.
- Disk space for the models you download. The default model takes about 6 GB.

## Download and install

1. [Download Localist](https://github.com/tmanish/localist-releases/releases/latest/download/Localist.dmg)
   (always the latest version), or pick a file from [Releases](https://github.com/tmanish/localist-releases/releases/latest).
2. Open it and drag Localist to the Applications folder.
3. Open Localist from Applications and pick your first model. Localist suggests one for each
   family that fits your Mac, and shows the download size and how much memory it needs before
   you choose. Download it, then try a question while you're still in the welcome window.

Localist lives in the menu bar, not the Dock. If you close the window during the download, it
keeps going, and the menu bar shows how far along it is.

macOS lets you know that Localist added a background item. That's the part that keeps your
model ready for your apps, even when the menu is closed. You can turn it off any time in
System Settings ▸ General ▸ Login Items & Extensions.

Each release is signed with the developer's Apple Developer ID and notarized by Apple. Localist
keeps itself up to date: it checks for a new version once a day, downloads it in the
background, and installs it when it next restarts, after checking the developer's signature.
You can make it ask first in Settings.

## For app makers

Localist gives your app a capable AI model with no server to run, no API key and no cost per
request, and your users' text never leaves their Mac. It understands the same chat format as
the OpenAI API, at a local address:

```
http://127.0.0.1:42042/v1
```

The official OpenAI SDKs for Python and JavaScript work as they are once you point them there,
and so do most tools that let you set a custom server address. Streaming, tool calling, JSON
that follows a schema, questions about images, completion as you type (`/v1/completions`) and
text embeddings for search (`/v1/embeddings`) all work. [DEVELOPERS.md](DEVELOPERS.md) has
examples in Python, JavaScript, Swift and curl, the model names to ask for, and what to expect
when Localist is busy.

## Help

- [User guide](HELP.md)
- [Coding apps](CODING.md)
- [Privacy](PRIVACY.md)
- [For developers](DEVELOPERS.md)
- In the app: click the gear in the Localist menu, then choose Localist Help, Privacy or For
  Developers.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/tmanish/localist-releases/issues).
Please describe the problem rather than attaching anything private.
