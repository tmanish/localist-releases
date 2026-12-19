# Localist Help

Localist runs AI models on your Mac. You can ask it questions from the menu bar, and the apps
you use can share the same model. Nothing you type leaves your Mac.

## Getting started

1. Drag Localist to the Applications folder and open it.
2. Pick your first model. Localist suggests one from each family that fits your Mac, and shows
   the download size and how much memory it needs (so there are no surprises).
3. Wait for the download. You can close the window; it keeps going, and the menu bar shows how
   far along it is.
4. Ask it something in the welcome window, then choose **Start using Localist**.

From then on, Localist lives in the menu bar. Click its icon to ask a quick question or see how
your Mac is doing. Open Localist from Applications (or choose **Open Localist** in its menu) for
the full window.

macOS tells you that Localist added a background item. That's expected. It's the part that
keeps your model ready for your apps, even when the menu is closed.

## Asking a question

Click the Localist icon in the menu bar, type a question, and press Return. The answer appears
as it's written.

- **Ask a follow-up** in the same field. Localist remembers the conversation until you choose
  **New question**.
- **Stop** an answer you don't need with the red button.
- If the model is asleep, the first answer takes a few seconds longer. It's waking up.

## Reading the menu bar

The icon changes with what Localist is doing:

- **Faded outline, empty chip:** asleep. No memory in use.
- **Filled chip:** a model is awake and ready.
- **Chip with pins, pulsing gently:** answering.
- **Small dot:** something needs you, such as allowing Localist to run in the background.

When you open the menu you see:

- **The memory gauge.** Dark olive is the model, light olive is your other apps, and gray is
  free. The number in the middle is how much memory is free.
- **A word for how roomy it is.** *Plenty of room* or *All yours* when at least 30% is free,
  *Getting tight* below that, and *Running low* under 15%.
- **Speed.** *Quick*, *Steady* or *Slow*, from the last answer.
- **Heat.** *Cool*, *Warm*, *Hot* or *Very hot*, as your Mac reports it.
- **Using Localist now.** Other apps that asked recently, and what they're doing.

## The Localist window

The window has six pages, listed on the left:

- **Cockpit.** The memory dial, speed and heat, the apps using Localist, the models on deck, and
  everything Localist did on its own. Open **Details** for a two-hour memory timeline and the
  technical numbers, and **Copy diagnostics** if you ever need to report a problem.
  In **On deck**, choose **Wake up** beside any downloaded model. When memory is tight or a chat
  model needs the slot, Localist names the model it would put to sleep. Choose **Sleep and wake**
  to switch or **Cancel** to keep the current model. **Sleep** releases an idle model.
- **Models.** The models on your Mac and the ones you can download. Choose **Use this one** to
  make a model the one apps get, or **Put to sleep** to free its memory. To remove a model, choose
  **… → Remove Download**. The files move to the Trash. Catalog cards offer **Download**
  again, and emptying the Trash reclaims the disk space.
- **Chat.** A longer conversation than the menu bar allows. Pick what you need done (everyday
  chat, looking at images, or thinking mode) and Localist picks the model—or pick any custom
  model you trained in **Teach your model**. Toggle **Memory** to recall facts across chats, or
  choose **Temporary chat** (`⇧⌘N`) to ask off the record. Drop a document or an image onto the
  window, or click **+**, to ask about it: PDFs, Word and text files are read on your Mac. A long
  one isn't cut off: Localist reads the parts that fit each question, so you can ask about any
  chapter. With **Qwen3 Embedding** downloaded from the Models page, on a Mac with 16 GB or more,
  it finds those parts by what they mean, not only by the words they share with your question.
  With **Thinking mode**, the model's thinking is tucked under the answer; click it to read it.
  Each answer has **Copy** and **Try again**, and your saved chats (30 by default, configurable in
  Settings) are in the sidebar and under the clock button.
- **Connected apps.** Which apps have used Localist, when, and how much.
- **Teach your model.** Bring documents, system specifications, code repositories, or datasets
  (CSV, TSV, JSONL) into a Collection for cited answers immediately, or train a custom LoRA
  adapter on this Mac (across Gemma 4, Qwen 3 / 3.5 / 3.8, Ministral 3 / Devstral, Llama 3,
  DeepSeek-R1-Distill, and Granite 4) so the model permanently learns your domain and can be used
  in Chat and in local coding apps.
- **Settings.** Light or dark, Open at Login, waking the model as you start to ask, whether chats
  are kept and how many to retain, Memory settings and pinned notes, updates, how much memory to
  leave for your other apps, how long an idle model stays awake, and how long replies may be.

Closing the window keeps Localist running in the menu bar.

## Updates

Localist checks for a new version once a day. When there is one, it downloads it in the
background and installs it the next time Localist restarts; it may also ask, quietly, whether to
restart now. Every update is checked against the developer's signature first. To check right
away, or to have Localist ask before installing, open **Settings** and look under **Updates**.

## How Localist looks after your memory

AI models need a lot of memory. Localist manages it for you, so you don't have to:

- **It wakes a model when something asks**, and puts it to sleep after five quiet minutes,
  giving the memory back.
- **Your apps come first.** If memory gets tight, the model steps aside. Requests wait and pick
  up again when there's room.
