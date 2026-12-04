# Localist Privacy

Localist runs AI models on your Mac so that what you write stays with you. This page describes
exactly what it does with your information, and what it doesn't do.

## What stays on your Mac

Everything you type into Localist stays on your Mac. So does every answer, and anything other
apps send it, images included. None of it leaves.

There's no account, no analytics and no crash reporting. Nothing about you or how you use
Localist is collected.

## When Localist goes online

Only to download the models you choose. They come from Hugging Face, where their makers publish
them. The download asks for the model's files by name and identifies itself as Localist. As
with any download, Hugging Face can see your Mac's internet address.

And once a day, to see whether there's a new version of Localist. It reads a small list of
releases from GitHub, where Localist is published, and downloads a new version from there when
there is one. The check sends nothing about you or your Mac beyond what any download does:
GitHub sees your Mac's internet address and that it's Localist asking. Every update is checked
against the developer's signature before it's installed. You can turn off automatic installs in
Settings. New versions are also posted on the
[releases page](https://github.com/tmanish/localist-releases/releases).

## Who can use Localist

Only apps running on your Mac. Localist can't be reached from other computers on your network,
and the websites you visit can't use it either, not even ones open on this Mac.

For now, any app on your Mac can ask Localist questions without asking you first. Only
the signed Localist app can change settings or manage model downloads through the bundled
service. macOS checks the signatures of the app and service before they exchange a private
connection. Connected apps shows the names other apps supply with their requests. Approval
for individual apps is planned.

## What Localist keeps on your Mac

- **Your models** (and any custom adapters you train on your Mac), in the Localist Models folder in your home folder.
- **Your choices**, such as Open at Login and the settings in Settings.
- **Your chats** from the Chat page (the last 30 by default, or 10, 100, 500, or Unlimited in Settings), so they're still there after a restart. Transcripts and content-addressed image attachments live in `~/Library/Application Support/Localist/Chats` (`0600` user-only permissions). Use **Temporary chat** (`⇧⌘N` or the eye icon in Chat) to chat without saving to history or memory, or turn off **Keep my chats** in Settings to delete saved transcripts and their attachments. Localist reports an error if it cannot remove the files.
- **Your long-term Memory**, when **Memory** is turned on (on by default), in `~/Library/Application Support/Localist/Agent` (`0600` user-only permissions): past Chat messages, pinned notes, attached document excerpts, downscaled picture copies with on-device Vision text and local captions, and search vectors so future chats can recall what you worked on. Turn **Memory** off in Chat or Settings to pause saving and recall, forget individual recalled items from any reply, or choose **Forget all…** in Settings ▸ Memory to wipe the memory store completely.
- **Your Collections and study items** from **Teach your model**, in `~/Library/Application Support/Localist/Collections` (`0600` user-only permissions): indexed passages, tables, file bookmarks, study items, and trained adapters derived from sources you explicitly add. Removing a source or collection deletes its indexed passages immediately. Custom models trained on your sources are private to Localist unless you turn on **Share with coding apps** for that model.
- **A short log** of what Localist's service did: models woken and put to sleep, downloads, errors. It never contains what you or your apps wrote, or any answer.
- **A cache of recent conversations.** When a model goes to sleep, what it worked out for recent text conversations (from connected apps and from saved Chat threads while **Keep my chats** is on) is saved in `~/Library/Caches/Localist`, with your user account's file permissions, so the next message doesn't make the model read everything again. Entries expire after 24 hours, are pruned on startup and writes within a 2 GB cap, and are deleted immediately when you delete a chat or clear saved chats. Menu-bar questions and Temporary chats keep their cache in memory only and never write it to disk.
- **Recent activity**: which apps asked, how quickly the model answered, and what Localist did
  on its own. It's kept in memory only, so it's gone when Localist's service restarts.

Questions you ask in the menu bar are kept until you choose **New question** or quit Localist,
and are never saved to disk. So that follow-ups start faster, the model may also hold a recent
conversation in memory for a while.

To remove everything, see "Removing Localist" in Help.

## Questions

If something here is unclear, [open an issue](https://github.com/tmanish/localist-releases/issues).