- **It leaves room to spare.** On a 16 GB Mac, models stay within 60% of memory (about 9.6 GB) so your other apps never starve. Macs with 24 GB, 32 GB, or 48 GB+ automatically scale up to 70–75% of memory with larger KV session caches and multi-model residency on 32 GB+ Macs, and you can tighten the reserve anytime in Settings.
- **Smooth switching.** On 16–24 GB Macs Localist keeps one model loaded at a time (finishing the current answer before switching); 32 GB+ Macs can keep two models warm side by side.
- **On battery or when your Mac is hot**, work that can wait is paused.

When Localist does something on its own, the menu says why, for example "The model went to
sleep after 5 quiet minutes."

To get the memory back right away, open the menu and choose **Put to sleep**.

## Models

The **Models** page downloads files from the [Hugging Face model directory](https://huggingface.co/models).
**Best Pick** stays first and adapts to your Mac's unified memory tier (for example, Qwen 3.5 9B on 16 GB Macs, Gemma 4 12B on 24 GB Macs, and Qwen 3.8 27B on 32 GB+ Macs). **Tested in Localist** lists variants that ran on a 24 GB Apple silicon Mac. Chat speed is the median output tokens per second across three warm replies. An embedding model has its own task and follows the tested chat models.

**Untested in Localist** lists the remaining variants by published MMLU-Pro accuracy for their upstream models. Evaluation settings vary and quantization can change accuracy. Models without a recorded score follow the scored models. The fit badge uses the model size and context length. Cards give the approximate parameter count for the publisher’s model before quantization. Where the publisher distinguishes effective or active parameters, the card shows both counts. Download size and estimated memory are listed separately.

1. Choose **Browse Hugging Face** to open the directory in your browser. Each card’s **Model on Hugging Face** link opens the exact download repository.
2. Copy the publisher’s model page or its supported download repository URL. In Localist, open **Models → Add from link** and paste it.
3. For a model outside the catalog, choose **Check compatibility**. The preview shows its download size and whether coding apps can use tool calls. Choose **Download** to install the reviewed version. You can also choose **Download** directly on a card.

For **Inkling 2 Mini**, check the download size on its model card, download it, choose **Use this one**, and open **Chat**. In **Everyday Chat**, Inkling chooses whether to think before answering; switch to **Thinking mode** to always think step by step. To ask about a screenshot or photo, choose **Add vision · 639 MB** on its model card. When **Sees images** appears, attach the image in Chat and ask your question. Choose **Remove vision download** in the card’s **…** menu to keep just the text model.

Inkling shares its 2,048-token limit between your conversation, images and reply. Crop a screenshot to the area you want to read, especially when the text is small.

The publisher’s page can match a different download repository, such as an MLX conversion for Gemma or a GGUF download for Inkling. The dialog shows the exact repository before you download. For a file or revision link, choose **Check** to inspect the repository’s default version. For models outside the catalog, paste the public MLX conversion with complete safetensors weights and a chat template. Localist checks the architecture against its bundled text engine. An imported model appears under its repository ID in compatible coding apps after installation.
The app pins the revision and checks the downloaded files. Choose **On this Mac** to see downloads and installed models. **All models** keeps each card in place as you download or remove its files.

Your models are kept in the **Localist Models** folder in your home folder. To open it, click
the gear in the menu and choose **Show Models Folder**.

If a download stops, choose **Resume**. Localist keeps what already arrived and picks up from
there.

## The gear menu

- **Open Localist** opens the window.
- **Settings** opens the Settings page.
- **Open at Login** starts the menu bar app when you log in. Your apps can still use Localist
  without it, because the background part runs on its own.
- **Restart Localist's Service** restarts the background part. A model in memory is put to
  sleep.
- **Show Models Folder** opens the folder in Finder.
- **Help**, **Privacy**, **Use with Coding Apps** and **For Developers** open these pages.
- **Quit Localist** closes the menu bar app. The background part keeps serving your apps.

## Troubleshooting

**"Allow Localist to run in the background."** Choose **Open Login Items** and turn on
Localist in System Settings ▸ General ▸ Login Items & Extensions.

**"Localist isn't running."** Choose **Try again**. If that doesn't help, choose **Restart
Localist's Service** in the gear menu.

**An app says the model isn't downloaded.** That app asked for something your model can't do,
such as reading images with a text-only model. Pick a model that can.

**Answers are slow.** Check the Heat tile. When your Mac is hot, it slows down to cool off.
Closing heavy apps (video editors, games, lots of browser tabs) also gives the model more room.

## Removing Localist

1. Turn off **Open at Login** in Localist's gear menu. Quit Localist, then turn off its
   background service in System Settings ▸ General ▸ Login Items & Extensions.
2. Drag Localist from Applications to the Trash.
3. To remove downloaded model weights and partial downloads, trash **Localist Models** in your home folder.
4. In Finder choose **Go ▸ Go to Folder**. Trash `~/Library/Application Support/Localist`
   to remove saved chats and their attachments, `~/Library/Caches/Localist` to remove
   conversation caches, and `~/Library/Logs/Localist` to remove the service log. If present,
   also trash `~/Library/Caches/app.localist.mac` and `~/Library/Caches/app.localist.mac.service`
   for app, updater and service request caches.
5. To clear saved preferences, run `defaults delete app.localist.mac` and
   `defaults delete app.localist.mac.service` in Terminal. An absent domain has nothing to remove.
   Empty the Trash when you're ready to permanently remove the files you moved there.
