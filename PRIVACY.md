# Smart Trader – privacy policy

Effective since 2026-11-27, for the browser extension. The same text in three languages: [English](#english) · [Українська](#українська) · [Русский](#русский).

---

## English

**Effective date:** 2026-11-27 · **Contact:** ggggggdev@gmail.com

Smart Trader adds trading tools to Steam pages: trade offer summaries and item prices, faster accepting of the offers
you choose, inventory and Community Market helpers, trade history summaries, partner reputation checks, phishing and
scam warnings and desktop alerts. This policy describes every piece of data the extension handles, where it goes and
how to delete it. It matches the extension's code; if the code changes what it does with data, this policy and the
in-extension notice change with it, and the extension asks for your agreement again before doing anything.

### 1. Nothing happens before you agree
After installation the extension shows a data notice. Until you press "I agree", nothing runs on Steam pages and no
request is sent; only the installation's own service state is stored (which optional services are on, diagnostic
counters), with no personal data.

### 2. Data kept on your computer
Stored in your browser on this computer — in the extension's storage (`chrome.storage.local`) and, for the
bigger caches, in the Steam sites' own IndexedDB (see after this list) — never sent to us or anyone:
- your Smart Trader settings and the state of its panels and tours;
- item marks and the notes the tools keep about items;
- trade links you save (they contain the partner's trade link token and, once read, the partner's nickname and avatar
  address) and your own trade link (with your nickname and avatar address);
- summaries and caches built from pages you opened: trade and inventory history summaries, item descriptions,
  Community Market prices, partner reputation results, friends lists, records of offers you accepted (with the
  partner's nickname), the store cart history; the prices of keys, tickets and gems last read from the KEYS.LAND
  Telegram channel (six prices, the post's number and time, when the page was read and why the last read failed, if it
  did: a week at most);
- your own nickname per account (a day), so that a desktop notification can carry it as its title; the items of the
  trade offers you sent from this browser (names and pictures; 60 offers per account, 5 accounts, 15 days at most), so
  that the notification of such an offer's acceptance can name them;
- the ids of your own items that are in your active trade offers (each item's game, context and item number only: no
  names, no offers, no partners), for 90 seconds, so that a trade window or your own inventory page opened right after
  can mark them "in trade" without asking Steam again; in its place, after an offer is sent, accepted, declined or
  cancelled from this browser, only the time of that, and, for 5 minutes after a read of that list brought nothing,
  only its time, your account's SteamID64 and a word for why;
- the listings you put up for sale that still wait for your confirmation (the Steam Mobile app or e-mail), so that
  the selling tools never list those items again; each is kept for a week at most, with its listing's number on Steam
  (so that its item is free again as soon as that listing is cancelled);
- what the card set tools read from your own Steam badges: the sizes and card lists of the badges' card sets, your own
  badge levels and how many copies of each card you own (kept with a one-way hash of your account, so another account
  signed in on this browser never sees them), and your account level and XP; another profile's badge levels are kept
  only while its page is open, never stored;
- the choices you made in the extension's options (optional services, sound);
- whether the tools on backpack.tf's pages may run: one yes / no that Smart Trader's code on Steam's pages copies
  from its settings ("backpack.tf pages" and the game switch "Team Fortress 2"), so that the extension's background
  part loads those tools on backpack.tf only while both are on;
- your pricempire API key, if you set one on the extension's options page (never on a website): kept in the extension's own storage apart from the settings (its own database, which no web
  page and no part of the extension running in a page can read), never handed to Steam's pages, sent only to pricempire
  (section 5) by the extension's background part;
- your steamapis.com API key, if you set one on the extension's options page (never on a website): kept in the extension's own storage apart from the settings (its own database, which no web page and no part of the extension running in a page can read), never handed to Steam's pages, sent only to steamapis.com
  (section 5) by the extension's background part; and, on this browser only, how many requests went through it (this
  month, today) and their usual time;
- what the Phishing and scam protection (its own tab in Smart Trader's settings; an experimental feature, off by
  default: nothing in this item is read or kept until you turn one of its checks on; each check is its own switch) needs to
  notice a change, as one-way keyed hashes only (fingerprints made on this computer with a random key of this
  installation; the data cannot be read back from them): the sessions and devices of your account's authorized devices
  list and your account's e-mail, phone and Steam Guard lines; the trade offers sent from this browser (15 days at
  most); the offers you cancel on Steam's offers pages (15 days at most, so that a cancel of your own is never taken
  for a phishing sign); the sessions, offers and chat partners you marked with "Yes, it was me" or "Different person"; the sessions
  and offers an alert was already raised for (so that it is not raised again at every check: a device alert closed
  with × comes back a day later while it is still true); besides them, the times of its automatic cancel tries (for
  the limit of 5 an hour), how many items your own inventory has on Steam's server per game (counts only, no item), when
  the check of your offers started for your account, the keyed hash of the partner of an offer this browser is sending
  (10 minutes), your own offers cancelled elsewhere (as hashes, 40 minutes), the cancels still queued and which tab leads
  a check. The words of an open security alert (a device's name and place, a trade partner's SteamID and nickname, the
  ids of the offers it is about) are kept only in that alert, until you answer or close it, for 24 hours at most; a chat
  impostor alert keeps as its words the two nicknames it compared and the chat partner's SteamID, the same way. With
  the offer watch off, the protection keeps the background offer watch running for its trade check, with that
  watch's usual records: your account's SteamID with its offer counts, and the ids of the accepted sent offers it has
  read. The web chat's friends list and its open one-to-one chats (names, the names you gave your friends, avatars; group chats
  never) are read on your computer while the chat page is open and are not stored beyond the words of an open alert
  (above). Your Incoming and Sent offers pages,
  read for the hidden sent offers check and the trade items check (the items of each offer),
  are compared with what the page shows in memory and not stored (their offers, partners, items and item games are not
  kept; only an alert one of the checks raises keeps, as its words, the ids of the offers it is about — 10 at most — and,
  for a hidden offer not sent from this browser, its partner's SteamID and nickname, until you answer or close it, 24
  hours at most). None of it is sent anywhere, except the notification's own text to your own Telegram bot, when you turn it on (section 5);
- (the browser extension only) while Phishing and scam protection → "Warn before opening outside links …" is on: the list of sites that public lists name as phishing, scam or gambling sites, downloaded from our server (section 5) and kept in the extension's own database with its tag, its time and number of sites, when it was downloaded and last tried, and the word of the last failure, if any; nothing about you. A link you open through Steam's "Leaving Steam" page is checked against it on your computer by its host name only, and nothing of that check is kept or sent. The list stays until a newer one replaces it; "Delete all Smart Trader data" deletes it;
- the last key-in-refined rates read from our server (two numbers, their times and the relay's tag) and the key price read from a backpack.tf page you opened, with its time; nothing about you;
- while Reputation → "steamrep.com" is on: SteamRep's last list of banned profiles, downloaded from our server (section 5), with its time and tag; nothing about you. A profile is checked against it on your computer; "Delete all Smart Trader data" deletes it;
- the value of your own inventories shown next to the wallet balance, per account (three at most): the
  price source, the totals, the item counts and when — never an item, a name or a list, kept under the account's
  SteamID;
- Steam's own exchange rates of the currencies in use (your wallet's and the one chosen in "Show prices
  in"): each rate with the time it was read, the market id of the reference item it was read from and, after a failed
  read, its time and how many failed in a row — nothing about you; a rate is used for a week at most, "Clear price
  cache" (General → Tools) deletes them;
- for the blinking button in Steam's header, per account under its SteamID: the ids of your sent trade
  offers that await your confirmation in the Steam Mobile app or by e-mail (100 at most, each 15 days at most) and the
  times of the offers sent from this browser in the last hour (20 at most); removed while that button's setting is off;
- for the item counts in Steam's header, per account under its SteamID (three accounts at most): besides
  each inventory's count and when it was read, the trades on hold whose items those counts wait for (the offer's id,
  when Steam ends the hold and which of your inventories — game and context numbers — its items come into; 50 at most,
  each until a day after its hold ends) and the time of the newest trade seen on your own trade history or offers
  pages — counts, ids and times only, no item names;
- Quick accept's pace: how many milliseconds per item Steam took in the clean accepts of 20 items or
  more in this browser (the last 10 per game and of all games), for its countdown and its longer waits while Steam is
  slow — numbers only, no offer and no account;
- when the sales notifications of the Notifications tab are on ("Sales on the Steam Market", off unless
  you turn them on), one record for the browser's account, under its SteamID (a different account signed in starts it
  over, telling nothing of the one before): the newest sales of your own Steam Market listings this browser has seen and
  not told you of yet (the item's market name, what the buyer paid and what you received with Steam's id of their
  currency, the sale's time — for the newest 12; for older ones only their count and the totals per currency, with the
  oldest one's time), the time of the newest event of your market history (a listing created or cancelled, a purchase,
  a sale) with Steam's listing and purchase ids of that second's sales only (to count each sale once), and the times of
  the last read of your market history and of the last notification — for the one notification per period; nothing
  about the buyer; turning the notifications off leaves it as it is, "Delete all Smart Trader data" deletes it;
- for Steam's wallet limit (Steam takes no listing that would bring your wallet balance and your
  listings over it): the total of your own listings (their number, what the buyers pay and what you receive, in
  hundredths of your wallet's currency, and when they were counted), one record for the account signed in, under its
  SteamID (another account or currency starts it over). Your wallet balance, the funds on hold and Steam's limits are
  read from the page each time a listing is checked, or from Steam's wallet request named in section 4 (its answer
  stays in that page's memory until the page is closed); they are not kept, not written to the diagnostic log and not sent;
- the addresses of the games' icons (CS2, TF2, Dota 2 and Steam's own) as Steam's own page data names
  them, checked to be addresses of Steam's pictures, so that the settings' tabs show them; nothing about you;
- how many trades you had with each trade partner and the days of the first and last one, kept as
  one-way keyed hashes of the partner's SteamID with counts and days only (no names, no items), per account (five at
  most, 2,000 partners each), together with keyed hashes of the newest 4,000 trades (of the offer's id, or of the
  partner with the minute of the trade) and their days, to count each trade once, and how far the trade history was
  read, built from the trade history pages you open, the offers you accept and your sent offers the offer watch reads
  as accepted; the Phishing and scam protection shows "No trade since <date>" on an offer from a
  partner not in it. Nothing is sent anywhere; "Forget partner history" (Smart Trader's settings → Phishing and scam
  protection) deletes it;
- your own item prices set in the Price editor (Smart Trader's settings → Price editor): per row the item's market
  name and the name shown, its game, Steam's picture path, for a price of one exact item ("This item") that item's id,
  the price and its currency, when it was set and whether you ticked "Protect from selling" for that row; with them
  the list of your own inventory's games for the editor (names and item counts), under your account's SteamID64
  (another account's list reads as empty), 5,000 rows at most, in the `ct-cache` database of steamcommunity.com
  (below), with a small count of them and of the rows ticked "Protect from selling" in the extension's storage so
  that your other Steam tabs see a change and Smart Trader lists nothing for sale before it has read the ticked
  rows. Smart Trader shows them instead of the market's prices and, while "Use my own prices from the Price editor"
  is on, sells at them; it does not list on the Steam Market an item of a row ticked "Protect from selling" (a row
  "By name": any item of that name), whether that setting is on or off; they are never sent anywhere. The Price
  editor's "Delete", "Remove missing" and "Clear all" delete them, and so does "Delete all Smart Trader data";
  "Clear item info cache" and "Clear price cache" leave them; a settings backup file you export holds them too;
- the items you ticked "Notify me when it becomes tradable" in their card in your inventory: the game, the item's
  id and the date Steam gives, under your account's SteamID64, 200 items at most, so that you are told when the date
  comes; an item is removed once you were told, when it leaves your inventory or when you untick it; nothing is sent
  anywhere (the notification itself goes to your own Telegram bot only if you turned it on and ticked that kind,
  section 5);
- when Smart Trader last told you, in Steam's header and in the trade window, that Steam gave no web token (section
  3): those two times and nothing else, so that it says so at most once a day;
- for the AI assistant (section 5): its conversation (the messages you typed, its answers, their times and cost estimates, and a summary of the older part), only while the assistant is on, in the extension's own database for 7 days while "Remember conversations" is on (on by default), otherwise in the browser's memory until it closes; "Clear chat" deletes it at once, and it is deleted when either switch of the assistant is turned off (its card on the options page or "AI Agent" in Smart Trader's settings); the day's cost estimate (one total for this computer's day, added to after each answer; a new day starts it over), the daily limit you set on the options page (kept only once you change it; $1 a day otherwise) and your Claude API key (section 3): these three stay when a switch is turned off, until you press "Forget the key" (the key) or "Delete all Smart Trader data" (all three);
- your answer to the data notice and your acceptance of the License Agreement: only its version, the time and your
  choice about automation (auto accept, auto-cancel), with no account data; the extension's options page
  (Overview) shows them in a diagnostic line under the data notice with the state of the optional services and the
  extension's id, together with counts kept only in the browser's memory until it closes: how many times the notice
  was shown since the browser started and why, and how many reads of the extension's storage failed.

The bigger of these records are not in the extension's storage but in the Steam sites' own IndexedDB in
your browser (a database named `ct-cache` of steamcommunity.com, and of store.steampowered.com when the store's pages
use these caches): the item descriptions (on a Steam page in a language other than English with the English ones of
section 4: at most 20,000 item classes there, 5,000 otherwise; an English one is asked again after 30 days), the
Community Market prices and the order books' prices, the card sets and badge levels, the items of the offers you sent,
the partner history, the Quick accept timing log (offer ids only as short codes), the item names the header's settings
suggest and the Fear & Greed index's history of the order book of each item page you open (the time,
the numbers of listings and buy orders, the spread and the index: one row an hour for 7 days, one a day before them, 30
days and 500 items at most); also one copy of your own My listings (each listing's number, the item's
name, game and picture, the two prices and the listed date as Steam showed them, kept with a short code of your
account, not the SteamID itself; shown only if under 24 hours old; written only after Steam's pages of a list of 300
listings or more have all been read), so that the next visit shows the list at once while Steam's pages load; and the
answers of Steam's reads for the price check of My listings (10 minutes) and the price histories the selling tools
read (15 minutes), public market numbers only. None of it is sent anywhere. The copy of your own listings kept for the
quick display of My listings is deleted when you next open My listings if it belongs to another account, another
wallet currency or another Steam language, is too old or is no longer used; on the next Steam Community page you open
once it is older than 24 hours, the feature is turned off or a cache was cleared; and when you open a market page
signed out. "Clear item info cache" (the descriptions, the card sets and levels, the suggested names) and "Clear price
cache" (the prices and the Fear & Greed history), both of them also the copy of My listings, in Smart Trader's
settings → General → Tools, and "Forget partner history", delete them; "Delete all Smart Trader data" on
the extension's options page deletes this database too, with Smart Trader's other databases on Steam's sites (section
8). With "Check whether my own listings of the same item are already the cheapest" on, this database also keeps the
prices at which Smart Trader listed each item (the game, the wallet currency, the item's name, the buyer's price, the
number of items and the time, with the same short code of your account; 30 days and 5,000 items at most), so that a
bulk sale does not list under your own listing; "Clear price cache" deletes them and they are never sent anywhere.
For the Steam inventory's order by gems ("Gems: most first" or "Gems: fewest first" in the "Sort" list), this
database also keeps Steam's gem values of the item types found in that inventory: the numbers of the game, of the
item type and of the border with the number of gems one such item turns into, and when they were read (Steam's value
of an item type: no item, no item id and no account). They are read from Steam only while the Steam inventory is
shown in that order, once per item type, by the same request to Steam that reads an item's gem value before you turn
it into gems, and kept so that the next visit has the order at once: a value is used for 7 days, 60,000 item types at
most are kept, and the older values and the ones over that number are deleted the next time an inventory page opens
with that order chosen. "Delete all Smart Trader data" deletes them; "Clear item info cache" and "Clear price cache"
leave them; they are never sent anywhere.
Your own prices of the Price editor (above) are in this database too.
For Smart Trader's own lists on Steam's market pages (section 4), this database also keeps Market Classic's lists of each game's most popular items as Steam's market search answered them (names, pictures, quantities and Steam's own price texts: public market data, nothing about you; 10 minutes) and the market ids (item_nameid) of the items Steam's multisell page names, so that an item page can show its order book in another currency (public numbers that never change; 5,000 at most, with no age limit); the copy of My listings above is kept in parts of 500 rows, and only the parts that changed are written again. The extension's storage keeps a few small values for these pages: whether each list's "Stacks" box is on, whether My listings and the history show Smart Trader's list or Steam's page, whether the market home page's own list of games is unfolded, your wallet's fee constants (its currency, Steam's fee, the game's default fee, the market's minimum and the price step, with the time they were kept and whether they came from a page or from Steam's wallet request `steamcommunity.com/market/userbillinginfo` (section 4), for up to 3 currencies; never a balance) and the way Steam writes a currency, the market addresses Steam answered with its page instead of data (so that they wait before they are asked again, with short marks of your account and session, never the session itself), and when Steam's market list last changed. None of it is sent anywhere; "Delete all Smart Trader data" deletes it. While Smart Trader removes or cancels your listings, or the inventory's bulk sale lists them (section 4), the extension's storage keeps one small record of that run in this browser (its kind, how many listings it has, how many are done, whether it is paused and when, and a random word that marks its tab: no listing, item or account), so that another Smart Trader tab waits for it and a page closed in the middle can say how far it got; the run's end deletes it, and a record older than 7 days is no longer used and is deleted when Smart Trader next looks at it. While Smart Trader relists your listings by taking them off the market and listing them again ("Relist (remove and list again) with Smart Trader's buttons"), it keeps a journal of that run in this browser, in a database of its own of steamcommunity.com (`ct-journal`), written before each step, so that a page closed in the middle can tell you which listings were taken off the market and not listed again: one entry a listing, under a short mark of your account, with its game and context numbers, its item's id and the listing's number on Steam, the item's market name, how many units it has, the old and the new price of a unit with the currency, its state (being removed, off the market, being listed, not clear) and, once listed again, the units sent and the new listing's number; for an item of which your inventory has several units of one name, also the ids of that name's items in your inventory from before the run's removals (up to 100 in the entry; more are kept once a run and name in a record of their own, 50,000 ids at most in a run), so that the unit that comes back can be told from the ones you kept. With it the extension's storage keeps one small mark of the unfinished run (how many listings it planned, the run's id and time, a short mark of your account and a check code that tells the journal's own entries from ones a page script wrote: no listing, item or price). An entry is deleted as soon as its listing is listed again (or turns out never taken off the market), by "List again" and "Check now" on the line the next market or inventory page shows once its item is listed again or sold, by "Forget" there, and after 14 days at most; the run's records of the names and its mark go with the run's last entry; 250 entries at most. "Clear item info cache", "Clear price cache" and the caches' own trimming leave the journal; "Delete all Smart Trader data" deletes it (section 8). Nothing of it leaves your browser: it is never sent, never written to the diagnostic log and never put in a settings backup. When Steam applies another price than the one a price change in place sent, the extension's storage keeps that listing's number, with a short mark of your account, for 30 days at most (50 at most; no item and no price), so that Smart Trader does not send that listing's price again on its own in any tab; and when Steam answers that a listing's price cannot be changed in place now, it keeps the time of that answer for 15 minutes (nothing about the listing).

A few page features also keep small values in the Steam site's own storage in your browser (`localStorage` and
IndexedDB of steamcommunity.com or store.steampowered.com, for example the market price caches of the selling tools,
and the price lists of the price sources you turned on: item names with their prices and counts, nothing about you;
also one list of CS2 prices (the Steam Market and five marketplaces) that the keys.land relay hands over from cs2.sh, kept 60 minutes by default ("cs2.sh list: ask again after" in the CS-2 tab), item names with prices and counts and nothing about you, deleted by "Clear" in Price providers; also the marketplace ids of CS2 items (Buff, Youpin, C5GAME) for the links in the item card, one file from the same relay kept 24 hours, nothing about you, deleted by the same "Clear";
the record of a marketdb.info price list also says where it came from (our price server's copy or marketdb.info itself), and after a failed read of our server its wait is kept (its end, the reason and how many network failures came in a row), nothing about you;
while a blur for streams is on, which of the three is on — the wallet, names, avatars — so that it holds
from a page's first frame), as Steam's
pages do themselves. "Delete all Smart Trader data" deletes these
IndexedDB databases as well (section 8); the few `localStorage` values stay until you clear that site's data in the
browser. One setting also writes one of Steam's own preference cookies, as Steam's own button does: "Skip the store's
age check" (Steam store, on by default) writes `birthtime` on store.steampowered.com, a fixed date of birth
(1 January 1980) that answers the store's age check. Steam reads it with its pages; it holds nothing about you and goes
nowhere else. Steam has retired its classic market pages: the setting that wrote Steam's `bMarketOptOut` cookie for
them is gone, and the one an earlier version of the extension wrote is removed once.

### 3. Your Steam session and tokens
While you use Steam pages, the extension's page code uses the session id and the web token that the open Steam page
itself holds, and the trade link tokens of trade links. They are used **only** in requests to Steam
(`steamcommunity.com`, `store.steampowered.com`, `checkout.steampowered.com`, `api.steampowered.com`), exactly as the
Steam page would use them. The session id and the web token are never stored by the extension and never passed to its
background part.
A Steam Community page that comes without its web token gets one through the extension instead. First the background
part reads the web token that your Steam Community sign-in already carries: the one cookie `steamLoginSecure` of
`steamcommunity.com`, read in the browser with the permission "cookies" (the browser shows no warning for it), from
the cookies of the tab that asks (an incognito tab's own only, never those of another window's profile): to find them,
it asks the browser for its list of cookie stores (`chrome.cookies.getAllCookieStores`: the stores' ids and their
tabs' numbers, no cookie), and a tab that list does not name gets no cookie read at all. Through this permission no
other cookie is read, and none is written or removed; apart from it, Smart Trader's page code only writes Steam's own
preference cookie `birthtime` for one setting and removes once the `bMarketOptOut` cookie an earlier version wrote, as
section 2 says. From the `steamLoginSecure` cookie the background part takes only the token, and only one for that same
account, for Steam Community, that does not run out within 5 minutes. Without one, it asks the Steam store for its
token (`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, the request Steam's own store pages make) with your
store cookies. Either token is kept only in the memory of Smart Trader's content script in that tab, the part of the
extension that Steam's page and the other scripts on it cannot reach: Smart Trader's code in the page gets a stand-in
that is worth nothing outside the extension, and the content script itself makes that code's requests to
`api.steampowered.com` that section 4 names, with the token, only for the account the page shows. The token is never
stored, written to the diagnostic log or sent anywhere else; it is asked anew when it runs out or Steam refuses it.
Without a token, the trade window and the sent offers button in Steam's header say so (open the Steam store once, then
reload the page; or, when the browser is signed in to another Steam account now, reload the page) instead of showing
nothing; the trade window's line and the button's short note come at most once a day.
Trade link tokens are stored only inside the trade links you keep (section 2). None of them is ever
sent anywhere else: the extension's background part refuses any request to a host that is not Steam's that looks like
it carries one.

Your own Telegram bot's token (only if you set one up, section 5) is not a Steam token: it is kept only on this computer, in the extension's own database, typed only on its options page, and sent only to `api.telegram.org`, in the address of the bot's own requests, as Telegram's Bot API asks for it. It is never handed to a web page, never written to the diagnostic log, never put in a settings backup and never synced to another computer.

Your own Claude API key (only if you save one, section 5) is not a Steam token either: it is kept only on this computer, in the extension's own database, typed only on its options page (which shows only its start and end), and sent only to `api.anthropic.com`, as the header of the assistant's own requests. It is never handed to a web page, never written to the diagnostic log, never put in a settings backup and never synced to another computer.

### 4. Requests to Steam
The tools read the Steam pages you open and ask Steam for more of the same (more history, item descriptions, prices,
offer states) with your Steam session, as the page would. On a Steam page in a language other than English they also
ask Steam for the English description of a TF2 or CS2 item class whose lines they cannot read in that language (at
most 200 a page visit, in the background; kept with the item descriptions of section 2 and asked again after 30
days); this goes only to Steam. While the sales notifications of the Notifications tab are on, one tab
of the browser reads your own Steam Market history (`steamcommunity.com/market/myhistory/`) with your Steam session once
per the period you chose (15 minutes by default), for the newest sales of your own listings; nothing is sent to anyone, except the sale's notification to your own Telegram bot, when you turn it on and tick that kind (section 5).
The card set tools read your own badges' details from Steam
(the card sets, your levels and XP), and a public profile's badge pages only when you ask for that profile's levels.
Crafting badges from card sets is a change on your account: it is sent to Steam (one craft at a time) only after you
have seen the plan — the games, the sets and the XP — and confirmed it; it can be stopped at any time. The other
changes on your account are sent to Steam only when you start them: accepting the offers you choose, putting items up
for sale on the Community Market (after the review of the prices, or — when you choose "Sell as prices come in" after
its warning — each item as soon as its price has been read) or taking listings down, turning items into gems and
opening booster packs. The first exception is auto accept (off by default): after your separate consent (its own box,
"Allow automatic acceptance of incoming gift trade offers", unticked until you tick it) and once you turn it on, it accepts, on its own, incoming offers in which you give nothing. The
second exception is the auto-cancel of the Phishing and scam protection ("Off" by default): it needs the
same consent to automation (without it the setting reads "Off"), and once you choose "Only on phishing signs" or "All
not sent from this browser" it cancels, on its own, trade offers sent from your account but not from this browser —
one request to Steam per offer, at most 5 tries an hour (a try that fails counts too); an offer sent from this browser
is never cancelled, nor one already on trade hold or under Steam's trade protection (everything you give
in it a Counter-Strike 2 item) while "Do not auto-cancel offers already on trade hold (escrow) or under trade
protection" is on (on by default). The protection's checks only read, with your Steam session: your account's authorized devices list
(`api.steampowered.com`, with the page's web token, every 20 minutes by default, from one tab) and, every third time,
the Security & Devices page (`store.steampowered.com/account/authorizeddevices`) for the e-mail, phone and Steam Guard
lines (read from an open `store.steampowered.com` tab; while none is open, these lines wait); your sent offers, with
the background offer watch's own requests (its counts; its sent list when those counts move and at most every 5
minutes while one of your sent offers is waiting — with the offer watch or its notification of accepted offers
off, these list reads are made for this check; for an alert about such an offer, one read of its partner's public
Steam profile — and, on a phishing sign, of the cancelled offer's partner — for the nickname the alert shows); your own
inventory from Steam's server, to compare with what the inventory page shows — when you open your
inventory (at most once every 6 hours by default; about one request per game and item category) and, in between, its
totals alone from one tab; your own sent offers page (`steamcommunity.com/…/tradeoffers/sent/`, the address you have open),
when you open it or the window of an offer you sent — at most one request a minute from one tab, its answer used for 5
minutes —, only to compare it with
what the page shows (an offer that something in your browser hides); your own incoming offers page
(`steamcommunity.com/…/tradeoffers/`) the same way, when you open it or the window of one of your offers, only to compare
the items each offer shows with Steam's own record of it (items painted into an offer or hidden from it); before
auto accept takes a gift, that offer's own page (`steamcommunity.com/tradeoffer/<id>/`), once per try,
only to confirm in Steam's own record of that offer that you give nothing in it. The web chat's friends and dialogs are read in
the chat page itself, with no request to Steam's servers apart from loading the avatar pictures of look-alike pairs
from Steam's picture servers (avatars.fastly.steamstatic.com or the chat page's own avatar host), as the page loads them, without cookies or referrer. The
background part asks Steam's public store API (`store.steampowered.com/api/appdetails`, `/api/packagedetails`) for
prices and pictures of games and packages without your cookies, and, for the inventory check only, reads your own
inventory (`steamcommunity.com/inventory/…`, nothing else) with your Steam cookies, so that no script of the page can
see or change the answer: the browser adds the cookies itself; the background part neither reads nor keeps them,
follows no redirect and sends them to no other address. The extension's background part also reads your sent trade
offers page and your incoming trade offers page on steamcommunity.com and, before auto
accept takes a gift, that offer's own page `steamcommunity.com/tradeoffer/<id>/`, once per try (those
addresses, no other), the same way, only to compare them with what the page shows — of an offer's own page the page
gets only Steam's record of that offer (its items' numbers, the partner's account id (SteamID64), the offer id and the
trade hold days the page names: what the page already shows), never the page itself; for a gift auto accept takes,
this one read also stands in for the page's own read of that offer's page; nothing is stored.
For a steamcommunity.com page that came without its web token, the background part also reads the store's token request
(`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, that address alone, at most once in 10 minutes on a page)
with your store cookies, the same way (no redirect followed, the cookies sent to no other address), and gives the token
alone to Smart Trader's content script in that page, never to the page's own scripts (section 3); nothing is stored.
The inventory value next to the wallet balance reads your own inventories (TF2, CS2, Dota 2, Steam; Rust when your
price source prices it) from Steam with the page's own requests, from one tab, on a click on Σ or, set to
"Automatic", by itself every 30 minutes, never while a trade is being accepted or sent. Item pictures come from
Steam's image servers. While a currency other than the US dollar is in use (your wallet's, or the one
chosen in "Show prices in"), Steam's own exchange rate is read from the Community Market: the order book of one
reference item (the TF2 key, else the Sack of Gems, else a CS2 case) in US dollars and in each such currency
(`steamcommunity.com/market/itemordershistogram`, with your Steam session, as the item's market page asks for it),
in the background about once a day for the whole browser, at most a few times a day after a failure (the wait doubles
up to a day), and the reference item's market page only when its known id has no order book; marketdb.info's daily
rates (section 5) stand in until then.
An item's order book in another currency than your wallet's is one more request to Steam's own order
book in that currency, when you pick it. The item counts in Steam's header (keys, tickets and gem sacks by default) are
read from your own inventory (Steam's inventory endpoint, with your Steam session) at most every 15 minutes by one tab
and when you open your inventory page, and once about 20 seconds after a trade Smart Trader sees
(several trades close together: one read; for a trade accepted elsewhere, one list of your incoming offers and one
request per trade for its items, three at most). Before a sale, a quick sell or a relist, the selling
tools count your own listings on My listings (`steamcommunity.com/market/mylistings`, with your Steam session, one
request per 100 listings; a count holds for an hour), so that no listing goes over Steam's wallet limit; your wallet
balance, the funds on hold and Steam's limits come from the page itself (section 2) or from Steam's wallet request,
named next. Steam's wallet request (`GET steamcommunity.com/market/userbillinginfo`, with your Steam session; a read
that changes nothing on your account): Steam's new market pages carry no wallet data, and an inventory page's is as old
as the page, so Smart Trader asks Steam for it where it is needed. From the answer it reads only the wallet part
(`wallet_info`): your wallet's currency, Steam's fee, the game's default fee, the market's minimum and the price step
(with the fee's own minimum and base, which are only checked) and, for Steam's wallet limit, your wallet balance, the
funds on hold and Steam's two limits. It is asked: at the start of a bulk sale, of a quick sell and of a sale of several
copies from Steam's sell dialog, at "Continue" of a sale paused at the wallet limit and when Steam refuses a listing of
a sale or of a My listings run (to tell whether the wallet limit is the reason; once a run in My listings); in My
listings, when the relist review window opens, before a run that takes listings off the market and lists them again or
lists again ("Relist selected", "Relist overpriced", "List again"; once more when the page has no session id yet),
before a price change that raises a price, before a run that changes prices or relists when the kept fee constants
cannot be relied on (none kept, kept for another currency, older than 30 days, or not reproducing Steam's own fee
numbers of a listing; once a page view), and when you press "Change price…" on a listing or
"Change price ×N…" on a stack of listings while no fee constants are kept for your wallet's currency. One request at a time, on the turn of the market's reads; an answer less than a minute old is used
again where a new one is not required. Kept from it: only the fee constants (section 2). Your wallet balance, the funds
on hold and Steam's limits stay in that page's memory until the page is closed: they are never stored, never written to
the diagnostic log and never sent anywhere. The settings' game
tabs show the games' own icons, loaded from Steam's image servers on Steam's pages only, at the addresses Steam's own
page data gives. With "Check whether my own listings of the same item are already the cheapest" on, a bulk sale reads the same list
of your own listings before it prices the items (at most 20 requests, only when you have up to 2,000 listings; a
whole read of the last 10 minutes on the same page is used again). While auto accept is on, it looks for new
offers through Steam's Web API with the page's own web token (`api.steampowered.com/IEconService/GetTradeOffersSummary`,
a few hundred bytes, and, when there is something new, `GetTradeOffers` for your active received offers without item
descriptions), and reads the Incoming Offers page only when that answer is missing. The "in trade" marks (on by
default) read your active sent and received offers through the same Web API with the page's own web token
(`GetTradeOffers`, active offers only, with the ids of your own items in them and no item descriptions): in a trade
window when it opens and every 2 minutes while it is open and in view, and on your own inventory page once per page
view, not at all while a list less than 90 seconds old is kept, for 5 minutes after a read that brought nothing or
while Steam asks Smart Trader to wait; never on someone else's inventory. After Steam answers the accept of
a trade of 300 items or more with its own timeout, Steam is asked about that trade once, at the time it needs; on
Steam's error page at the trade offers address, your active sent offers are read once to find such a big offer still
in progress. "Merge split stacks" (for games whose items Steam shows as several stacks of one kind, not the Steam,
TF2, CS2 and Dota 2 inventories) is a change on your account sent only after a count and your confirmation: for each
copy one request to Steam's Inventory Service (`POST api.steampowered.com/IInventoryService/CombineItemStacks`, with
the page's web token, without cookies), with the game, the two items' ids, the amount and your SteamID64; nothing is
sold or traded. On an item page of Steam's market, Smart Trader's panel reads the listing pages you
open past the first ones Steam sent with the page (`steamcommunity.com/market/actions?q=QueryListingsForItem`, the
request Steam's own list makes when you scroll it), and "Remove ticked listings" takes the listings you ticked off, one
at a time, after you confirm. With more than 2,000 listings, My listings loads only the page Steam shows until you press
"Load all listings". Smart Trader's own lists on Steam's market pages (Steam has retired its classic ones) read the same data Steam's own pages read there, with your Steam session, one request at a time at the market's pace and nothing while a list waits in a background tab: your listings (the active ones, those awaiting confirmation and those on hold) from the page's own data, from Steam's list `steamcommunity.com/market/mylistings` (100 a request) or by Steam's own request `steamcommunity.com/market/actions?q=QueryMyListings`; your market history, when you open it, from `steamcommunity.com/market/myhistory` or by `QueryMyHistory`; and the market's search (`steamcommunity.com/market/actions?q=Search`, up to 100 items a request in your wallet's currency) for Market Classic's popular items (one request a game, kept 10 minutes) and, for every game but Counter-Strike 2, for the prices of many items at once that a page needs (at least 2 seconds apart, counted with the other automatic price requests; "Prices of many items at once from the Steam Market search" turns it off). Smart Trader's list of your buy orders reads them, when you open it, by Steam's own request `steamcommunity.com/market/actions?q=QueryMyBuyOrders` (or from Steam's list `steamcommunity.com/market/mylistings`, which carries them too), and an item page names your buy order of that item from the page's own data; "Cancel selected" and "Cancel all" there, while "Cancel buy orders with Smart Trader's buttons" is turned on, send one request to Steam per order (`steamcommunity.com/market/cancelbuyorder`), one at a time after your click. Smart Trader never places a buy order. Smart Trader never confirms a listing and never reads or keeps your mobile authenticator's data: "Market confirmations" only shows the listings that wait for your confirmation in the Steam Mobile app. Smart Trader's buttons that remove your listings (My listings, an item page) or cancel the ones that wait for your confirmation (Market confirmations; in the inventory, a sale's listings and quick sell's Undo) send one request to Steam per listing, one that Steam's own pages send (`POST steamcommunity.com/market/actions` with `CancelSellListing` and the listing's number, or Steam's older `steamcommunity.com/market/removelisting/<number>`), with your Steam session, one at a time at the market's pace and only after your click; one such run in the browser at a time. A cancel first reads the listings that wait and Steam's counts again, and Steam's counts every 30 seconds while it goes on. While your own inventory page shows items whose listings wait for your confirmation, that page reads Steam's list of your listings again by itself (`steamcommunity.com/market/mylistings`, one request of 100, with your Steam session) when it may have changed: when you come back to the tab and when another Smart Trader tab changed your listings; at most once every 30 seconds, never in a background tab and never while a removal, a cancel or a sale goes on, only to tell which of those listings were cancelled or confirmed.

### 5. Optional services
The optional third-party services and sites are all under one box: "Use the optional third-party services and sites" on the page shown before Smart Trader starts, "Allow the optional services and sites" in the extension's options (the same box).
Under it: the price sources marketdb.info, pricempire and the marketplaces' public price files (Market.CSGO and its TF2, Dota 2 and Rust sites, Waxpeer, LOOT.FARM, Lis-Skins), the KEYS.LAND Telegram channel and itempedia.tf's pictures of TF2 Unusual effects, which receive nothing about you or your items; the four reputation sites (backpack.tf, SteamTrades, CSGO-Rep and SteamLadder), which receive the public SteamID64 of a trade partner you look at; and steamapis.com, which receives your own key and the SteamID64 of each inventory loaded through it.
The box is empty on the first run, and "I agree to the License Agreement and the data notice" then accepts the agreement and the data notice only: nothing is asked of the browser and none of these services runs. Ticked, the same button also asks the browser, in one prompt, to allow all of their sites, and the box counts as ticked only once the browser holds every one of them; if you decline that prompt, your agreement is still recorded and these services stay off until you tick the box in the options. When the page asks again after an update, the box is ticked as you left it while the browser still allows every one of those sites, or when the browser cannot tell (then "I agree", with the box left as it is, keeps your services as they were: nothing is asked, turned off or given back); when one of those sites is no longer allowed, the box is empty and a line under it says that you had it ticked — tick it again and the same button asks the browser for them.
Unticking it — on that page when it asks again, or in the options — turns every one of them off and gives their sites' access back to the browser; the browser's own site access settings for the extension, or "Delete all Smart Trader data", take a site's permission back as well.
While the box is not ticked, prices come only from the Steam Market and through the keys.land relay, our own server (KEYS.LAND's prices of keys, tickets and gems, the CS2 price lists it collects from cs2.sh and the TF2 key price in refined, each as the relay's row below says; the relay is allowed from the start and has its own switch in the options), with no Unusual effect pictures, no marketplace price files, no KEYS.LAND fallback and no partner reputation from these sites; Smart Trader's settings on Steam show a red notice with a button to the options, and its button in Steam's header blinks red.
Smart Trader's default settings use marketdb.info prices and Waxpeer's price file (the factory Preset 1), KEYS.LAND's Telegram fallback (when the keys.land relay does not answer), the pictures of TF2 Unusual effects from itempedia.tf and the reputation sites, so ticking the box starts them right away: the partner reputation from backpack.tf (with its tools on backpack.tf pages), SteamTrades (with your steamtrades.com cookies) and CSGO-Rep.
pricempire is asked only once you enter your own API key, the other marketplaces' price files only once you choose them.
steamapis.com is never used by default: only once you choose it as the source of big inventories in the settings and save your own key on the options page.
The lists on that page name each one with its sites, what it receives and when it is asked.
Each one is still asked only while its own setting in Smart Trader uses it: a price source only while it is the price source in its settings
(marketdb.info also while a marketplace is: its exchange rates convert their US dollar prices, and its price lists value
the items the marketplace does not price when "Items the marketplace does not price" is set to "marketdb.info after
Steam's fee and the cash-out fee"). marketdb.info is Smart Trader's default price source: until the box is ticked (and the browser allows its site), Smart Trader takes its prices from the keys.land relay and the Steam Market instead. Smart Trader can use several price sources at once, in order
(price presets, on by default): a source is then asked only while it is a member of the active preset and an item
reaches it — the source above it has no price of that item (the factory Preset 1 is KEYS.LAND → marketdb.info → Steam Market (cs2.sh) → Marketplaces (cs2.sh) → Waxpeer → Steam
Market: Waxpeer's price file only for CS2, Dota 2 and Rust items no source before it has a price for, ahead of the Steam Market, and only while the box is ticked). A trade window also loads ahead of time marketdb.info's price lists of the other
games present in either side's inventory (the setting "marketdb.info: load the lists of"; from idle time, the open
tabs first): the same request as above, only the game id and the time window. They receive nothing
about you or your items: the game, the time window or the marketplace of a whole price list, and pricempire also your
own API key. pricempire works only with your own key from your pricempire account: you set it on the extension's
options page (a key found in Smart Trader's settings is moved there once), it is kept in the
extension's own database on this computer apart from the settings, and the extension's background part sends it only to
`api.pricempire.com`, as the `Authorization` header of its requests, never in an address and never to any other host;
it is never handed to a web page, Steam's included, and never written to the diagnostic log. The keys.land price relay is allowed from the start (its host is installed with the
extension), and Smart Trader asks it only while its prices are on in Smart Trader's settings (KEYS.LAND → "Use
KEYS.LAND prices", on from the start; the KEYS.LAND prices switch turns it off; the one switch
of those prices with any price source, a marketplace included), and for the other lists of its row below as that row says; it receives nothing about you. The KEYS.LAND Telegram channel is the fallback of
those prices: it is under the one box, and Smart Trader reads its one public page only when the keys.land relay did not answer and
"Use KEYS.LAND prices" and its own setting (KEYS.LAND → "When
keys.land cannot be reached, take its prices from its public Telegram channel") are on — at most once in 30 minutes (once a minute while no KEYS.LAND prices are at hand) for
all your tabs together; Telegram receives nothing about you. You can untick the box in the options at any time (every one of them stops), take a site's permission back in the browser's own site access settings for the extension, and turn each one off alone by its own setting in Smart Trader. None of them receives cookies from the extension, except SteamTrades: the SteamTrades request carries your own
steamtrades.com cookies, so the site answers as it would in your own tab (it is needed to pass its bot check); this
happens only while SteamTrades is turned on, only on that one request, and the form tokens of its page are removed from
the answer before Smart Trader reads it. Each of them,
like any website, sees your IP address, your browser's name and version (User-Agent) and the time of the request.

steamapis.com is under the same box, and it is never used by default: it works only
with your own steamapis.com API key, which you set on the extension's options page, and only once you choose it as the
source of big inventories in Smart Trader's settings (off by default). Smart Trader never asks for an API key on a website, in chat or in a trade. The key
is kept in the extension's storage on this computer, never handed to Steam's pages, and the extension's background part
sends it only to `api.steamapis.com`, as the `x-api-key` header of its requests, never in an address and never to any
other host. Smart Trader asks steamapis.com only when you start the load of an inventory too big for Steam's own limit
(the stacks' or card sets' "load the rest", the price list's "Load all", a bulk run, the panel's "Continue loading"),
never on its own; before the first request it tells you the cost, and before someone else's inventory goes through it,
it asks you once for that profile (a setting can allow only your own, or every profile). steamapis.com is an independent
paid service (Datagrab OÜ, Estonia); by its own policy it keeps request logs, with your IP address and the SteamIDs you
look up (including other people's), for up to 2 years.

| Service | What is sent | When |
| --- | --- | --- |
| keys.land price relay (the host listed in the extension's permissions) | only which price is wanted: `GET …/kl/v1/market/series?item=key` (or `ticket`, `gems`) `&range=24h`. Nothing about you or your account. The CS2 price lists our server collects from cs2.sh (the Steam Market and five marketplaces: BUFF, Youpin, CSFloat, Skinport, C5Game): `GET …/v1/cs2sh/latest?sources=<the sources>` sends only the list of sources; nothing about you or your items, never an item's name. Once a day also the marketplace ids of CS2 items for the links in the item card (`GET …/v1/cs2sh/ids`, no parameter): nothing about you. After each read of the list also the server's state (`GET …/v1/cs2sh/health`, no parameter: up, degraded or down, the list's time, its number of items and the next collection, kept with the list): nothing about you. marketdb.info's price lists as our server keeps them (taken from marketdb.info with its author's permission): `GET …/v1/mdb/prices?game=<game id>&hours=<24, 168 or 720>&stat=<median, last or avg>` sends only the game, the time window and the statistic; nothing about you or your items, never an item's name. The key price in refined metal of Team Fortress 2 that our server collects from backpack.tf once an hour with our own account (the live rate of backpack.tf's trading bots and backpack.tf's community price): `GET …/v1/tf2/rates` (no parameter). Nothing about you or your items; the key and token for backpack.tf live only on our server, never in the extension. While Reputation → "steamrep.com" is on (on by default), SteamRep's last list of banned profiles (steamrep.com is closed; its list of 2024, about 120 KB): `GET …/v1/steamrep/banned`, no parameter, normally at most once a day (with the tag of the list already kept, so an unchanged list is not sent again): nothing about you or the profiles you look at; a profile is checked against the list on your computer and its SteamID is never sent. While Phishing and scam protection → "Warn before opening outside links to sites listed as phishing, scam or gambling, and to addresses that look like Steam's" is on (off by default; the browser extension only), the list of sites that public lists name as phishing, scam or gambling sites (`GET …/v1/links/latest`, no parameter, about 4 MB; with the tag of the list already kept, so that an unchanged list is not sent again): nothing about you, your account or the links you open; our server sees only that your IP address fetched the list. The links you open are checked on your computer: their addresses are never sent anywhere. Every answer of our server carries a digital signature that the extension checks against the public keys built into it; an answer without a valid signature is refused and not used. | when prices of TF2 keys, tickets or gems are shown (at most once a minute) — only while KEYS.LAND prices are on in Smart Trader's settings (on from the start; the KEYS.LAND prices switch turns them off; with any price source, a marketplace included); the CS2 price list: one list, kept 60 minutes by default, when a CS2 item needs a price from a cs2.sh member of your active preset ("Steam Market (cs2.sh)", "Marketplaces (cs2.sh)") or the CS2 tab's prices on the marketplaces are on and a page shows CS2 items; the ids file once a day under the same condition (kept 24 hours); marketdb.info's lists first from our server, when the marketdb.info row below would ask marketdb.info and only while marketdb.info itself is allowed (the one box and the browser's permission of its site); when our server cannot give a newer list, marketdb.info itself, as that row says; the key price in refined: at most once an hour, only while TF2 prices are shown as keys + refined or the "Pay exactly" card is open in the trade window, and the setting TF2 → "Key price in refined from our server" is on (on by default); the link list at most once a day while a list is kept (once an hour while none is yet), only while that switch is on, kept in the extension's own storage until a newer one replaces it, or until "Delete all Smart Trader data"; the relay itself is allowed from the start and the options can turn it off |
| Telegram (`t.me`), the KEYS.LAND channel | only the request for the channel's public page: `GET https://t.me/s/keysland`. Nothing about you or your items, no cookies. Only the prices of keys, tickets and gems of its latest usable price post (of an earlier one on the page when newer ones cannot be read or their prices are far from the last known ones) and the post's time are taken from the page. | only while the one box of the optional third-party services and sites is ticked and the browser allows `t.me`, KEYS.LAND prices and the Telegram setting are on, and the keys.land relay did not answer; at most once in 30 minutes (once a minute while no KEYS.LAND prices are at hand) |
| backpack.tf (`backpack.tf`) | the public SteamID64 of the profile or trade partner you look at: `GET https://backpack.tf/api/IGetUsers/v3?steamid=<SteamID64>` | when you open a profile, a trade offer or the trade history |
| SteamTrades (`www.steamtrades.com`) | the same SteamID64: `GET https://www.steamtrades.com/user/<SteamID64>`, with your own steamtrades.com cookies (needed to pass its bot check) | the same |
| CSGO-Rep (`api.csgo-rep.com`) | the same SteamID64: `POST https://api.csgo-rep.com` with `{"id": <number>, "query": {"steam_id": "<SteamID64>"}}`; now and then `GET https://api.csgo-rep.com/config` (nothing about you) | the same |
| SteamLadder (`steamladder.com`) | the same SteamID64, in the address of the profile's reputation page: `GET https://steamladder.com/profile/<SteamID64>/rep/` (no cookies, no key) | when you open a profile or a trade offer, only while Settings → Profiles & reputation has "SteamLadder reputation" on (on by default) |
| marketdb.info (`marketdb.info`) | only the game id and the time window of a whole price list: `GET https://marketdb.info/api/v1/prices?game=<game id>&hours=<24, 168 or 720>`; once a day the exchange rates: `GET https://marketdb.info/api/v1/exchange-rates` (a stand-in until Steam's own rate is read, section 4). Nothing about you or your items, never an item's name. | when prices of a game are shown and its kept list is older than a few hours — only while the service is on and marketdb.info is the price source, or a marketplace is (its exchange rates, and its price lists when "marketdb.info after Steam's fee and the cash-out fee" values the items the marketplace does not price); with price presets, while it is a member of the active preset and an item reaches it; its exchange rates also while a marketplace is a member of the active preset (the marketplace's prices shown in your wallet's currency) |
| pricempire (`api.pricempire.com`) | the game id, the marketplace and your own API key: `GET https://api.pricempire.com/v4/trader/items/prices?app_id=<game id>&sources=<marketplace>&currency=USD` (with a subscription `/v4/paid/…`), with the header `Authorization: Bearer <your key>`; now and then `GET https://api.pricempire.com/v4/free/status` (or `/limits`, `/currencies`) with the same header. Nothing else about you or your items. | when CS2 prices are shown and the kept list is older than its refresh time — only while pricempire is the price source and the service is on; with price presets, while the active preset's marketplace is priced through pricempire and an item reaches it |
| marketplace price files (`market.csgo.com`, `tf2.tm`, `market.dota2.net`, `rust.tm`, `api.waxpeer.com`, `loot.farm`, `lis-skins.com`) | only the request for the public price file of a game, for example `GET https://market.csgo.com/api/v2/prices/USD.json`, `GET https://api.waxpeer.com/v1/prices?game=csgo&minified=1`, `GET https://loot.farm/fullprice.json`, `GET https://lis-skins.com/market_export_json/csgo.json`. Nothing about you or your items, no key. | when prices of a game are shown and the kept list is older than two hours — only from the marketplace chosen as the price source, and only while the service is on; with price presets, only from the active preset's marketplace, while an item reaches it |
| steamapis.com (`api.steamapis.com`) | the SteamID64, game and context of the inventory you load and where its next page starts: `GET https://api.steamapis.com/v2/steam/users/<SteamID64>/inventory/<game>/<context>?count=2000&start_assetid=<id>`, with the header `x-api-key: <your key>`. Nothing else about you or your items. | only while the one box of the optional third-party services and sites is ticked and steamapis.com is chosen as the source in Smart Trader's settings (off by default), when you start a load (the stacks, the card sets, the price list's "Load all", a bulk run, the panel's "Continue loading", "Load all" next to the "Sort" list) of an inventory too big for Steam's own limit; someone else's inventory only after your confirmation for that profile (or always, if you chose so in the settings); at most your daily number of requests |
| your own Telegram bot (`api.telegram.org`) | the texts of the notifications you chose (partners' nicknames and, in security alerts, their SteamID64s — neither while names are blurred for streams —, a new session's device name and place, your own nickname, your items and amounts): `POST https://api.telegram.org/bot<your token>/sendMessage` with `{"chat_id": <your chat>, "text": "…", "disable_web_page_preview": true}` (plain text, no cookies); on "Find chat" `POST …/getUpdates` (your bot's latest messages, read once; only the chat's number is kept, its name shown once); on "Send a test message" `POST …/getMe` and one message | only while the Telegram card's switch on the options page is on and the browser allows `api.telegram.org` (not under the one box), "Send the notifications ticked below to my Telegram bot" and its consent tick are on in Smart Trader's settings and the notification's kind is ticked; at most one message a second from each open Steam tab (in the extension at most 20 a minute in all); "Find chat" and the test only on your click |
| the AI assistant, with your own Claude API key (`api.anthropic.com`) | the text you typed in the assistant's window (a message in which Smart Trader recognises a token or an API key is not sent; a trade link's token is hidden), the conversation so far or a summary of its older part, and Smart Trader's own instructions with the descriptions of its settings (the same for everyone, nothing about you); when a question needs it, the answers of the assistant's read tools, which Smart Trader builds from what the page you have open already holds: the kind of the open page and the game shown on it, whether you are signed in, which of the bulk buttons are on, a bulk run's state and whether the market's automatic prices are halted; counts (your own inventory's items by kind, how many are marketable, protected from selling or waiting for your confirmation, the selection's, your listings' and your last bulk run's), the inventory's value by your price provider, at most 30 market names of your items (Steam's own names of the items, never a name tag or a description) and values of Smart Trader's settings (never a key, a token or a consent); when you asked for a change of settings or a sale, your choice in Smart Trader's dialog: applied or cancelled, those settings' keys, the counts of the items to list and of those left out by reason (never a price or a sum), or why nothing was offered (a refused change's key and reason with the setting's type, range or options, a switch that is off with its key and label, how many of the named items were not found, a sale still being priced or waiting for you): `POST https://api.anthropic.com/v1/messages` with the headers `Authorization: Bearer <your key>`, `anthropic-version` and `anthropic-dangerous-direct-browser-access` (no cookies); "Check key" on the options page: `GET https://api.anthropic.com/v1/models` (no tokens billed). Never your SteamID, nicknames, session or tokens, wallet balance, other services' keys or anything about your trade partners, unless you type them yourself | only when you send a message in the assistant's window (a long conversation's summary is made then too) or press "Check key", while the AI assistant card's switch on the options page is on and the browser allows `api.anthropic.com` (not under the one box) and "AI Agent" is on in Smart Trader's settings (AI Agent); at most 20 requests a minute and the daily limit you set |

Results are kept on your computer for a few hours (section 2); the price sources' lists only as item names with
their prices and counts. The keys.land price relay is run by the author of Smart
Trader; it only forwards public price data from KEYS.LAND, an independent service whose data is used with its owner's
permission; it also hands over the CS2 price lists our own server collects from cs2.sh (an independent price service, used under its terms; the key for it lives only on our server, never in the extension), and the extension sends it only the list of sources it wants, nothing about you or your items. It also hands over marketdb.info's price lists, used with its author's permission: our server takes them from marketdb.info (no key, nothing about you), keeps the last good copy of each and hands them over with the attribution "marketdb.info"; and the list of sites for Phishing and scam protection → Outside links, which our server builds from public lists of phishing, scam and gambling sites (the settings name each source with its licence). The relay keeps only ordinary server logs (the requested address and the time) for a short time and nothing
about your account. backpack.tf, SteamTrades, CSGO-Rep, SteamLadder, marketdb.info, pricempire, steamapis.com, the marketplaces
and Telegram each apply their own terms and privacy policy, published on their sites.

While the one box is ticked and the browser allows backpack.tf, the extension also
runs its tools on the backpack.tf pages you open (listing prices in trade offer links, backpack totals); otherwise it
does not run there at all. On those pages only your settings, the
state of the tips and the values of the backpack.tf tools themselves are made available to the page; your saved trade
links, trade partners, offer records, reputation results, purchase history and the diagnostic log are not.
Our server also reads backpack.tf with our own account, under backpack.tf's API terms, for the key price in refined of the relay row above; the extension never uses that account or its key. Our server's requests to backpack.tf carry our name only (User-Agent `SmartTraderPrices/1`), no contact address and nothing about you.

Unusual effect pictures (Smart Trader's settings → Items & inventory, on by default): only while the one box of
the optional third-party services and sites is ticked (the data notice names itempedia.tf) and the setting is on, the browser loads those pictures from itempedia.tf
(`https://itempedia.tf/assets/particles/<effect number>_94x94.png`). Like any picture server, it sees your IP address,
your browser, the time, the Steam site as the referrer (under the browser's default rule only its address, such as
`https://steamcommunity.com/`, not the page's) and any cookies itempedia.tf itself has set in your browser; nothing about
you or your Steam account is sent. On a Steam page in another language Steam shows the effect's name
translated and without its number: Smart Trader then asks Steam once per translated name for the English description
of one item that shows it (the item description request of section 4, in English) and keeps that name with the
effect's number among the item descriptions on your computer (section 2).

3D view of CS2 items (Smart Trader's settings → Items & inventory, on by default): nothing is sent until you click
3D View. Your click opens the viewer you chose (3dview.cs2inspects.com by default; csmarketcap.com or swap.gg from the ▾
menu) with only the item's inspect link in the address — the same link Steam shows behind "Inspect in Game…". In the
extension the viewer's page (3dview.cs2inspects.com) is shown inside a window of Smart Trader's own, as an embedded page
with that same address; the other viewers open a separate window or tab. The data is the same:
only the inspect link, no cookies (the embedded page is loaded without them), no referrer. The first
time, Smart Trader asks you before it opens (you can turn that question off). Since 2026 that link encodes the item
itself: type, finish, pattern seed, wear (float), stickers and charms with their positions and wear, a StatTrak™ count,
a name tag's text and the asset id, and it may carry the owner's account number; an older link instead holds the
owner's SteamID64 (or the market listing id), the asset id and a check number. No cookies, Steam session, token or
trade link go with it; the tab opens without a referrer. The viewer sees your IP address, browser and time, and may
pass the link on to its own services (for example, its 3D renderer); its own terms and privacy policy apply. The Details panel decodes the link on your computer and sends nothing.

cs2.sh (CS2 tab → cs2.sh, on by default) is opened only by your click, as an ordinary link: the "check at cs2.sh" button in the inventory (your own or another account's, while its CS2 inventory is shown) and in the trade window (while the partner's CS2 inventory tab is shown) opens that inventory's page on cs2.sh in a new tab, with the account's public SteamID64 in the address (your own, the profile's or the trade partner's), but this button is not shown for now, and its settings neither, until cs2.sh has such inventory pages; "View in cs2.sh" under Steam's "View in Community Market" in an item's menu opens the item's page there, with the item's market name in the address; the "cs2.sh" link in the title of the table "Prices on marketplaces (cs2.sh)" on a CS2 item's page of the Steam Market (CS2 tab → Prices on the marketplaces (cs2.sh), on by default) opens the same page of the item there, with the item's market name (its wear and StatTrak™ or Souvenir are parts of it) and, when you chose a Doppler phase in the table, that phase in the address, or cs2.sh's first page, a fixed address, for a name Smart Trader cannot turn into such an address. Nothing is sent before the click; Smart Trader itself makes no request to cs2.sh (the CS2 price lists of section 5 come from our own server). The tab opens without an opener or a referrer, with no cookies, Steam session or token; cs2.sh sees your IP address, browser and time, and its own terms and privacy policy apply.

steamprice.com (Dota 2 tab → Dota 2 item prices → its steamprice.com switch, on by default, off while Dota 2 is switched off in General → Games) is opened only by your click, as an ordinary link: the "check at steamprice.com" button in the inventory (your own or another account's, while its Dota 2 inventory is shown) and in the trade window (while the partner's Dota 2 inventory tab is shown) opens that inventory's page on steamprice.com in a new tab (`https://steamprice.com/dota2/inventory/<SteamID64>`), with the account's public SteamID64 in the address (your own, the profile's or the trade partner's); the links "Legacy on steamprice.com", "Bugged items on steamprice.com" and "Kinetic on steamprice.com" of a Dota 2 item (in its card in the inventory, and in its menu in the trade window and on the offers pages) open steamprice.com's page of such items (`https://steamprice.com/dota2/legacy`, `/dota2/bugged-items` or `/dota2/kinetic`), a fixed address with nothing about you or the item. Nothing is sent before the click; Smart Trader itself makes no request to steamprice.com. The tab opens without an opener or a referrer, with no Steam cookies, Steam session or token (steamprice.com gets only the cookies it set in your browser itself, if any); steamprice.com sees your IP address, browser and time, and its own terms and privacy policy apply. In the same section, "Note when the price may be higher (style, aura, Infused)" (off by default) adds, for an item with an unlocked style or a Greevil's aura, the links "Styles on marketdb.info" and "Greevil auras on marketdb.info", which open marketdb.info's public pages of those attributes (`https://marketdb.info/attrs/570?type=__styles__` or `?type=__greevil_aura__`) in the same way: only on your click, a fixed address with no item name and nothing about you.

Partner links: the "Buy sets" menu of the level calculator ("Level calculator" on your own badges page, or "Level UP" in the settings menu) lists sites that sell card sets (steam.supply, duobot.com, steamlevelup.com, slvlup.com); the links to duobot.com, steamlevelup.com and slvlup.com are partner links, and Smart Trader may get a reward for a purchase there; the menu says so under the list. These are independent sites, not Steam. Nothing is sent before your click: a site opens only when you choose it and press "Go to <site>" in the warning that follows, in a new tab without an opener or a referrer, with Smart Trader's partner code in its address and nothing about you; Smart Trader itself makes no request to these sites. The site sees your IP address, browser and time, and its own terms and privacy policy apply.

Your own Telegram bot is off by default and not under the box above: it has its own switch on the options page (the Telegram card: turning it on is your consent, said next to it, and the browser asks to allow `api.telegram.org` in that click), and in Smart Trader's settings (Notifications → Telegram bot) the switch "Send the notifications ticked below to my Telegram bot" with its own consent tick. A new recipient: **Telegram** (Telegram FZ-LLC, Dubai; <https://telegram.org/privacy>), through **your own** bot, made by you with Telegram's BotFather (<https://t.me/Botfather>), and its token, which you enter on the options page. Sent: the texts of the Smart Trader notifications you tick there — they can name your trade partners (their Steam nicknames, unless names are blurred for streams), your items and amounts, and the details of security alerts — and, in a security alert, the SteamID64 of the partners it is about and a new session's device name and place, and your own Steam nickname in the titles (the SteamID64s and the nicknames not while names are blurred for streams; the device's name and place always) — with the token (in the address) and your chat's number, only while the card's switch, that setting, its consent tick and the notification's kind are on; at most one message a second from each open Steam tab (in the extension at most 20 a minute in all), the notifications of a minute (the setting "Gather notifications for") in one message, nothing during the quiet hours you set except the security alerts (and "Steam signed this browser out") while "Send security alerts during quiet hours" is on (on by default; turned off, they wait for the end of the quiet hours too). "Find chat" reads your bot's latest messages once to find the chat that sent /start (nothing of them is kept but that chat's number; the name Telegram gives that chat is shown once on the screen, so you can see it is yours, and not kept); "Send a test message" asks the bot's name and sends one message. Telegram also sees your IP address, as any site does. Smart Trader only sends: it never reads your Telegram chats and takes no commands from them. Turning the switch off stops it and gives `api.telegram.org` back to the browser, and nothing else changes (the token and the chat stay); "Forget the key" removes the token and the chat; "Delete all Smart Trader data" removes them too and gives the site's permission back.

The AI assistant is off by default and not under the box above: it has its own switch on the options page (the card "Claude API (Anthropic)": turning it on is your consent, said next to it, and the browser asks to allow `api.anthropic.com` in that click), your own Claude API key saved on the same card, and in Smart Trader's settings (AI Agent) the switch "AI Agent", which shows its robot button in Steam's header. A new recipient: **Anthropic** (Anthropic PBC, San Francisco; <https://www.anthropic.com/legal/privacy>), under its own terms and privacy policy, through **your own** API account, which pays for it; we never receive any of it. Only when you send a message in the assistant's window, the extension's background part sends there what the table above says; the assistant answers in text and, when a question needs it, reads what the page you have open already holds (the table above says what; it asks Steam nothing for it, and its answers are not kept): by itself it changes nothing and sells nothing. When you ask, it can propose a change of display settings in Smart Trader's own dialog or prepare a sale in the bulk sale's own review window, and only your own click there applies it; it never buys or trades. Anthropic also sees your IP address, as any site does. Turning the card's switch off stops it, deletes the conversation and gives `api.anthropic.com` back to the browser; turning "AI Agent" off stops it and deletes the conversation too. Neither deletes your key, the daily limit or the day's estimate: they stay on this computer (section 2) until you press "Forget the key" on the card (the key) or "Delete all Smart Trader data" (all three). "Clear chat" deletes the conversation; "Delete all Smart Trader data" deletes the key, the conversation, the daily limit and the day's estimate, and gives the site's permission back.

Links to other sites (for example SteamDB, backpack.tf, SteamTrades, Steam Card Exchange) are ordinary links: those
sites receive nothing unless you open the link. So are the partner check buttons on the trade offers pages and in the
trade history (Rep.tf, backpack.tf, CSGO-Rep, SteamTrades; off by default, turned on in Profiles &
reputation → Reputation): a click opens that site's page of the partner, with the partner's public SteamID64 in its
address; and the What's new card's link to the public changelog on github.com. So are
a CS2 item's links to its other versions on the Steam Market and to CSFloat (CS2 tab → Other versions and CSFloat, on
by default): csfloat.com's search, with the item's market name in the address, and CSFloat DB, with the finish's
numbers and the pattern seed in the address (never while names are blurred for streams); no Steam ID, no referral code;
the tab opens without a referrer. The blue share of Case Hardened items shown in Smart Trader comes from a file inside
the extension (CSFloat's open dataset, MIT): nothing is downloaded or sent for it.

### 6. Diagnostic log
The diagnostic log (`dev.log`) is off unless you turn it on (Smart Trader's settings on a Steam page → General →
Diagnostics). While it is on, it keeps on your computer only what is needed to find faults and slowness: timings,
counts, error messages (scrubbed) and the status of network requests, for at most 7 days and 4 MB. The file you
download also names your browser and its version, operating system, screen size class and pixel density, interface language and time
zone offset, the extension or script engine that runs it and its version, Smart Trader's versions on this installation
and when it was first installed, your settings as set (text settings by key only, never their value), the state of its
tips and a random code of this installation that tells its logs apart from another installation's. For each page view
it notes the kind of Steam page and of the page you came from (fixed words such as "inventory", never an address), a
random code of the browser tab and how the page was opened; what you do in Smart Trader's tools is recorded as fixed
words (which button or setting), never what you typed. It also records every click you make on Steam's own pages, only
as fixed words: what kind of control it was (a button, a link or a box) and where on the page, the kind of page a link
leads to, and whether you or Smart Trader clicked; Steam's answers to your declines, cancels and reports of trade offers
and to your market sales, removed listings, purchases and buy orders (which action, the answer's status and how long it
took); and which known extensions or userscripts that can conflict with it (other Steam trading tools) were found on the
page, by their fixed names. It never records
profiles: no SteamIDs, names, avatars, profile or trade links, tokens, session ids or page addresses; ids of offers and
trades only as salted one-way hashes. It leaves your computer only if you download it ("Download log") and send the
file yourself; "Clear log" deletes it.

### 7. What the extension does not do
- No analytics, no tracking, no ads. The only affiliate links are the partner links of the level calculator's
  "Buy sets" menu (section 5): Smart Trader may get a reward for a purchase there; they lead to independent sites,
  not Steam, open only on your click, and Smart Trader sends them nothing.
- No selling, renting or sharing of your data with anyone, including advertising platforms, data brokers and
  information resellers; no use for credit-worthiness or lending.
- No human reads your data: we (the developers) never receive it.
- No remote code: all of the extension's code is in its package; answers from the internet are used only as data.
- All requests use HTTPS.

**Limited Use.** Smart Trader's use of user data complies with the Chrome Web Store User Data Policy, including the
Limited Use requirements.

### 8. Keeping and deleting data
Data stays on your computer until you delete it. The extension's options have "Delete all Smart Trader data", which
removes everything in section 2 that lives in the extension's storage (but your answer to the data notice and your
acceptance of the License Agreement), gives the optional services' site access back to the browser and
deletes Smart Trader's databases in the Steam sites' own IndexedDB — the bigger caches of section 2 (`ct-cache`), the
price sources' lists (`ct-prices`) and the selling tools' price caches and the relist journal (`ct-journal`; while an unfinished relist's record stands, the options page warns that some of its items may be off the market and asks you to check your inventory first) — on steamcommunity.com and
store.steampowered.com: through an open Steam tab or, with none open, one it opens in the background for a moment and
closes again (checkout.steampowered.com only through a tab open there). The options page says where it was done; a
site it could not finish is named, and pressing the button again with a page of that site open finishes it. What stays
after it, until you clear those sites' data in the browser: a few small switches in the Steam sites' `localStorage`
(the light theme's styles, the blurs for streams and the selling tools' cache counter) and the Steam preference cookie of section 2 (`birthtime`). Removing the extension removes its own storage as well, but it
does not reach the Steam sites' storage: to delete the caches there too, press "Delete all Smart Trader data" first (or
clear steamcommunity.com's and store.steampowered.com's data in the browser). Caches expire and are trimmed on their
own. The relist journal (`ct-journal`, section 2) is no cache: it is not trimmed with them and the buttons that clear caches leave it; its entries go once their listings are listed again, with "List again", "Check now" or "Forget", or after 14 days. The box of the optional third-party services and sites (section 5) deletes nothing: unticking it stops all of them
and gives their sites' access back to the browser at once; what they returned before stays in the caches until it
expires or you delete it.

### 9. Changes
When what the extension does with data changes, this policy is updated and the change is listed below with its date.
When a change brings a new kind of data, a new recipient, a new permission or a new read with your Steam session, the
effective date above changes and the extension shows its data notice again and waits for your agreement before doing
anything. A correction of this policy's wording that brings none of these (the extension does what it did; only the
words that describe it change) is listed below as a dated entry and keeps the effective date and the notice you agreed
to, as does every change listed with "no new kind of data, recipient or permission".

Changes: 2026-10-07 — the SteamTrades request carries your own steamtrades.com cookies (section 5), only while
SteamTrades is turned on. 2026-10-09 — the optional price sources marketdb.info, pricempire (with your own API key)
and the marketplaces' public price files (sections 2 and 5), each off until you turn it on; the keys.land relay also
gives the Steam conversion figures. 2026-10-09 (1.12.0) — the Phishing and scam protection (sections 2 and 4): the
authorized devices list and the e-mail, phone and Steam Guard lines read from Steam and kept only as one-way hashes,
your own inventory read from Steam's server for the tamper check (by the background part, with your Steam cookies), the web chat's friends and one-to-one chats read on
your computer, and the optional auto-cancel of trade offers not sent from this browser (off by default; it needs the
consent to automation). 2026-10-10 (1.12.1) — the hidden sent offers check (sections 2 and 4): your own sent offers
page, read by the background part with your Steam cookies only to compare it with what the page shows, nothing stored
(the same data the offer watch already reads, so no new notice); auto-cancel never cancels an offer already on trade hold or
under Steam's trade protection (everything given in it a Counter-Strike 2 item) while its new safety setting is on (on
by default); an alert of hidden offers keeps their ids as its words (section 2); the inventory value next to the
wallet balance, kept as totals only (sections 2 and 4); while a blur for streams is on, which of its three switches is
on, in the Steam site's own storage (section 2). 2026-10-10 (1.12.2) — the trade items check (sections 2 and 4): your
own incoming offers page too, read by the background part with your Steam cookies only to compare the items each offer
shows with Steam's own record of it, nothing of it stored but an alert's offer ids (section 2) (the same data the offer
watch and auto accept already read); KEYS.LAND prices on from the start and marketdb.info as Smart Trader's default
price source (section 5): this update turns KEYS.LAND on once for every installation (the KEYS.LAND prices switch turns
it off again), shows Steam Market and marketdb.info prices as cash by default (the keys.land relay's Steam conversion
figures — the same request as before, now also for this) and makes marketdb.info the default source (it is still asked
only after you turn it on here; until then the prices come from the Steam Market); the 3D view of CS2 items (section
5): a viewer opens in a new tab only on your click, with the item's inspect link in its address; nothing is sent before
that click. Because KEYS.LAND and the cash view turn on for existing installations too, the extension
shows its data notice again (its version 10). This version of the policy also names what earlier versions left out: in
section 2 your own nickname, the items of the offers you sent, the saved trade links' nicknames and avatars, the
partner's nickname in the records of accepted offers, the foreign-trade check's working records, a chat impostor
alert's words and the inventory value kept under your account's SteamID; in section 4 the one read of a partner's
public profile for an alert's nickname and the avatar pictures of look-alike chat pairs; in section 6 everything the
diagnostic log's file holds. 2026-10-10 (1.12.4) — the price providers follow one table (section 5): "Use KEYS.LAND
prices" is the one switch of those prices with any price source (the marketplaces' "Keys, tickets and gems at the
KEYS.LAND cash price" is that switch now), and Steam Market or marketdb.info prices can be shown as the market price,
as cash or as the Steam balance received; the keys.land relay's conversion figures are asked whenever they are shown as
cash, KEYS.LAND on or off — the same anonymous request as before, never for the market price or the Steam balance. 2026-10-16 (1.12.10) — auto accept's gifts confirmed by each offer's own page (section 4): before auto accept takes a
gift, the background part reads that offer's own page (`steamcommunity.com/tradeoffer/<id>/`, the same site and session
as before) instead of the whole incoming offers page, and hands the page only Steam's record of that offer (its items'
numbers, the partner's account id, the offer id, the trade hold days); no new kind of data, recipient or permission,
nothing stored. 2026-10-16 (1.12.14) — the 3D view of CS2 items inside a Smart Trader window (section 5): in the
extension the 3D button shows 3dview.cs2inspects.com embedded in a window of the extension's own (one window, reused for
the next item) instead of a new tab; the embedded page gets the same address (only the item's inspect link), is loaded
without your cookies and without a referrer, and the extension exchanges nothing with it. The other viewers still open in
a tab, the userscript opens a separate pop-up window, and "Where the 3D button shows the viewer" in the settings brings
the tab back. No new kind of data, recipient or permission. 2026-10-16 (1.14.0) — price presets (section 5): several
price sources at once, in order; each optional source is still asked only once its box is ticked, and then only while it
is a member of the active preset and an item reaches it (the source above it has no price of it); Waxpeer is in the
factory Preset 1 for CS2, Dota 2 and Rust items the Steam Market has no listing for. No new kind of data, recipient or
permission. 2026-10-16 (1.15.1) — corrections after a check of this policy against the code, no new behaviour: the table
of section 5 says when each price source is asked with price presets; section 6 names what the diagnostic log's
file holds more fully (also each page view's kind of page and tab code, what you do in the tools and every click on
Steam's own pages as fixed words, Steam's answers to your trade and market actions, and the conflicting extensions or
scripts found); section 9
says when the data notice is shown again. The License Agreement is re-issued as version 2026-10-16 (its section 8: a
price service is asked only while your price settings use it; the 3D viewers as they open now). Because these words
changed, the extension shows its data notice again (its version 11). 2026-10-16 (1.15.2) — skinflow.gg removed from
the 3D viewers (section 5): it is the same service as 3dview.cs2inspects.com; the 3D button now opens
3dview.cs2inspects.com (the default), csmarketcap.com or swap.gg, and a viewer chosen as skinflow.gg becomes
3dview.cs2inspects.com once. The License Agreement's section 8 no longer names it. No new kind of data, recipient or
permission. 2026-10-17 (1.16.1) — the partner history of the
Phishing and scam protection (section 2): how many trades you had with each partner and the days of the first and last
one, as one-way keyed hashes of the partner's SteamID with counts and days only (and, to count each trade once,
keyed hashes of the newest 4,000 trades with their days), built on your computer from the trade
history pages you open, the offers you accept and the accepted sent offers the offer watch already reads (no new
request, nothing sent), shown as a hint on the offers pages and in the trade window; "Forget partner history" deletes
it. Because this is a new kind of data kept on your computer, the effective date changes and the extension shows its
data notice again (its version 12). The same release adds a security alert when Steam signs you out in this browser,
told by the offer watch's own check (one alert per sign-out, only the account's keyed hash and the time kept to say it
once): no new kind of data, recipient or read. 2026-10-17 (1.17.0) — the KEYS.LAND Telegram channel as the fallback
of the keys.land prices (sections 2 and 5): when the keys.land relay does not answer, Smart Trader may read the
channel's public page `https://t.me/s/keysland` (at most once in 30 minutes, without cookies) and take the prices of
keys, tickets and gems from its latest usable price post — from an earlier one on the page when newer ones cannot be read or their prices are far from the last known ones; it keeps
them on your computer (six prices and the post's number and time). Telegram is a new recipient (it sees your IP
address, browser and the time of that request), so the effective date changes and the extension shows its data notice
again (its version 13); the service is off until you tick its box. 2026-10-17 (1.18.0) — one box for all the optional
third-party services and sites (section 5): "Third-party services and sites" takes the place of a box per
service on the data notice page and a switch per service in the options; ticking it allows all of them at once (the
browser asks once for all of their sites), unticking it turns all of them off and gives their sites back to the
browser, and the list under it names each one with its sites, what it receives and when it is asked. Each one is still
asked only while its own setting in Smart Trader uses it. Under that box, a new optional service, steamapis.com (sections 2 and 5): big inventories loaded with your own
steamapis.com key, set only on the extension's options page and sent only to api.steamapis.com; a new recipient of the
SteamID64 of the inventories you load through it, your own and other people's (after your confirmation for that
profile, or always if you chose so in the settings); never used by default — asked only when you choose it as the
source of big inventories in the settings and start such a load. Because of that new recipient, because the choice is
now one for all of them (an earlier choice of single services does not carry over) and because the License Agreement
is re-issued as version 2026-10-17 (its section 8), the extension shows its data notice again (its version 14) with
the box unticked. 2026-10-17 (1.19.2) — the Phishing and scam protection (section 2) is an experimental feature and off
by default: nothing of its item in section 2 is read or kept until you turn its tab on in Smart Trader's settings; an
installation that never changed a setting of that tab is switched off once at the update, one that did keeps its
choice. The trade items check's own guard of auto accept (a gift accepted only once Steam's record of the offer confirms
it: the read of that offer's page described in section 4) stays whatever the tab's switch says. No new kind of data,
recipient or read; the policy's text only says less is read by default. 2026-10-18 (1.21.2) — the trade items check's
guard of auto accept follows the Phishing and scam protection's tab like every other check of it: with the tab off,
the gift's offer page (section 4) is not read and auto accept takes a gift without Steam's record confirming it. No
new kind of data, recipient or read; the effective date is unchanged. 2026-10-24 (1.21.21) — a trade window loads
ahead of time marketdb.info's price lists of the other games present in either side's inventory (section 5; the
setting "marketdb.info: load the lists of", from idle time): the same request as before, only the game id and the time
window; a price of too few sales is final by default and no longer sends the item on to the next source, and price
floors spare the next source an item already known to be cheap. No new kind of data, recipient or permission; the
effective date is unchanged. 2026-10-24 (1.21.23) — the Unusual effect pictures from itempedia.tf (section 5) are on by default and, in the extension, among the sites for prices and pictures (the data notice names itempedia.tf among them): only the effect's number in the picture's address, as before; on a Steam page in another
language the effect's English name is asked of Steam once per translated name (the item description request of
section 4) and kept with the item descriptions (section 2). The setting is turned on once for every installation at
this update (a later change of yours is kept). In the same version the extension's consent became one step (section 5): the sites for prices and pictures, which
receive nothing about you (marketdb.info, pricempire, the marketplaces' price files, the KEYS.LAND Telegram channel,
itempedia.tf), have no box any more — their sites are asked of the browser when you press "I agree to the License
Agreement and the data notice" (one prompt; declined, they stay off until you allow them in the options); the one box
left is for the services that receive Steam IDs (backpack.tf, SteamTrades, CSGO-Rep, steamapis.com), unticked on a
first run and ticked as you left it when the notice is shown again; the automatic acceptance of gift offers is asked
when you turn it on, no longer on that page. Because itempedia.tf is now named among those sites and the pictures start
for every installation, the effective date changes and the extension shows its data notice again (its version 15); no
new kind of data. The License Agreement shown with it is re-issued as version 2026-10-24: its opening, section 2 and
section 8 describe this one step; its section on automation is unchanged, so a consent to automation given under
2026-10-17 is kept. 2026-10-25 (1.21.24) — corrections after a check of this policy against the code of 1.21.23 and
the CS2 tiles of 1.21.24, and one change: section 4 names the English description of a TF2 or CS2 item class the tools
ask Steam for on a Steam page in a language other than English (since 1.21.23; at most 200 a page visit, kept with the
item descriptions), Steam's own exchange rate read from the Community Market's order book of one reference item with
your Steam session (since 1.21.23; marketdb.info's rates only a stand-in until then), the one read without your
cookies of a CS2 market page Steam opens by a group's address (since 1.21.23), the order book of an item in another
currency than your wallet's (since 1.21.15) and the reads of the item counts in Steam's header (once more after a
trade since 1.21.23); section 2 names the rates and the ids of your sent offers awaiting your confirmation kept for
the header's blinking button (since 1.21.23), the Fear & Greed index's order-book history (since 1.21.18), two of
Steam's own preference cookies that two settings write (bMarketOptOut, birthtime) and that since 1.21.0 the bigger
caches are kept in the Steam sites' own IndexedDB, which "Delete all Smart Trader data" did not reach before this
version. The change (section 8): "Delete all Smart Trader data" now deletes those databases too, through an open Steam
tab or one it opens in the background for a moment; what stays after it is a few small switches in the sites'
`localStorage` and the two cookies, and removing the extension still does not reach the Steam sites' storage. Section
5 calls the 3D button by its new name, "3D View". The CS2 tiles' new look and the float scale of 1.21.24 only show
Steam's own item data from the page: no new kind of data, recipient or read. In the same version the extension's consent is one box again (section 5, the owner's decision of 2026-10-25): every optional third-party service and site — the sites for prices and pictures and the services that receive Steam IDs alike — is under one box, "Use the optional third-party services and sites", empty on a first run; "I agree to the License Agreement and the data notice" then accepts the agreement and the notice only, and with the box ticked it asks the browser for all of their sites in one prompt; when the notice is shown again the box is ticked as you left it while the browser still allows every one of them, and unticking it there or in the options stops all of them and gives their sites' access back to the browser. While it is not ticked, Smart Trader's settings on Steam show a red notice and its button in Steam's header blinks red. No new kind of data or recipient. The License Agreement shown with it is re-issued as version 2026-10-25: its section 8 describes this one box; its section on automation is unchanged, so a consent to automation given under 2026-10-17 or 2026-10-24 is kept. Because these words correct what this
policy told you, the effective date changes and the extension shows its data notice again (its version 16).
2026-10-31 (1.22.0) — a new read with your Steam session, and
corrections of what this policy told you. The new read (section 4): while the sales notifications are on (Notifications
→ "Sales on the Steam Market", off unless you turn them on), one tab of the browser reads your own Steam Market history
with your Steam session once per the period you chose, for the newest sales of your own listings; nothing is sent to
anyone. Section 2 names what is kept for them: one record for the browser's account under its SteamID — the newest
sales not told yet (the item's market name, what the buyer paid and what you received with the currency's id, the
sale's time — for the newest 12; older ones only as their count and the totals per currency), the time of the newest
event of your market history with the ids of that second's sales, and the times of the last read and the last
notification; nothing about the buyer; "Delete all Smart Trader data" deletes it. The corrections (section 2): records
kept on your computer that this policy did not name before — the trades on hold the item counts in Steam's header wait
for (the offer's id, the hold's end, the inventories its items come into; 50 at most, each until a day after its hold
ends) with the time of the newest trade seen on your own trade history or offers pages; Quick accept's pace
(milliseconds per item of its clean accepts of 20 items or more, the last 10 per game, numbers only); the diagnostic
line of the extension's options page about your answer to the data notice (its version and time, the optional
services' state, the extension's id) with counts kept only in the browser's memory; and, in the Steam sites'
`localStorage`, which settings tabs' "Advanced settings" block you left open (section 8: it stays after "Delete all
Smart Trader data"). Section 5 says how the box of the optional services comes back when the notice is shown again:
ticked as you left it while the browser still allows every one of their sites or cannot tell, empty with a line under
it when one of them is no longer allowed; the License Agreement's section 8 says the same (its version 2026-10-25 is
kept, so a consent to automation is kept too). Section 1 now says exactly what is stored before you agree: only the
installation's own service state, with no personal data. Sections 2 and 5 also name, from 1.22.0, the CS2 price lists our server collects from cs2.sh (the Steam Market and five marketplaces) and hands over through the keys.land relay already listed — only the list of sources is sent, nothing about you or your items; one list kept 15 minutes — and cs2.sh among the sites only your click opens (the inventory's SteamID64 or the item's name in the address, nothing before the click). No new recipient or permission; your choice about the optional
services, the keys.land relay's switch and your consent to automation stay as they were. Because this is a new read
with your Steam session and these words correct what this policy told you, the effective date changes and the
extension shows its data notice again, once (its version 17).
2026-11-08 (1.23.0) — a new optional recipient: Telegram, through your own bot (section 5; its token, section 3), off by default and not under the box of the optional services: its own switch on the options page (the browser's permission of `api.telegram.org` asked in its click) and its own consent tick in Smart Trader's settings; security alerts still come during its quiet hours while "Send security alerts during quiet hours" is on (on by default). In the same version, through the keys.land relay already listed and with no new permission (sections 2 and 5): marketdb.info's price lists may come from our own server first, only for those who already allow marketdb.info, with marketdb.info itself as the fallback; and while Phishing and scam protection → Outside links is on (off by default, the browser extension only), one list of phishing, scam and gambling sites from our server at most once a day (once an hour until the first one has come), the links you open checked on your computer and never sent. Section 5 also names steamprice.com among the sites only your click opens (the Dota 2 "check at steamprice.com" button, with the inventory's SteamID64 in the address, and the item links to its Legacy, bugged items and Kinetic pages, with nothing about you or the item) and marketdb.info's attribute pages a Dota 2 item can link to; and it corrects what this policy told you: the relay's row now names the server's state read after each CS2 price list (since 1.22.0), and the level calculator's "Buy sets" menu has had partner links since 1.22.12 (section 5), so section 7 no longer says there are no affiliate links. Your choice about the optional services, the keys.land relay's switch and your consent to automation stay as they were. Because this is a new recipient and these words correct what this policy told you, the effective date changes and the extension shows its data notice again, once (its version 18).
2026-11-13 (1.23.9) — the versions 1.23.1 to 1.23.8 bring a new kind of data kept on your computer and a new read of your own listings, with no new recipient and no new permission (sections 2 and 4): one copy of your own My listings in the Steam site's IndexedDB, shown only if under 24 hours old, so that the next visit shows a long list at once; for Steam's wallet limit, the total of your own listings, counted on My listings with your Steam session (one request per 100 listings) and kept in the extension's storage, while your wallet balance and Steam's limits are read from the page each time and never kept, logged or sent; the answers of Steam's reads for the price check of My listings (10 minutes) and the price histories the selling tools read (15 minutes), public market numbers only; and the addresses of the games' icons that Steam's own pages name, for the settings' tabs. It also corrects what this policy told you: since 1.23.1 "Load all" next to the "Sort" list of the inventory can go through steamapis.com, as the other loads, only with your own key and under the same rules (section 5). Section 5 now names BotFather by its link, and the partner check buttons of the trade offers pages and the trade history, off by default since 1.23.4; in Ukrainian and Russian this policy now calls the security alerts "попередження" and "предупреждения", as Smart Trader's settings do. The License Agreement shown with the data notice has a new version of the same date (its sections 3, 8, 11 and 15; its section on automation is unchanged). Your choice about the optional services, the keys.land relay's switch and your consent to automation stay as they were. Because this is a new kind of data and these words correct what this policy told you, the effective date changes and the extension shows its data notice again, once (its version 19).
2026-11-17 (1.24.3) — a new recipient under the box "Use the optional third-party services and sites" (section 5): SteamLadder (steamladder.com) receives the public SteamID64 of a profile or trade partner you look at, in the address of that profile's reputation page, only while "SteamLadder reputation" is on in Settings → Profiles & reputation (off by default); nothing of the page is kept but the numbers of positive and negative entries, the points and the level, cached for 6 hours. The extension shows its data notice again (its version 20).
2026-11-18 (1.24.6) — two settings of section 5 are now on by default: for new installations, and once on every existing installation that still had them off, whether left as they were or turned off (the update turns them on one time; if you turn them off after it, they stay off): "steamrep.com reputation" (the profile is looked up in the saved copy of steamrep.com's last list of banned profiles in your browser; nothing about you is sent) and "SteamLadder reputation" (SteamLadder is still asked only while the box "Use the optional third-party services and sites" is ticked; without it nothing goes to steamladder.com). No new kind of data, recipient or permission: these services and what they receive are those listed since 1.24.3, so the data notice you agreed to stays (its version 20) and the effective date is unchanged.
2026-11-21 (1.24.12) — with "Check whether my own listings of the same item are already the cheapest" on, the prices at which Smart Trader listed each item are kept in the browser and a bulk sale may read My listings first (sections 2 and 4). No new kind of data, recipient or permission: the same listings and the same reads of My listings as before, so the data notice you agreed to stays (its version 20) and the effective date is unchanged.
2026-11-22 (1.24.13) — this policy now names two kinds of data kept on your computer that it did not name before (section 2): your own item prices set in the Price editor (since 1.24.9), which Smart Trader shows instead of the market's prices and, while "Use my own prices from the Price editor" is on, sells at (since 1.24.12), and the items you ticked "Notify me when it becomes tradable" in their inventory card (since 1.24.1); neither is sent anywhere. Section 4 now names the requests to Steam of "Merge split stacks" (Steam's Inventory Service, after your confirmation) and of auto accept through Steam's Web API with the page's token, the reads for a big trade still in progress, the listing pages and "Remove ticked listings" of Smart Trader's panel on the item pages of Steam's new market, and My listings with more than 2,000 listings. Section 5 no longer names the keys.land relay's Steam conversion figures (not asked since 1.24.1: the cash-out fee is worked out on your computer) and says that every answer of our server must carry a valid digital signature. No new recipient and no new permission. Because these are kinds of data this policy did not name and these words correct what it told you, the effective date changes and the extension shows its data notice again, once (its version 21).
2026-11-25 (1.24.16) — the Steam inventory's new order by gems ("Gems: most first" and "Gems: fewest first" in the "Sort" list) keeps in the browser Steam's gem values of the item types found in that inventory (section 2: the numbers of the game, of the item type and of the border with the number of gems, each value used for 7 days; no item and no account), read from Steam only while the Steam inventory is shown in that order, by the same request that already reads an item's gem value before you turn it into gems. A row of your own prices in the Price editor now also keeps whether you ticked "Protect from selling" for it, and a count of such rows is kept next to the count of the rows (section 2): Smart Trader does not list such an item on the Steam Market. A Steam Community page that comes without its web token gets it from the Steam store: the extension's background part reads the store's token request (`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, the one Steam's own store pages make) with your store cookies and gives the token to that page alone, which uses it only for the account it shows; nothing of it is stored or written to the diagnostic log (sections 3 and 4). No new kind of data, recipient or permission: one more cache of Steam's own item data, read by a request Smart Trader already made, one more field of the record of your own prices, and the web token Smart Trader already used, read from Steam's store (a site the extension already works on), so the data notice you agreed to stays (its version 21) and the effective date is unchanged. The settings dialog no longer keeps which "Advanced settings" blocks were left open (it deletes that old value from the Steam site's `localStorage` when it opens there), so sections 2 and 8 no longer name it.
2026-11-26 (1.24.17) — Steam has retired its classic market pages: Smart Trader's own lists on Steam's market pages (My listings with the listings awaiting confirmation and those on hold, the market history, "Market confirmations" and "Market Classic") read your listings and your market history through the requests of Steam's new market pages with your Steam session, and the prices of many items at once and Market Classic's popular items through the market's search, 100 items a request (section 4); they keep Market Classic's lists for 10 minutes, the market ids of the items Steam's multisell page names, the copy of My listings in parts and a few small switches with your wallet's fee constants, never a balance (section 2). Smart Trader never confirms a listing and never reads your mobile authenticator's data. The setting that wrote Steam's `bMarketOptOut` cookie is gone (section 2). Smart Trader's buttons now remove your listings and cancel the ones that wait for your confirmation through the requests of Steam's own pages, one at a time after your click (section 4); your inventory page, while it shows items whose listings wait, reads Steam's list of your listings again by itself, at most every 30 seconds (section 4); the listings that wait keep their listing's number on Steam and a run keeps a small record of its progress (section 2). Smart Trader's own list of your buy orders on Steam's market pages reads them with your Steam session by Steam's own request `QueryMyBuyOrders` or from Steam's list `mylistings`, which already carried them, the same buy orders its marks read on Steam's classic pages; its "Cancel selected" and "Cancel all" cancel buy orders one request per order after your click, only while their new row is turned on (section 4); the buy orders are kept in the page's memory only. The market's search reads its pages at least 2 seconds apart (section 4). Steam's older search of 10 items a request, which no longer answers, is no longer asked: where the market's search cannot be used, prices are asked item by item (section 4). The five reputation settings of section 5 are on by default, and once on every existing installation where any of them was off, whether left as it was or turned off by you (the update turns them on one time; if you turn one off after it, it stays off): "backpack.tf trust", "SteamTrades reputation" (with your steamtrades.com cookies, as before), "CSGO-Rep reputation", "SteamLadder reputation" and steamrep.com (the profile is looked up in the saved copy of steamrep.com's last list of banned profiles in your browser; nothing about you is sent). A site that is off shows nothing and receives nothing. backpack.tf stays off while "Team Fortress 2: work with this game's items" is off, CSGO-Rep while "Counter-Strike 2: work with this game's items" is off, and backpack.tf, SteamTrades, CSGO-Rep and SteamLadder are still asked only while the box "Use the optional third-party services and sites" is ticked; without it nothing goes to these sites. When Steam answers that a listing's price cannot be changed in place now, the time of that answer is kept in your browser for 15 minutes, so every tab of My listings offers remove + list at once; nothing about the listing is kept (section 2). While "Relist (remove and list again) with Smart Trader's buttons" is on, a relist keeps a journal of the listings it takes off the market in a database of its own in your browser (`ct-journal`: each listing's game, context and item ids, its number, the item's name, its units, its old and new price and its state, and for an item of several units of one name the ids of that name's items from before the removals), with one small mark of the run in the extension's storage, until each listing is listed again, "List again", "Check now" or "Forget" settles it, or 14 days pass; a listing at which Steam applied another price than a price change in place sent keeps its number in the extension's storage for 30 days, so that it is not sent again; nothing of it leaves your browser (sections 2 and 8). These changes bring no new kind of data, recipient or permission: the same reputation sites receiving what this policy has named since 1.24.3, the same listings, market history and market prices Smart Trader read before, now through the requests of Steam's new market pages, and the same removals of your own listings; by themselves they would have kept the data notice you agreed to (its version 21) and the effective date. This version also brings a new read with your Steam session and a new permission (sections 2 and 3): when a Steam Community page comes without its web token, the extension's background part first reads the web token your Steam Community sign-in carries, from the one cookie `steamLoginSecure` of `steamcommunity.com`, with the browser's permission "cookies", new in this version (the browser shows no warning for it), and without one asks the store as before; that token, and the store's too, now stays in the memory of the extension's content script in that tab, which makes the requests to Steam's Web API that Smart Trader already made, only for the account the page shows: Smart Trader's code in the page gets neither, and nothing of either is stored, written to the diagnostic log or sent anywhere else. Without a token, the trade window and the sent offers button in Steam's header now say so instead of showing nothing (the trade window's line and the button's short note at most once a day); only the times of those two notes are kept. The "in trade" marks now show on your own inventory page too: there they read your active offers through the same Web API request the trade window already made (section 4, which now names it), once per page view at most and not at all while a list less than 90 seconds old is kept, and the short-lived copy of your items' ids they keep is named in section 2. Because this is a new read with your Steam session and a new permission, the effective date changes and the extension shows its data notice again, once (its version 22).
2026-11-27 (1.24.19) — a new optional recipient: Anthropic (`api.anthropic.com`), for the AI assistant's chat with your own Claude API key (section 5; the key, section 3; the conversation, section 2), off by default and not under the box of the optional services: its own switch on the options page (the browser's permission of `api.anthropic.com` asked in its click) and the switch "AI Agent" in Smart Trader's settings. Sent, only when you send a message in its window: the text you typed, the conversation so far (or a summary of its older part) and Smart Trader's own instructions with the descriptions of its settings, and, when a question needs it, what the assistant's read tools take from the page you have open (counts, the inventory's value, at most 30 market names of your items, values of Smart Trader's settings; never a key, a token, a consent or your wallet balance; not kept), to Anthropic under your own account. When you ask for it, the assistant can also propose a change of display settings in Smart Trader's own dialog and prepare a sale in the bulk sale's own review: nothing changes and nothing is listed without your click there, and nothing more is sent than your choice (applied or cancelled, the counts of the items to list and of those left out; never a price) or why nothing was offered (the reasons a change was refused, a switch that is off, names not found, a sale still being priced). A prepared sale makes the bulk sale's own requests to Steam (the whole inventory loaded, the listings waiting for your confirmation and the prices read, as its button does) when the assistant prepares it, before your click in the review. Kept on this computer: the conversation for 7 days while "Remember conversations" is on (otherwise until the browser closes), deleted at once by "Clear chat" and when either switch is turned off; the day's cost estimate and the daily limit, which stay with the key when a switch is turned off (section 2). Voice, off by default and only on this device: with "Voice input" on, the chat's "Voice" button opens a window of the extension where the browser recognizes your speech with its on-device recognition only (the microphone is asked for the extension, never for a Steam site; without the browser's on-device language pack nothing is recognized, and the browser's own server recognition is never used); the text you keep goes into the chat's message box for you to edit and send. With "Read replies aloud" on, replies are read by a voice installed on this computer only. No audio is recorded, kept or sent by Smart Trader, to Anthropic or to anyone; a language pack, if needed, is downloaded by the browser itself after your click. The License Agreement shown with the data notice has a new version, 2026-11-25 (one sentence in its section 7: the assistant's answers are not financial advice; its section on automation is unchanged). Your choice about the optional services, the keys.land relay's switch and your consent to automation stay as they were. Because this is a new recipient, the effective date changes and the extension shows its data notice again, once (its version 23).
2026-11-28 (1.24.20) — this policy corrects three things it told you; these words change nothing in what the extension does. Section 5 said that, while the box of the optional services is not ticked, prices come from the Steam Market only: they also come through the keys.land relay, our own server (KEYS.LAND's prices of keys, tickets and gems, the CS2 price lists from cs2.sh and the TF2 key price in refined), which is allowed from the start, has its own switch and was already listed in its row of section 5. Section 3 said that no cookie is ever written or removed: that holds for the permission "cookies", whose one read it now describes in full (the browser's list of cookie stores is asked, to find the tab's own store); apart from it, Smart Trader's page code writes Steam's `birthtime` cookie for one setting and removes `bMarketOptOut` once, as section 2 already said. Section 5 also says that the "check at cs2.sh" button is not shown for now. The data notice's and the options page's lines about the keys.land relay are corrected too: they still named the relay's Steam conversion figures, which are no longer asked, and said that the relay is asked only while KEYS.LAND prices are on; they now name what the relay's row of section 5 names (KEYS.LAND's prices only while they are on; the CS2 price lists from cs2.sh, marketdb.info's lists as our server keeps them, the TF2 key price in refined, SteamRep's last list of banned profiles and the list of sites for the outside links check, each under its own setting). This section's first paragraph is narrowed in the same change, and we say so plainly: it used to promise that a change which corrects what this policy told you also changes the effective date and shows the data notice again; it now promises that for a new kind of data, a new recipient, a new permission or a new read with your Steam session, while a correction of wording that brings none of these, like this one, is listed here as a dated entry and keeps the notice. By the earlier wording this entry would have shown the notice again. No new kind of data, recipient or permission: the same requests and the same cookies as before, each already named in this policy, so the data notice you agreed to stays (its version 23) and the effective date is unchanged.
2026-11-28 (1.24.21) — this policy now names a request to Steam that the extension already made and that it did not name (sections 2 and 4): Steam's wallet request (`GET steamcommunity.com/market/userbillinginfo`, with your Steam session; a read that changes nothing on your account), made since 1.24.17 at the start of a sale, at "Continue" of a sale paused at the wallet limit and when Steam refuses a listing, before the runs of My listings that relist, list again or raise a price, and when the kept fee constants cannot be relied on, and since 1.24.19 when the relist review window opens. It reads your wallet's fee constants and, for Steam's wallet limit, your wallet balance, the funds on hold and Steam's limits. Sections 2 and 4 said that the balance, the funds on hold and the limits come from the page: on Steam's new market pages, which carry no wallet data, and where a newer answer is needed, they come from this request. Only the fee constants are kept (section 2 now also names their time and where they came from); the balance, the funds on hold and the limits stay in the page's memory until the page is closed and are never stored, never written to the diagnostic log and never sent anywhere. From this version "Change price…" on a listing and "Change price ×N…" on a stack of listings in My listings make the same request when no fee constants are kept for your wallet's currency, so that the question can open: the same request and the same data, on one more occasion. Section 5 now also says that, from this version, the "cs2.sh" link in the title of the table "Prices on marketplaces (cs2.sh)" on a CS2 item's page of the Steam Market opens the item's own page on cs2.sh, with the item's market name and the Doppler phase chosen in the table in the address, where it opened cs2.sh's first page before: an ordinary link opened only by your click, as "View in cs2.sh" already is, and Smart Trader itself still makes no request to cs2.sh. This entry also corrects the entry of 2026-10-16 (1.12.14) in this list, which says that another build of Smart Trader opens the 3D viewer in a separate pop-up window: that build no longer exists. Smart Trader is the browser extension only, and its 3D View button shows 3dview.cs2inspects.com in a window of the extension's own and the other viewers in a tab, or every viewer in a tab when "Where the 3D View button shows the viewer" says so (section 5); that entry stays as it was written, as every dated entry does. No new kind of data, recipient or permission: the same wallet data Smart Trader read before, from Steam itself, and a link to a site this policy already names, with what "View in cs2.sh" already puts in the address, so the data notice you agreed to stays (its version 23) and the effective date is unchanged.

### 10. Contact
ggggggdev@gmail.com

Smart Trader is an independent project. It is not affiliated with, endorsed or sponsored by Valve Corporation. Steam
and the Steam logo are trademarks and/or registered trademarks of Valve Corporation in the U.S. and/or other countries.

---

## Українська

**Діє з:** 2026-11-27 · **Контакт:** ggggggdev@gmail.com

Smart Trader додає інструменти для обміну на сторінки Steam: зведення пропозицій обміну й ціни предметів, швидше
прийняття вибраних вами пропозицій, помічники для інвентарю й торговельного майданчика, підсумки історії обмінів,
перевірку репутації партнерів, попередження про фішинг і скам і сповіщення на робочому столі. Ця політика описує
всі дані, з якими працює розширення, куди вони йдуть і як їх видалити. Вона відповідає коду розширення; якщо код
почне інакше поводитися з даними, зміниться і ця політика, і повідомлення в розширенні, а розширення знову попросить
вашої згоди, перш ніж щось робити.

### 1. Нічого не відбувається без вашої згоди
Після встановлення розширення показує повідомлення про дані. Доки ви не натиснете «Погоджуюсь», нічого не працює
на сторінках Steam і запитів немає; зберігається лише службовий стан встановлення (які додаткові сервіси ввімкнено,
лічильники діагностики), без особистих даних.

### 2. Дані на вашому комп’ютері
Зберігаються у вашому браузері на цьому комп’ютері — у сховищі розширення (`chrome.storage.local`), а для більших
кешів у власній IndexedDB сайтів Steam (див. після цього списку) — і нікому не надсилаються, зокрема й нам:
- ваші налаштування Smart Trader і стан його панелей і турів;
- мітки предметів і нотатки, які інструменти ведуть про предмети;
- збережені вами посилання для обміну (вони містять токен посилання партнера, а після прочитання — нікнейм партнера й
  адресу його аватара) і ваше власне посилання (з вашим нікнеймом і адресою аватара);
- підсумки й кеші з відкритих вами сторінок: підсумки історії обмінів та інвентарю, описи предметів, ціни
  торговельного майданчика, результати перевірки репутації, списки друзів, записи прийнятих вами пропозицій (з нікнеймом
  партнера), історія кошика магазину; ціни ключів, білетів і гемів, востаннє прочитані з Telegram-каналу KEYS.LAND
  (шість цін, номер і час поста, коли сторінку прочитано і чому останнє читання не вдалося, якщо так: не довше тижня);
- ваш власний нікнейм для кожного акаунта (добу), щоб сповіщення на робочому столі могло бути підписане ним; предмети
  трейдів, надісланих з цього браузера (назви й зображення; 60 трейдів на акаунт, 5 акаунтів, не довше 15 днів), щоб
  сповіщення про прийняття такого трейду могло їх назвати;
- ідентифікатори ваших власних предметів, які є у ваших активних трейдах (лише гра, контекст і номер кожного предмета:
  без назв, трейдів і контрагентів), на 90 секунд, щоб вікно трейду або сторінка вашого інвентаря, відкриті одразу
  після цього, могли позначити їх «у трейді», не питаючи Steam знову; замість них, після того як трейд надіслано,
  прийнято, відхилено чи скасовано з цього браузера, лише час цього, а на 5 хвилин після читання цього списку, яке
  нічого не дало, лише його час, SteamID64 вашого акаунта і слово про причину;
- ваші лоти, які ще чекають вашого підтвердження (у мобільному застосунку Steam чи поштою), щоб інструменти продажу
  ніколи не виставляли ці предмети знову; кожен зберігається не довше тижня, з номером свого лота в Steam
  (щоб предмет знову був вільний, щойно цей лот скасовано);
- те, що інструменти наборів карток читають із ваших власних значків Steam: розміри й списки карток наборів, ваші
  рівні значків і скільки копій кожної картки у вас є (зберігаються з одностороннім хешем вашого акаунта, тож інший
  акаунт, що входить у цьому браузері, їх не бачить), а також рівень і XP вашого акаунта; рівні значків чужого профілю
  тримаються лише поки відкрита його сторінка й не зберігаються;
- ваш вибір у параметрах розширення (додаткові сервіси, звук);
- чи можуть працювати інструменти на сторінках backpack.tf: одне «так / ні», яке код Smart Trader на сторінках Steam
  копіює з налаштувань («Сторінки backpack.tf» і перемикач гри «Team Fortress 2»), щоб фонова частина розширення
  завантажувала ці інструменти на backpack.tf лише поки ввімкнено обидва;
- ваш API-ключ pricempire, якщо ви задасте його на сторінці параметрів розширення (ніколи на сайті):
  зберігається у власному сховищі розширення окремо від налаштувань (його власна база
  даних, яку не може прочитати жодна вебсторінка й жодна частина розширення, що працює на сторінці), ніколи не
  передається сторінкам Steam, фонова частина розширення надсилає його лише до pricempire (розділ 5);
- ваш API-ключ steamapis.com, якщо ви задасте його на сторінці параметрів розширення (ніколи на сайті):
  зберігається у власному сховищі розширення окремо від налаштувань (його власна база даних, яку не може прочитати жодна вебсторінка й жодна частина розширення, що працює на сторінці), ніколи не передається сторінкам Steam, фонова
  частина розширення надсилає його лише до steamapis.com (розділ 5); і, лише в цьому браузері, скільки запитів пройшло
  через нього (цього місяця, сьогодні) та їхній звичайний час;
- те, що потрібно Захисту від фішингу та скаму (окрема вкладка в налаштуваннях Smart Trader; експериментальна
  функція, типово вимкнена: ніщо з цього пункту не читається й не зберігається, доки ви не ввімкнете
  одну з її перевірок; кожна перевірка — власний перемикач), щоб помітити зміну, — лише як односторонні ключовані хеші (відбитки, зроблені на цьому комп’ютері з
  випадковим ключем цього встановлення; самих даних з них не прочитати): сесії й пристрої зі списку авторизованих
  пристроїв вашого акаунта і рядки e-mail, телефону й Steam Guard вашого акаунта; трейди, надіслані з цього браузера
  (не довше 15 днів); трейди, які ви скасовуєте на сторінках трейдів Steam (не довше 15 днів, щоб власне скасування
  ніколи не сприймалося як ознака фішингу); сесії, трейди й співрозмовники, яких ви позначили «Так, це я» чи «Це інша людина»; сесії й
  трейди, про які вже було попередження (щоб воно не повторювалося на кожній перевірці: попередження про пристрій, закрите через
  ×, повертається наступного дня, якщо досі актуальне); крім них — час спроб автоматичного скасування (для межі 5 на
  годину), скільки предметів має ваш власний інвентар на сервері Steam для кожної гри (лише кількості, без предметів),
  коли перевірка ваших трейдів почалася для вашого акаунта, ключований хеш партнера трейду, який цей браузер саме
  надсилає (10 хвилин), ваші власні трейди, скасовані десь інде (як хеші, 40 хвилин), скасування, що ще в черзі, і яка
  вкладка веде перевірку. Слова відкритого попередження безпеки (назва й місце пристрою, SteamID і нікнейм партнера, номери
  трейдів, яких воно стосується) зберігаються лише в цьому попередженні, доки ви на нього не відповісте чи не закриєте його, не довше
  24 годин; попередження про самозванця в чаті так само зберігає своїми словами два порівняні нікнейми й SteamID співрозмовника.
  Якщо стеження за трейдами вимкнено, захист тримає фонове стеження за трейдами для своєї перевірки трейдів, з його
  звичними записами: SteamID вашого акаунта з лічильниками трейдів і номери прочитаних ним прийнятих надісланих трейдів.
  Список друзів вебчату та його відкриті особисті чати (імена, імена, які ви дали друзям, аватари; групові чати —
  ніколи) читаються на вашому комп’ютері, поки відкрита сторінка чату, і не зберігаються — крім слів відкритого попередження
  (вище). Ваші сторінки вхідних і
  надісланих трейдів, прочитані для перевірки прихованих надісланих трейдів і перевірки предметів трейду
  (предмети кожного трейду), порівнюються з тим, що показує сторінка, у пам’яті й не зберігаються (їхні трейди,
  партнери, предмети та ігри предметів не зберігаються; лише попередження, яке здіймає одна з перевірок, зберігає своїми
  словами номери трейдів, яких воно стосується, — щонайбільше 10 — і, для прихованого трейду, надісланого не з цього
  браузера, SteamID і нікнейм його партнера, доки ви на нього не відповісте чи не закриєте його, не довше 24 годин). Нічого
  з цього нікуди не надсилається, крім самого тексту сповіщення вашому власному Telegram-боту, коли ви його вмикаєте (розділ 5);
- (лише розширення браузера) поки ввімкнено «Захист від фішингу та скаму» → «Попереджати перед переходом за зовнішніми посиланнями …»: список сайтів, які публічні списки називають фішинговими, шахрайськими чи сайтами азартних ігор, завантажений з нашого сервера (розділ 5) і збережений у власній базі даних розширення з його міткою, часом і кількістю сайтів, часом завантаження й останньої спроби та словом останньої помилки, якщо вона була; нічого про вас. Посилання, яке ви відкриваєте через сторінку Steam «Leaving Steam», перевіряється за ним на вашому комп’ютері лише за назвою його хоста, і нічого з цієї перевірки не зберігається й не надсилається. Список лишається, доки його не замінить новіший; «Видалити всі дані Smart Trader» видаляє його;
- останні курси ключа в реф, прочитані з нашого сервера (два числа, їхній час і мітка сервера), і ціна ключа, прочитана зі сторінки backpack.tf, яку ви відкривали, з її часом; нічого про вас;
- поки ввімкнено Репутація → «steamrep.com»: останній список заблокованих профілів SteamRep, завантажений з нашого сервера (розділ 5), з його часом і міткою; нічого про вас. Профіль перевіряється за ним на вашому комп’ютері; «Видалити всі дані Smart Trader» видаляє його;
- вартість ваших власних інвентарів біля балансу гаманця, для кожного акаунта (щонайбільше трьох): джерело
  цін, підсумки, кількості предметів і час — ніколи предмет, назва чи список, під SteamID акаунта;
- власні курси Steam для валют у вжитку (вашого гаманця й вибраної в «Показувати ціни у валюті»): кожен
  курс із часом читання, ринковий ідентифікатор еталонного предмета, з якого його прочитано, а після невдалого читання —
  його час і скільки невдач було поспіль — нічого про вас; курс використовується щонайбільше тиждень, «Очистити кеш цін»
  (Загальні → Інструменти) видаляє їх;
- для кнопки, що блимає в шапці Steam, для кожного акаунта під його SteamID: ідентифікатори ваших
  надісланих трейдів, що чекають на підтвердження в мобільному застосунку Steam або поштою (щонайбільше 100, кожен
  щонайбільше 15 днів), і час трейдів, надісланих із цього браузера за останню годину (щонайбільше 20); видаляються,
  поки налаштування цієї кнопки вимкнене;
- для кількостей предметів у шапці Steam, для кожного акаунта під його SteamID (щонайбільше три акаунти):
  крім кількості в кожному інвентарі й часу, коли її прочитано, — трейди на утриманні, предметів яких чекають ці
  кількості (id трейд-оферу, коли Steam завершує утримання і в які з ваших інвентарів — номери гри й контексту —
  надійдуть його предмети; щонайбільше 50, кожен до доби після кінця утримання), і час найновішого трейду, побаченого
  на ваших власних сторінках історії трейдів або трейд-оферів — лише кількості, ідентифікатори й час, без назв
  предметів;
- темп Quick accept: скільки мілісекунд на предмет Steam витратив на чисті прийняття 20 предметів і більше
  в цьому браузері (останні 10 для кожної гри й для всіх ігор), для його зворотного відліку й довших очікувань, поки
  Steam повільний, — лише числа, без трейдів і без акаунта;
- коли сповіщення про продажі на вкладці «Сповіщення» ввімкнено («Продажі на Ринку Steam», вимкнено, доки
  ви їх не ввімкнете), один запис для акаунта цього браузера, під його SteamID (вхід в інший акаунт починає його
  заново, нічого не повідомляючи про попередній): найновіші продажі ваших власних лотів на Ринку Steam, які цей браузер
  побачив і про які ще не сповістив (ринкова назва предмета, скільки заплатив покупець і скільки отримали ви з id
  валюти Steam, час продажу — для 12 найновіших; для старіших лише їхня кількість і загальні суми за кожною валютою, з
  часом найдавнішого з них), час найновішої події вашої історії Ринку (виставлення чи зняття лота, покупка, продаж) з
  id лотів і покупок Steam лише продажів цієї секунди (щоб рахувати кожен продаж один раз) і
  час останнього читання вашої історії Ринку та останнього сповіщення — для одного сповіщення за період; нічого про
  покупця; коли ви вимикаєте сповіщення, запис лишається як є, «Видалити всі дані Smart Trader» видаляє його;
- для ліміту гаманця Steam (Steam не приймає лот, з яким баланс вашого гаманця разом із вашими лотами
  перевищив би його): сума ваших власних лотів (їхня кількість, скільки платять покупці й скільки отримуєте ви, у сотих
  частках валюти вашого гаманця, і час підрахунку), один запис для акаунта, що ввійшов, під його SteamID (інший акаунт
  чи інша валюта починає його заново). Баланс вашого гаманця, кошти на утриманні й ліміти Steam читаються зі сторінки
  щоразу, коли перевіряється лот, або із запиту Steam про гаманець, названого в розділі 4 (його відповідь лишається в
  пам’яті цієї сторінки, доки сторінку не закрито), і не зберігаються, не пишуться в діагностичний журнал і не надсилаються;
- адреси значків ігор (CS2, TF2, Dota 2 і власного значка Steam), як їх називають дані власних сторінок
  Steam, перевірені як адреси картинок Steam, щоб їх показували вкладки налаштувань; нічого про вас;
- скільки трейдів у вас було з кожним торговим партнером і дні першого й останнього з них — лише як
  односторонні ключові хеші SteamID партнера з кількостями й днями (без імен, без предметів), для кожного акаунта
  (щонайбільше п’ять, по 2 000 партнерів), разом із ключовими хешами 4 000 найновіших трейдів (id трейд-оферу або
  партнера з хвилиною трейду) і їхніми днями, щоб рахувати кожен трейд один раз, і тим, наскільки прочитано історію
  трейдів, зібрані зі сторінок історії трейдів, які ви відкриваєте, трейдів, які ви приймаєте, і ваших надісланих трейдів, які стеження за трейдами читає прийнятими; Захист від фішингу та скаму показує
  «Жодного трейду з <дата>» на трейді від партнера, якого в ній немає. Нічого нікуди не надсилається; «Забути історію
  партнерів» (налаштування Smart Trader → Захист від фішингу та скаму) видаляє її;
- ваші власні ціни предметів, задані в Редакторі цін (налаштування Smart Trader → Редактор цін): у кожному рядку
  ринкова назва предмета й показана назва, його гра, шлях картинки Steam, для ціни одного конкретного предмета
  («Цей предмет») ідентифікатор цього предмета, ціна і її валюта, час, коли її задано, і те, чи поставили ви в
  цьому рядку галочку «Захист від продажу»; разом із ними список ігор вашого інвентаря для редактора (назви й
  кількість предметів), під SteamID64 вашого акаунта (список іншого акаунта читається як порожній), щонайбільше
  5 000 рядків, у базі `ct-cache` сайту steamcommunity.com (нижче), з невеликим підсумком їхньої кількості й
  кількості рядків із галочкою «Захист від продажу» у сховищі розширення, щоб інші ваші вкладки Steam побачили
  зміну і щоб Smart Trader нічого не виставляв на продаж, доки не прочитає рядки з галочкою. Smart Trader показує
  їх замість цін ринку, а поки ввімкнено «Використовувати мої власні ціни з Редактора цін», продає за ними; предмет
  рядка з галочкою «Захист від продажу» (рядок «За назвою»: будь-який предмет із цією назвою) він не виставляє на
  Ринок Steam незалежно від того, ввімкнено це налаштування чи ні; вони нікуди не надсилаються. Їх видаляють
  «Видалити», «Прибрати відсутні» й «Очистити все» Редактора цін, а також «Видалити всі дані Smart Trader»;
  «Очистити кеш предметів» і «Очистити кеш цін» їх не чіпають; файл резервної копії налаштувань, який ви
  експортуєте, теж їх містить;
- предмети, які ви позначили «Сповістити, коли можна буде обміняти» в їхній картці в інвентарі: гра, ідентифікатор
  предмета й дата, яку дає Steam, під SteamID64 вашого акаунта, щонайбільше 200 предметів, щоб вам сказали, коли
  настане дата; предмет прибирається, щойно вам сказали, коли він покидає ваш інвентар або коли ви знімаєте
  позначку; нічого нікуди не надсилається (саме сповіщення йде вашому власному Telegram-боту, лише якщо ви його
  ввімкнули й позначили цей вид, розділ 5);
- коли Smart Trader востаннє казав вам у шапці Steam і у вікні трейду, що Steam не дав вебтокена (розділ 3): лише ці
  два часи й нічого більше, щоб казати про це не частіше ніж раз на день;
- для AI-помічника (розділ 5): його розмову (набрані вами повідомлення, його відповіді, їхній час і оцінку вартості, а також підсумок старшої частини), лише поки помічник увімкнено, у власній базі розширення 7 днів, поки ввімкнено «Пам’ятати розмови» (типово ввімкнено), інакше в пам’яті браузера до його закриття; «Очистити чат» одразу її видаляє, і вона видаляється, коли вимикається будь-який із перемикачів помічника (його картка на сторінці параметрів чи «AI-агент» у налаштуваннях Smart Trader); денну оцінку вартості (одна сума за день цього комп’ютера, що зростає після кожної відповіді; новий день починає її з нуля), денний ліміт, який ви встановили на сторінці параметрів (зберігається лише після того, як ви його змінили; інакше 1 долар на день), і ваш ключ Claude API (розділ 3): ці три лишаються, коли перемикач вимикається, доки ви не натиснете «Забути ключ» (ключ) або «Видалити всі дані Smart Trader» (усі три);
- ваша відповідь на повідомлення про дані й ваше прийняття Ліцензійної угоди: лише її версія, час і ваш вибір щодо
  автоматизації (автоприйняття, автоскасування), без даних акаунта; сторінка параметрів розширення (Огляд)
  показує їх у рядку діагностики під повідомленням про дані разом зі станом додаткових сервісів та id розширення, а
  також лічильники, що зберігаються лише в пам’яті браузера, доки його не закрито: скільки разів від запуску браузера
  показано повідомлення й чому та скільки читань сховища розширення не вдалося.

Більші з цих записів зберігаються не в сховищі розширення, а у власній IndexedDB сайтів Steam у вашому
браузері (база даних `ct-cache` сайту steamcommunity.com, а також store.steampowered.com, коли сторінки магазину
користуються цими кешами): описи предметів (на сторінці Steam не англійською — разом з англійськими описами з розділу
4: там щонайбільше 20 000 класів предметів, інакше 5 000; англійський опис запитується знову через 30 днів), ціни
Торгового майданчика спільноти й ціни книг заявок, набори карток і рівні значків, предмети надісланих вами трейдів,
історія партнерів, журнал часу Quick accept (ідентифікатори трейдів лише як короткі коди), назви предметів, які
пропонують налаштування шапки, та історія книги заявок кожної відкритої вами сторінки предмета для індексу
страху й жадібності (час, кількість лотів і заявок на купівлю, спред та індекс: рядок на годину за 7 днів, рядок на
день до того, щонайбільше 30 днів і 500 предметів); також одну копію ваших власних «Моїх лотів» (номер
кожного лота, назву, гру й зображення предмета, дві ціни й дату виставлення, як їх показав Steam, з коротким кодом
вашого акаунта, а не самим SteamID; показується лише молодшою за 24 години; записується лише після того, як прочитано
всі сторінки Steam списку від 300 лотів), щоб наступний візит одразу показав список, поки вантажаться сторінки Steam;
а також відповіді Steam для перевірки цін «Моїх лотів» (10 хвилин) та історії цін, які читають інструменти продажу
(15 хвилин): лише публічні числа ринку. Нічого з цього нікуди не надсилається. Копію ваших власних лотів, яку
зберігають для швидкого показу «Моїх лотів», видаляють, коли ви наступного разу відкриєте «Мої лоти», якщо вона
належить іншому акаунту, іншій валюті гаманця чи іншій мові Steam, застаріла або більше не вживається; на наступній
сторінці Спільноти Steam, яку ви відкриєте, щойно їй більше 24 годин, функцію вимкнено або кеш очищено; і коли ви
відкриєте сторінку ринку без входу в акаунт. «Очистити кеш предметів» (описи, набори карток і рівні, запропоновані
назви) й «Очистити кеш цін» (ціни та історія індексу страху й жадібності), обидві також копію «Моїх лотів»,
у налаштуваннях Smart Trader → Загальні → Інструменти, а також «Забути історію партнерів» їх видаляють;
«Видалити всі дані Smart Trader» на сторінці параметрів розширення теж видаляє цю базу — разом з іншими базами даних
Smart Trader на сайтах Steam (розділ 8). Коли увімкнено «Перевіряти, чи мої лоти того самого предмета вже не найдешевші», ця база
також зберігає ціни, за якими Smart Trader виставив кожен предмет (гра, валюта гаманця, назва предмета, ціна для
покупця, кількість і час, із тим самим коротким кодом вашого акаунта; щонайбільше 30 днів і 5 000 предметів), щоб
масовий продаж не виставляв нижче за ваш власний лот; «Очистити кеш цін» їх видаляє, і вони нікуди не надсилаються.
Для порядку інвентаря Steam за гемами («Геми: спершу більше» або «Геми: спершу менше» у списку «Сортування») ця база
також зберігає вартість у гемах тих типів предметів, які трапилися в цьому інвентарі: номери гри, типу предмета й
рамки, кількість гемів, на які перетворюється один такий предмет, і час, коли її прочитано (це вартість типу предмета
в Steam: без предмета, без ідентифікатора предмета й без акаунта). Її читають зі Steam, лише поки інвентар Steam
показано в цьому порядку, один раз на тип предмета, тим самим запитом до Steam, який читає вартість предмета в гемах
перед його перетворенням на геми, і зберігають, щоб наступного разу порядок з’явився одразу: значення
використовується 7 днів, зберігається щонайбільше 60 000 типів предметів, а давніші значення й ті, що понад це число,
видаляються, коли сторінка інвентаря наступного разу відкривається з вибраним порядком за гемами. «Видалити всі дані
Smart Trader» їх видаляє; «Очистити кеш предметів» і «Очистити кеш цін» їх не чіпають; вони нікуди не надсилаються.
Ваші власні ціни з Редактора цін (вище) теж зберігаються в цій базі.
Для власних списків Smart Trader на сторінках ринку Steam (розділ 4) ця база також зберігає списки найпопулярніших предметів кожної гри для «Класичного ринку» так, як їх дав пошук ринку Steam (назви, зображення, кількості й власні тексти цін Steam: публічні дані ринку, нічого про вас; 10 хвилин), і ринкові ідентифікатори (item_nameid) предметів, які називає сторінка мультипродажу Steam, щоб сторінка предмета могла показати книгу заявок в іншій валюті (публічні числа, які ніколи не змінюються; щонайбільше 5 000, без обмеження віку); копія «Моїх лотів» (вище) зберігається частинами по 500 рядків, і заново записуються лише частини, що змінилися. Сховище розширення зберігає для цих сторінок кілька дрібних значень: чи ввімкнено галочку «Стаки» кожного списку, чи показують «Мої лоти» та історія список Smart Trader чи сторінку Steam, чи розгорнуто власний список ігор головної сторінки ринку, сталі комісії вашого гаманця (його валюта, комісія Steam, типова комісія гри, мінімум ринку й крок ціни, із часом, коли їх збережено, і з тим, чи вони взяті зі сторінки, чи із запиту Steam про гаманець `steamcommunity.com/market/userbillinginfo` (розділ 4), щонайбільше для 3 валют; ніколи не баланс) і те, як Steam записує валюту, адреси ринку, на які Steam відповів своєю сторінкою замість даних (щоб їх не запитували знову одразу, з короткими позначками вашого акаунта й сесії, ніколи не самою сесією), і час, коли список ринку Steam востаннє змінився. Нічого з цього нікуди не надсилається; «Видалити всі дані Smart Trader» видаляє все це. Поки Smart Trader знімає чи скасовує ваші лоти або масовий продаж інвентаря їх виставляє (розділ 4), сховище розширення зберігає в цьому браузері один невеликий запис про цю дію (її вид, скільки в ній лотів, скільки вже виконано, чи її призупинено й коли, а також випадкове слово, що позначає її вкладку: жодного лота, предмета чи акаунта), щоб інша вкладка Smart Trader чекала на неї, а сторінка, закрита посеред неї, могла сказати, скільки встигнуто; кінець дії його видаляє, а запис, старший за 7 днів, більше не використовується й видаляється, коли Smart Trader наступного разу до нього звернеться. Поки Smart Trader перевиставляє ваші лоти, знімаючи їх із ринку й виставляючи знову («Перевиставляти (зняти й виставити знову) кнопками Smart Trader»), він веде журнал цієї дії в цьому браузері, у власній базі даних steamcommunity.com (`ct-journal`), записуючи його перед кожним кроком, щоб сторінка, закрита посеред дії, могла сказати, які лоти знято з ринку й не виставлено знову: один запис на лот, під короткою позначкою вашого акаунта, з номерами його гри й контексту, ідентифікатором його предмета й номером лота в Steam, ринковою назвою предмета, кількістю одиниць, старою й новою ціною одиниці з валютою, його станом (знімається, знятий із ринку, виставляється, неясно), а після нового виставлення ще й надісланими одиницями й номером нового лота; для предмета, якого у вашому інвентарі кілька одиниць однієї назви, також ідентифікатори предметів цієї назви у вашому інвентарі до зняттів цієї дії (до 100 у самому записі; більше зберігаються один раз на дію й назву в окремому записі, щонайбільше 50 000 ідентифікаторів на дію), щоб одиницю, яка повернулася, можна було відрізнити від тих, що лишалися у вас. Разом із ним сховище розширення зберігає одну невелику позначку незавершеної дії (скільки лотів у ній заплановано, ідентифікатор і час дії, коротку позначку вашого акаунта й контрольний код, що відрізняє власні записи журналу від записаних скриптом сторінки: жодного лота, предмета чи ціни). Запис видаляється, щойно його лот виставлено знову (або з’ясувалося, що його так і не знято з ринку), кнопками «Виставити знову» й «Перевірити зараз» у рядку, який показує наступна сторінка ринку чи інвентаря, коли його предмет виставлено знову або продано, кнопкою «Забути» там же і щонайпізніше через 14 днів; записи назв і позначка дії видаляються разом з останнім записом дії; щонайбільше 250 записів. «Очистити кеш предметів», «Очистити кеш цін» і власне скорочення кешів журналу не чіпають; «Видалити всі дані Smart Trader» його видаляє (розділ 8). Ніщо з цього не залишає вашого браузера: журнал ніколи не надсилається, не пишеться в діагностичний журнал і не потрапляє в резервну копію налаштувань. Коли Steam застосовує іншу ціну, ніж надіслала зміна ціни на місці, сховище розширення зберігає номер цього лота з короткою позначкою вашого акаунта щонайбільше 30 днів (не більше 50; без предмета й ціни), щоб Smart Trader сам не надсилав ціну цього лота знову в жодній вкладці; а коли Steam відповідає, що ціну лота зараз не можна змінити на місці, 15 хвилин зберігається час цієї відповіді (нічого про сам лот).

Кілька функцій сторінок також тримають невеликі значення у власному сховищі сайту Steam у вашому браузері
(`localStorage` та IndexedDB сайтів steamcommunity.com чи store.steampowered.com, як-от кеш цін ринку для
інструментів продажу та списки цін увімкнених вами джерел цін: назви предметів із цінами й кількостями, нічого про
вас; також один список цін CS2 (Ринок Steam і п’ять маркетплейсів), який сервер цін keys.land передає з cs2.sh, зберігається типово 60 хвилин («Список cs2.sh: питати знову через» на вкладці CS-2), назви предметів із цінами й кількостями й нічого про вас, видаляється кнопкою «Очистити» на вкладці «Провайдери цін»; також ідентифікатори предметів CS2 на маркетплейсах (Buff, Youpin, C5GAME) для посилань у картці предмета, один файл із того ж сервера, зберігається 24 години, нічого про вас, видаляється тією ж кнопкою «Очистити»; запис списку цін marketdb.info також каже, звідки він (копія нашого сервера цін чи сам marketdb.info), а після невдалого читання нашого сервера зберігається його очікування (його кінець, причина й кількість мережевих збоїв поспіль), нічого про вас; поки ввімкнено розмиття для стрімів, — котре з трьох увімкнено: гаманець, імена, аватари, щоб воно
діяло з першого кадру сторінки), як це роблять і самі сторінки Steam. «Видалити всі дані Smart Trader»
видаляє й ці бази IndexedDB (розділ 8); кілька значень у `localStorage` лишаються, доки ви не очистите дані цього
сайту в браузері. Одне налаштування також записує власний cookie налаштувань Steam, як це робить кнопка самого Steam:
«Пропускати перевірку віку в магазині» (Магазин Steam, типово ввімкнене) записує `birthtime` на
store.steampowered.com: сталу дату народження (1 січня 1980 року), яка відповідає на перевірку віку магазину. Steam
читає його разом зі своїми сторінками; у ньому немає нічого про вас, і нікуди більше він не надсилається. Steam прибрав
класичні сторінки ринку: налаштування, яке записувало для них cookie Steam `bMarketOptOut`, прибрано, а cookie, записаний
попередньою версією розширення, видаляється один раз.

### 3. Ваша сесія Steam і токени
Коли ви користуєтеся сторінками Steam, код розширення на сторінці використовує ідентифікатор сесії та вебтокен,
які тримає сама відкрита сторінка Steam, і токени посилань для обміну. Вони використовуються **лише** в запитах до
Steam (`steamcommunity.com`, `store.steampowered.com`, `checkout.steampowered.com`, `api.steampowered.com`) — так
само, як їх використала б сторінка Steam. Ідентифікатор сесії й вебтокен розширення ніколи не зберігає й не передає
своїй фоновій частині.
Сторінка Спільноти Steam, яка приходить без свого вебтокена, отримує його через розширення. Спершу фонова частина
читає вебтокен, який уже несе ваш вхід у Спільноту Steam: один cookie `steamLoginSecure` сайту `steamcommunity.com`,
прочитаний у браузері з дозволом «cookies» (браузер не показує для нього жодного попередження), з cookie тієї вкладки,
яка просить (для вкладки в режимі інкогніто лише її власні, ніколи не cookie профілю іншого вікна): щоб знайти їх,
вона просить у браузера його список сховищ cookie (`chrome.cookies.getAllCookieStores`: ідентифікатори сховищ і номери
їхніх вкладок, жодного cookie), а для вкладки, якої цей список не називає, cookie не читається взагалі. Через цей
дозвіл жоден інший cookie не читається, не записується й не видаляється; окрім цього, код Smart Trader на сторінці лише
записує власний cookie налаштувань Steam `birthtime` для одного налаштування й один раз видаляє cookie `bMarketOptOut`,
який записала попередня версія, як каже розділ 2. З cookie `steamLoginSecure` фонова частина бере лише токен, і лише такий, що
належить тому самому акаунту, призначений для Спільноти Steam і не спливає протягом 5 хвилин. Якщо такого немає, вона
запитує токен у магазину Steam (`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, той самий запит, який
роблять сторінки самого магазину Steam) з вашими cookie магазину. Будь-який із цих токенів тримається лише в пам’яті
контент-скрипта Smart Trader у цій вкладці, тієї частини розширення, до якої не дістають ні сторінка Steam, ні інші
скрипти на ній: код Smart Trader на сторінці отримує замінник, який нічого не вартий поза розширенням, а сам
контент-скрипт робить запити цього коду до `api.steampowered.com`, названі в розділі 4, з токеном, лише для акаунта,
який показує сторінка. Токен ніколи не зберігається, не пишеться в діагностичний журнал і нікуди більше не
надсилається; його запитують наново, коли він спливає або Steam його відхиляє. Без токена вікно трейду й кнопка
надісланих трейдів у шапці Steam кажуть про це (відкрийте один раз магазин Steam, потім перезавантажте сторінку;
або, якщо браузер тепер увійшов в інший акаунт Steam, перезавантажте сторінку), а не показують порожнечу; рядок у
вікні трейду й коротка підказка кнопки з’являються не частіше ніж раз на день.
Токени посилань зберігаються лише всередині посилань, які ви зберегли (розділ 2). Жоден з них
нікуди більше не надсилається: фонова частина розширення відхиляє будь-який запит до не-Steam-сайту, схожий на
такий, що його містить.

Токен вашого власного Telegram-бота (лише якщо ви його налаштували, розділ 5) — не токен Steam: він зберігається лише на цьому комп’ютері, у власній базі даних розширення, вводиться лише на сторінці його параметрів і надсилається лише на `api.telegram.org`, в адресі власних запитів бота, як того вимагає Bot API Telegram. Він ніколи не передається вебсторінці, не пишеться в діагностичний журнал, не потрапляє в резервну копію налаштувань і не синхронізується з іншим комп’ютером.

Ваш власний ключ Claude API (лише якщо ви його збережете, розділ 5) теж не токен Steam: він зберігається лише на цьому комп’ютері, у власній базі розширення, вводиться лише на сторінці його параметрів (яка показує лише його початок і кінець) і надсилається лише до `api.anthropic.com`, у заголовку власних запитів помічника. Він ніколи не передається вебсторінці, ніколи не записується в діагностичний журнал, ніколи не потрапляє в резервну копію налаштувань і ніколи не синхронізується з іншим комп’ютером.

### 4. Запити до Steam
Інструменти читають відкриті вами сторінки Steam і просять у Steam більше того самого (історію, описи предметів,
ціни, стан пропозицій) з вашою сесією Steam, як це зробила б сторінка. На сторінці Steam мовою, іншою за англійську,
вони також просять у Steam англійський опис класу предмета TF2 чи CS2, рядки якого не можуть прочитати цією мовою
(щонайбільше 200 за відвідування сторінки, у фоні; зберігається разом з описами предметів розділу 2 і запитується
знову через 30 днів); це йде лише до Steam. Поки сповіщення про продажі на вкладці «Сповіщення» ввімкнено,
одна вкладка браузера читає вашу власну історію Ринку Steam (`steamcommunity.com/market/myhistory/`) з вашою сесією
Steam раз за обраний вами період (типово 15 хвилин) — заради найновіших продажів ваших власних лотів; нічого нікому не
надсилається, крім сповіщення про продаж вашому власному Telegram-боту, коли ви його вмикаєте й позначаєте цей вид (розділ 5). Інструменти наборів карток читають у Steam
подробиці ваших власних значків (набори карток, ваші рівні й XP), а сторінки значків публічного профілю — лише коли ви
просите рівні цього профілю. Крафт значків із наборів карток — це зміна у вашому акаунті: він надсилається до Steam
(по одному крафту) лише після того, як ви побачили план — ігри, набори й XP — і підтвердили його; його можна зупинити
будь-коли. Інші зміни у вашому акаунті надсилаються до Steam лише тоді, коли ви самі їх запускаєте: прийняття
вибраних вами пропозицій, виставлення предметів на продаж на торговельному майданчику (після перегляду цін або — коли
ви після попередження вибираєте «Продавати, щойно прочитано ціну» — кожен предмет, щойно прочитано його ціну) чи
зняття лотів, перетворення предметів на самоцвіти й відкриття наборів карток. Перший виняток — автоприйняття
(типово вимкнене): після вашої окремої згоди (власний прапорець
«Дозволити автоматичне прийняття вхідних подарункових трейдів», вимкнений, доки ви його не позначите) і коли ви його
ввімкнете, воно саме приймає вхідні пропозиції, в яких ви нічого не
віддаєте. Другий виняток — автоскасування Захисту від фішингу та скаму (типово «Вимкнено»): воно потребує
тієї самої згоди на автоматизацію (без неї налаштування читається як «Вимкнено»), і коли ви виберете «Лише за ознаками
фішингу» чи «Усі, надіслані не з цього браузера», воно саме скасовує трейди, надіслані з вашого акаунта не з цього
браузера, — один запит до Steam на трейд, не більше 5 спроб на годину (невдала спроба теж рахується); трейд,
надісланий з цього браузера, ніколи не скасовується, як і трейд, що вже на утриманні або під захистом
трейду Steam (усе, що ви в ньому віддаєте, — предмети Counter-Strike 2), поки ввімкнено «Не скасовувати автоматично
трейди, що вже на утриманні (escrow) або під захистом трейду (trade protection)» (типово ввімкнено). Перевірки захисту лише читають із вашою сесією Steam: список
авторизованих пристроїв вашого акаунта (`api.steampowered.com` з вебтокеном сторінки, типово кожні 20 хвилин, з однієї
вкладки) і кожен третій раз сторінку Security & Devices (`store.steampowered.com/account/authorizeddevices`) для
рядків e-mail, телефону й Steam Guard (читається з відкритої вкладки `store.steampowered.com`; поки такої немає, ці
рядки чекають); ваші надіслані трейди — власними запитами фонового стеження за трейдами (його лічильники; його список
надісланих — коли ці лічильники змінюються, і не частіше ніж раз на 5 хвилин, поки якийсь ваш надісланий трейд чекає;
якщо стеження за трейдами або його сповіщення про прийняті трейди вимкнено, ці читання списку робляться для цієї
перевірки; для попередження про такий трейд — одне читання публічного профілю Steam його партнера, а за ознаки фішингу — і
партнера скасованого трейду, щоб попередження показало нікнейм); ваш власний інвентар із сервера Steam, щоб порівняти з
тим, що показує сторінка інвентаря, — коли ви відкриваєте свій інвентар (типово не частіше ніж раз на 6 годин;
приблизно один запит на гру й категорію предметів), а в проміжках лише його загальні кількості з однієї вкладки;
вашу власну сторінку надісланих трейдів (`steamcommunity.com/…/tradeoffers/sent/`, адреса, яку ви відкрили),
коли ви її відкриваєте або вікно надісланого вами трейду, — не частіше ніж один запит на хвилину з однієї вкладки,
відповідь використовується 5 хвилин,
— лише щоб порівняти з тим, що показує сторінка (трейд, який щось у вашому браузері ховає); вашу власну
сторінку вхідних трейдів (`steamcommunity.com/…/tradeoffers/`) так само, коли ви відкриваєте її або вікно одного з
ваших трейдів, — лише щоб порівняти предмети, які показує кожен трейд, із власним записом Steam про нього (домальовані
чи приховані предмети); перед тим як автоприйняття прийме подарунок, — власну сторінку цього трейду
(`steamcommunity.com/tradeoffer/<id>/`), один раз за спробу, лише щоб за власним записом Steam про цей трейд
переконатися, що ви в ньому нічого не віддаєте.
Друзі й діалоги вебчату читаються на самій сторінці чату, без запитів до серверів Steam — лише аватари схожих пар
завантажуються із серверів зображень Steam (avatars.fastly.steamstatic.com або власний хост аватарів сторінки чату), як їх завантажує й сама сторінка, без cookie й
реферера. Фонова частина звертається до публічного API
магазину Steam (`store.steampowered.com/api/appdetails`, `/api/packagedetails`) по ціни й зображення ігор і пакетів
без ваших cookie, а лише для перевірки інвентаря читає ваш власний інвентар (`steamcommunity.com/inventory/…`, нічого
іншого) з вашими cookie Steam, щоб жоден скрипт сторінки не бачив і не змінював відповіді: cookie додає сам браузер;
фонова частина їх не читає й не зберігає, не йде за переадресацією й не надсилає їх на жодну іншу адресу. Фонова
частина розширення так само читає й ваші сторінки надісланих і вхідних трейдів на
steamcommunity.com, а перед тим як автоприйняття прийме подарунок, — власну сторінку цього трейду
`steamcommunity.com/tradeoffer/<id>/`, один раз за спробу (лише ці адреси), тільки щоб порівняти їх з тим,
що показує сторінка; з власної сторінки трейду сторінка отримує лише запис Steam про цей трейд (номери його предметів,
ідентифікатор акаунта партнера (SteamID64), номер трейду й дні затримки трейду, які називає сторінка: те, що сторінка
вже показує), ніколи саму сторінку; для подарунка, який приймає автоприйняття, це одне читання заступає й власне
читання сторінки цього трейду; нічого не зберігається.
Для сторінки steamcommunity.com, яка прийшла без свого вебтокена, фонова частина так само читає й запит токена магазину
(`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, лише цю адресу, щонайбільше раз на 10 хвилин на сторінці) з
вашими cookie магазину (без переадресації, на жодну іншу адресу) і дає лише токен контент-скрипту Smart Trader у цій
сторінці, ніколи власним скриптам сторінки (розділ 3); нічого не зберігається.
Вартість інвентаря біля балансу гаманця читає ваші власні інвентарі (TF2, CS2, Dota 2, Steam; Rust, якщо
ваше джерело цін його оцінює) зі Steam власними запитами сторінки, з однієї вкладки, по кліку на Σ або, коли вибрано
«Автоматично», сама кожні 30 хвилин, ніколи під час прийому чи надсилання трейду. Зображення предметів завантажуються
із серверів зображень Steam. Поки у вжитку валюта, відмінна від долара США (вашого гаманця чи вибрана в
«Показувати ціни у валюті»), власний курс Steam читається з Торгового майданчика спільноти: книга заявок одного
еталонного предмета (ключа TF2, інакше мішка самоцвітів, інакше кейса CS2) у доларах США й у кожній такій валюті
(`steamcommunity.com/market/itemordershistogram`, з вашою сесією Steam, як її запитує сторінка предмета на ринку), у
фоні приблизно раз на добу на весь браузер, після невдачі — щонайбільше кілька разів на добу (очікування подвоюється до
доби), а сторінка еталонного предмета на ринку — лише коли його відомий ідентифікатор не має книги заявок; доти їх
заступають щоденні курси marketdb.info (розділ 5).
Книга заявок предмета в іншій валюті, ніж валюта гаманця, — ще один запит до власної книги заявок Steam у
цій валюті, коли ви її вибираєте. Кількості предметів у шапці Steam (типово ключі, білети й мішки самоцвітів)
читаються з вашого власного інвентаря (кінцева точка інвентаря Steam, з вашою сесією Steam) щонайбільше раз на 15
хвилин однією вкладкою і коли ви відкриваєте сторінку інвентаря, а ще один раз приблизно через 20 секунд
після трейду, який бачить Smart Trader (кілька трейдів поспіль — одне читання; для трейду, прийнятого деінде, — один
список ваших вхідних трейдів і один запит на трейд по його предмети, щонайбільше три). Перед продажем,
швидким продажем чи перевиставленням інструменти продажу рахують ваші власні лоти в «Моїх лотах»
(`steamcommunity.com/market/mylistings`, з вашою сесією Steam, один запит на 100 лотів; підрахунок чинний годину),
щоб жоден лот не перевищив ліміт гаманця Steam; баланс вашого гаманця, кошти на утриманні й ліміти Steam беруться з
самої сторінки (розділ 2) або із запиту Steam про гаманець, названого далі. Запит Steam про гаманець
(`GET steamcommunity.com/market/userbillinginfo`, з вашою сесією Steam; читання, яке нічого не змінює у вашому акаунті):
нові сторінки ринку Steam не містять даних гаманця, а дані сторінки інвентарю такі ж давні, як сама сторінка, тому
Smart Trader запитує їх у Steam там, де вони потрібні. З відповіді він читає лише частину про гаманець (`wallet_info`):
валюту вашого гаманця, комісію Steam, типову комісію гри, мінімум ринку й крок ціни (з власним мінімумом і базою
комісії, які лише перевіряються) і, для ліміту гаманця Steam, баланс вашого гаманця, кошти на утриманні й два ліміти
Steam. Його роблять: на початку масового продажу, швидкого продажу й продажу кількох копій з діалогу продажу Steam, за
кнопкою «Продовжити» продажу, призупиненого через ліміт гаманця, і коли Steam відхиляє лот продажу чи запуску «Моїх
лотів» (щоб з’ясувати, чи причина в ліміті гаманця; раз на запуск у «Моїх лотах»); у «Моїх лотах», коли відкривається вікно
перегляду перевиставлення, перед запуском, який знімає лоти з ринку й виставляє їх знову або виставляє знову
(«Перевиставити виділені», «Перевиставити завищені», «Виставити знову»; ще раз, коли сторінка ще не має ідентифікатора
сесії), перед зміною ціни, яка підвищує ціну, перед запуском, який змінює ціни чи перевиставляє, коли на збережені
константи комісії не можна покластися (їх немає, вони для іншої валюти, старші за 30 днів або не відтворюють власних
чисел комісії Steam для лота; раз на перегляд сторінки), і коли ви натискаєте «Змінити ціну…» на лоті чи
«Змінити ціну ×N…» на стаку лотів, а для валюти вашого гаманця констант комісії не збережено. По одному запиту, у черзі читань ринку; відповідь, молодша за хвилину,
використовується знову там, де нова не обов’язкова. З неї зберігаються лише константи комісії (розділ 2). Баланс вашого
гаманця, кошти на утриманні й ліміти Steam лишаються в пам’яті цієї сторінки, доки сторінку не закрито: вони ніколи не
зберігаються, не пишуться в діагностичний журнал і нікуди не надсилаються. Вкладки ігор у налаштуваннях показують власні значки ігор, завантажені із
серверів зображень Steam лише на сторінках Steam, за адресами, які дають дані власних сторінок Steam. Коли увімкнено «Перевіряти, чи мої лоти того самого предмета вже не найдешевші»,
масовий продаж перед розрахунком цін читає той самий список ваших власних лотів (щонайбільше 20 запитів і лише тоді,
коли у вас до 2 000 лотів; повне читання за останні 10 хвилин на тій самій сторінці використовується знову). Поки ввімкнено автоприйняття, воно шукає нові
трейди через Web API Steam із власним вебтокеном сторінки (`api.steampowered.com/IEconService/GetTradeOffersSummary`,
кілька сотень байтів, а коли є щось нове, `GetTradeOffers` для ваших активних отриманих трейдів без описів предметів)
і читає сторінку вхідних трейдів лише тоді, коли такої відповіді немає. Позначки «у трейді» (типово ввімкнені) читають
ваші активні надіслані й отримані трейди через той самий Web API з власним вебтокеном сторінки (`GetTradeOffers`,
лише активні трейди, з ідентифікаторами ваших власних предметів у них і без описів предметів): у вікні трейду, коли
воно відкривається, і кожні 2 хвилини, поки воно відкрите й видиме, а на сторінці вашого інвентаря один раз за
відкриття сторінки, зовсім ні, поки збережено список, молодший за 90 секунд, 5 хвилин після читання, яке нічого не
дало, і поки Steam просить Smart Trader зачекати; ніколи в чужому інвентарі. Коли Steam відповідає на прийняття трейду на
300 предметів і більше власним тайм-аутом, Steam питають про цей трейд один раз, у потрібний йому час; на сторінці
помилки Steam за адресою трейдів ваші активні надіслані трейди читаються один раз, щоб знайти такий великий трейд, який
ще обробляється. «Об’єднати розбиті стаки» (для ігор, чиї предмети Steam показує кількома стаками одного виду, не
інвентарі Steam, TF2, CS2 і Dota 2) змінює ваш акаунт і надсилається лише після підрахунку й вашого підтвердження: на
кожну копію один запит до Inventory Service Steam (`POST api.steampowered.com/IInventoryService/CombineItemStacks`, із
вебтокеном сторінки, без cookies), з грою, ідентифікаторами двох предметів, кількістю й вашим SteamID64; нічого не
продається й не передається. На сторінці предмета ринку Steam панель Smart Trader читає сторінки
лотів, які ви відкриваєте, після перших, надісланих Steam зі сторінкою (`steamcommunity.com/market/actions?q=QueryListingsForItem`,
той самий запит, який робить власний список Steam, коли ви його прокручуєте), а «Зняти позначені лоти» знімає позначені
вами лоти по одному після вашого підтвердження. Коли лотів понад 2 000, «Мої лоти» завантажують лише сторінку, яку
показує Steam, доки ви не натиснете «Завантажити всі лоти». Власні списки Smart Trader на сторінках ринку Steam (класичні сторінки Steam прибрав) читають ті самі дані, що й власні сторінки Steam там, з вашою сесією Steam, по одному запиту в темпі ринку й нічого, поки список чекає у фоновій вкладці: ваші лоти (активні, ті, що чекають підтвердження, і утримувані) з власних даних сторінки, зі списку Steam `steamcommunity.com/market/mylistings` (по 100 за запит) або власним запитом Steam `steamcommunity.com/market/actions?q=QueryMyListings`; вашу історію ринку, коли ви її відкриваєте, з `steamcommunity.com/market/myhistory` або запитом `QueryMyHistory`; і пошук ринку (`steamcommunity.com/market/actions?q=Search`, до 100 предметів за запит у валюті вашого гаманця) для популярних предметів «Класичного ринку» (один запит на гру, зберігається 10 хвилин) і, для всіх ігор, крім Counter-Strike 2, для цін багатьох предметів одразу, потрібних сторінці (з проміжком щонайменше 2 секунди, враховуються разом з іншими автоматичними запитами цін; «Ціни багатьох предметів одразу з пошуку Ринку Steam» вимикає це). Список ваших ордерів на купівлю від Smart Trader читає їх, коли ви його відкриваєте, власним запитом Steam `steamcommunity.com/market/actions?q=QueryMyBuyOrders` (або зі списку Steam `steamcommunity.com/market/mylistings`, де вони теж є), а сторінка предмета називає ваш ордер на цей предмет із власних даних сторінки; «Скасувати виділені» та «Скасувати всі» там, поки ввімкнено «Скасовувати ордери на купівлю кнопками Smart Trader», надсилають до Steam один запит на ордер (`steamcommunity.com/market/cancelbuyorder`), по одному після вашого натискання. Smart Trader ніколи не створює ордерів на купівлю. Smart Trader ніколи не підтверджує лот і ніколи не читає та не зберігає дані вашого мобільного автентифікатора: «Підтвердження ринку» лише показує лоти, що чекають вашого підтвердження в мобільному застосунку Steam. Кнопки Smart Trader, що знімають ваші лоти («Мої лоти», сторінка предмета) або скасовують ті, що чекають вашого підтвердження («Підтвердження ринку»; в інвентарі лоти продажу та «Скасувати» швидкого продажу), надсилають до Steam один запит на лот, такий, як надсилають власні сторінки Steam (`POST steamcommunity.com/market/actions` з `CancelSellListing` і номером лота або старіший запит Steam `steamcommunity.com/market/removelisting/<номер>`), з вашою сесією Steam, по одному в темпі ринку й лише після вашого натискання; одна така дія в браузері водночас. Скасування спершу ще раз читає лоти, що чекають, і лічильники Steam, а поки триває, читає лічильники кожні 30 секунд. Поки ваша власна сторінка інвентаря показує предмети, чиї лоти чекають вашого підтвердження, ця сторінка сама ще раз читає список ваших лотів у Steam (`steamcommunity.com/market/mylistings`, один запит на 100, з вашою сесією Steam), коли він міг змінитися: коли ви повертаєтеся до вкладки і коли інша вкладка Smart Trader змінила ваші лоти; щонайбільше раз на 30 секунд, ніколи у фоновій вкладці й ніколи, поки триває зняття, скасування чи продаж, лише щоб дізнатися, які з цих лотів скасовано або підтверджено.

### 5. Додаткові сервіси
Усі додаткові сторонні сервіси й сайти — під однією галочкою: «Використовувати додаткові сторонні сервіси й сайти» на сторінці, що показується перед початком роботи Smart Trader, і «Дозволити додаткові сервіси й сайти» в параметрах розширення (та сама галочка).
Під нею: джерела цін marketdb.info, pricempire і публічні файли цін маркетплейсів (Market.CSGO та його сайти TF2, Dota 2 і Rust, Waxpeer, LOOT.FARM, Lis-Skins), Telegram-канал KEYS.LAND і картинки Unusual-ефектів TF2 з itempedia.tf, що не отримують нічого про вас чи ваші предмети; чотири сайти репутації (backpack.tf, SteamTrades, CSGO-Rep і SteamLadder), що отримують публічний SteamID64 партнера з обміну, якого ви переглядаєте; і steamapis.com, що отримує ваш власний ключ і SteamID64 кожного інвентаря, завантаженого через нього.
Під час першого запуску галочка порожня, і «Погоджуюсь з Ліцензійною угодою та повідомленням про дані» тоді приймає лише угоду й повідомлення про дані: у браузера нічого не запитується, і жоден із цих сервісів не працює. З позначеною галочкою та сама кнопка також одним запитом просить браузер дозволити всі їхні сайти, і галочка вважається позначеною, лише коли браузер тримає кожен із них; якщо ви відхилите цей запит, вашу згоду однаково буде записано, а ці сервіси лишаться вимкненими, доки ви не позначите галочку в параметрах. Коли сторінка питає знову після оновлення, галочка позначена так, як ви її лишили, поки браузер ще дозволяє кожен із цих сайтів або коли браузер не може цього сказати (тоді «Погоджуюсь» із галочкою, залишеною як є, зберігає ваші сервіси такими, якими вони були: нічого не запитується, не вимикається й не повертається); коли котрийсь із цих сайтів уже не дозволено, галочка порожня, а рядок під нею каже, що раніше ви її позначили, — позначте її знову, і та сама кнопка попросить браузер дозволити їх.
Якщо її зняти — на тій сторінці, коли вона питає знову, або в параметрах, — вимикаються всі вони, а доступ до їхніх сайтів повертається браузеру; забрати дозвіл сайту можна також у власних налаштуваннях доступу до сайтів для розширення в браузері або кнопкою «Видалити всі дані Smart Trader».
Поки галочку не позначено, ціни беруться лише з Ринку Steam і через сервер цін keys.land, наш власний сервер (ціни KEYS.LAND на ключі, квитки й самоцвіти, списки цін CS2, які він збирає з cs2.sh, і ціна ключа TF2 в рафінованому металі, кожне так, як каже рядок цього сервера нижче; сервер цін keys.land дозволений від початку й має власний перемикач у параметрах), без картинок Unusual-ефектів, без файлів цін маркетплейсів, без резерву KEYS.LAND і без репутації партнерів із цих сайтів; налаштування Smart Trader на Steam показують червону табличку з кнопкою до параметрів, а його кнопка в шапці Steam блимає червоним.
Типові налаштування Smart Trader використовують ціни marketdb.info і файл цін Waxpeer (заводський Пресет 1), резерв KEYS.LAND із Telegram (коли сервер keys.land не відповідає), картинки Unusual-ефектів TF2 з itempedia.tf і сайти репутації, тож позначена галочка одразу їх запускає: репутація партнерів із backpack.tf (з його інструментами на сторінках backpack.tf), SteamTrades (з вашими cookie steamtrades.com) і CSGO-Rep.
До pricempire звертаються, лише коли ви введете власний API-ключ, до файлів цін інших маркетплейсів — лише коли ви їх виберете.
steamapis.com типово не використовується: лише коли ви виберете його джерелом великих інвентарів у налаштуваннях і збережете власний ключ на сторінці параметрів.
Списки на тій сторінці називають кожен із його сайтами, тим, що він отримує, і тим, коли до нього звертаються.
До кожного все одно звертаються, лише поки його використовує його власне налаштування Smart Trader: до джерела цін — лише поки воно вибране джерелом цін у налаштуваннях (до marketdb.info — також коли вибрано маркетплейс: його курси валют переводять ціни в доларах США, а
його списки цін оцінюють предмети, яких маркетплейс не оцінює, коли для «Предмети, яких маркетплейс не оцінює» вибрано
«marketdb.info після комісії Steam і комісії виведення»). marketdb.info — типове джерело цін Smart Trader: доки не позначено галочку (і браузер не дозволить його сайт), Smart Trader бере ціни із сервера цін keys.land і з Ринку Steam. Smart Trader може брати ціни з кількох джерел одразу, по
черзі (пресети цін, типово ввімкнені): тоді до джерела звертаються, лише поки воно є в активному пресеті й до нього
доходить предмет — джерело вище не має ціни цього предмета (заводський Пресет 1 — KEYS.LAND → marketdb.info → Ринок
Steam (cs2.sh) → Маркетплейси (cs2.sh) → Waxpeer → Ринок Steam: файл цін Waxpeer лише для предметів CS2, Dota 2 і Rust, яких не оцінило жодне джерело перед ним, перед Ринком Steam, і лише поки позначена галочка). Вікно трейду також наперед завантажує списки цін marketdb.info інших ігор, що є
в інвентарі будь-якої сторони (налаштування «marketdb.info: завантажувати списки»; у вільний час, спершу відкриті
вкладки): той самий запит, що й вище, лише id гри та часове вікно.
Вони нічого не отримують про вас чи ваші предмети: лише гру, часове вікно чи маркетплейс цілого списку цін, а
pricempire — ще й ваш власний API-ключ. pricempire працює лише з вашим власним ключем вашого акаунта pricempire: ви
задаєте його на сторінці параметрів розширення (ключ, знайдений у налаштуваннях Smart Trader, один раз
переноситься туди), він зберігається у власній базі даних розширення на цьому комп’ютері окремо від налаштувань, і
фонова частина розширення надсилає його лише до `api.pricempire.com` як заголовок `Authorization` його запитів, ніколи
в адресі й ніколи до іншого хоста; він ніколи не передається вебсторінкам, зокрема сторінкам Steam, і не записується в
діагностичний журнал. Сервер цін keys.land дозволений від початку (його хост встановлюється разом із розширенням),
і Smart Trader звертається до нього лише тоді, коли ці ціни увімкнені в налаштуваннях Smart Trader (KEYS.LAND →
«Використовувати ціни KEYS.LAND», увімкнено від початку; перемикач цін KEYS.LAND їх вимикає;
єдиний перемикач цих цін із будь-яким джерелом цін, зокрема маркетплейсом), а по інші списки свого рядка нижче так, як каже той рядок; він нічого про вас не отримує. Telegram-канал KEYS.LAND — резерв цих цін: він
під однією галочкою, а Smart Trader читає його одну публічну сторінку лише тоді, коли сервер цін keys.land не відповів,
а «Використовувати ціни KEYS.LAND» і власне налаштування (KEYS.LAND → «Коли
keys.land недоступний, брати його ціни з його публічного Telegram-каналу») увімкнені, — не частіше ніж раз на 30 хвилин (раз на хвилину, поки цін KEYS.LAND немає зовсім)
для всіх ваших вкладок разом; Telegram нічого про вас не отримує. Зняти галочку можна в параметрах будь-коли (усі вони зупиняються), дозвіл окремого сайту можна забрати у власних налаштуваннях доступу до сайтів для розширення в браузері, а кожен окремо вимикається його власним налаштуванням у Smart Trader. Жоден з них не отримує від розширення cookie, крім SteamTrades: запит до SteamTrades несе ваші власні cookie
steamtrades.com, тож сайт відповідає так, як у вашій вкладці (це потрібно, щоб пройти його перевірку на ботів); це
відбувається лише коли SteamTrades увімкнено, лише в цьому одному запиті, а токени форм його сторінки вилучаються з
відповіді, перш ніж Smart Trader її читає. Кожен з них, як і
будь-який сайт, бачить вашу IP-адресу, назву й версію браузера (User-Agent) і час запиту.

steamapis.com — під тією самою галочкою, і типово він не використовується: він працює лише з вашим
власним API-ключем steamapis.com, який ви задаєте на сторінці параметрів розширення, і лише після того, як ви виберете
його джерелом великих інвентарів у налаштуваннях Smart Trader (типово вимкнено). Smart Trader ніколи не просить API-ключ на
сайті, у чаті чи в обміні. Ключ зберігається в сховищі розширення на цьому комп’ютері, ніколи не передається сторінкам
Steam, а фонова частина розширення надсилає його лише до `api.steamapis.com` як заголовок `x-api-key` його запитів,
ніколи в адресі й ніколи до іншого хоста. Smart Trader звертається до steamapis.com лише тоді, коли ви запускаєте
завантаження інвентаря, завеликого для власного ліміту Steam («завантажити решту» стаків чи наборів карток, «Завантажити
все» списку цін, масова дія, «Продовжити завантаження» панелі), ніколи сам; перед першим запитом він каже про вартість, а
перед тим, як через нього піде чужий інвентар, один раз питає вас про цей профіль (налаштування може дозволити лише ваш
власний або будь-який профіль). steamapis.com — незалежний платний сервіс (Datagrab OÜ, Естонія); за власною політикою
він зберігає журнали запитів із вашою IP-адресою та SteamID, які ви переглядаєте (зокрема чужими), до 2 років.

| Сервіс | Що надсилається | Коли |
| --- | --- | --- |
| Сервер цін keys.land (хост, зазначений у дозволах розширення) | лише те, яка ціна потрібна: `GET …/kl/v1/market/series?item=key` (або `ticket`, `gems`) `&range=24h`. Нічого про вас чи ваш обліковий запис. Списки цін CS2, які наш сервер збирає з cs2.sh (Ринок Steam і п’ять маркетплейсів: BUFF, Youpin, CSFloat, Skinport, C5Game): `GET …/v1/cs2sh/latest?sources=<джерела>` надсилає лише набір джерел; нічого про вас чи ваші предмети, ніколи назву предмета. Раз на добу також ідентифікатори предметів CS2 на маркетплейсах для посилань у картці предмета (`GET …/v1/cs2sh/ids`, без параметрів): нічого про вас. Після кожного читання списку також стан сервера (`GET …/v1/cs2sh/health`, без параметрів: працює, з перебоями чи не працює, час списку, кількість предметів у ньому й наступний збір; зберігається разом зі списком): нічого про вас. Списки цін marketdb.info так, як їх тримає наш сервер (узяті з marketdb.info з дозволу його автора): `GET …/v1/mdb/prices?game=<ідентифікатор гри>&hours=<24, 168 або 720>&stat=<median, last або avg>` надсилає лише гру, часове вікно й статистику; нічого про вас чи ваші предмети, ніколи назву предмета. Ціна ключа Team Fortress 2 в рафінованому металі, яку наш сервер збирає з backpack.tf раз на годину з нашого власного облікового запису (живий курс торгових ботів backpack.tf і ціна спільноти backpack.tf): `GET …/v1/tf2/rates` (без параметрів). Нічого про вас чи ваші предмети; ключ і токен для backpack.tf є лише на нашому сервері, ніколи в розширенні. Поки ввімкнено Репутація → «steamrep.com» (типово ввімкнено), останній список заблокованих профілів SteamRep (steamrep.com закрито; його список 2024 року, близько 120 КБ): `GET …/v1/steamrep/banned`, без параметрів, зазвичай щонайбільше раз на добу (з міткою вже збереженого списку, щоб незмінений список не надсилався знову): нічого про вас чи профілі, які ви переглядаєте; профіль перевіряється за списком на вашому комп’ютері, його SteamID нікуди не надсилається. Поки ввімкнено «Захист від фішингу та скаму» → «Попереджати перед переходом за зовнішніми посиланнями на сайти зі списків фішингу, шахрайства чи азартних ігор і на адреси, схожі на адреси Steam» (типово вимкнено; лише розширення браузера), список сайтів, які публічні списки називають фішинговими, шахрайськими чи сайтами азартних ігор (`GET …/v1/links/latest`, без параметрів, приблизно 4 МБ; з міткою вже збереженого списку, щоб незмінений список не надсилався знову): нічого про вас, ваш обліковий запис чи посилання, які ви відкриваєте; наш сервер бачить лише, що ваша IP-адреса завантажила список. Посилання, які ви відкриваєте, перевіряються на вашому комп’ютері: їхні адреси нікуди не надсилаються. Кожна відповідь нашого сервера має цифровий підпис, який розширення перевіряє за вбудованими в нього відкритими ключами; відповідь без дійсного підпису відкидається й не використовується. | коли показуються ціни ключів TF2, квитків чи самоцвітів (не частіше ніж раз на хвилину) — лише коли ціни KEYS.LAND увімкнені в налаштуваннях Smart Trader (увімкнено від початку; перемикач цін KEYS.LAND їх вимикає; з будь-яким джерелом цін, зокрема маркетплейсом); список цін CS2: один список, типово зберігається 60 хвилин, коли предмету CS2 потрібна ціна від члена cs2.sh вашого активного пресета («Ринок Steam (cs2.sh)», «Маркетплейси (cs2.sh)») або ввімкнено ціни на маркетплейсах вкладки CS2 і сторінка показує предмети CS2; файл ідентифікаторів раз на добу за тієї ж умови (зберігається 24 години); списки marketdb.info спершу з нашого сервера, коли рядок marketdb.info нижче запитав би marketdb.info, і лише поки сам marketdb.info дозволений (одна галочка й дозвіл браузера на його сайт); коли наш сервер не може дати новішого списку, сам marketdb.info, як каже той рядок; ціна ключа в реф: не частіше ніж раз на годину, лише коли ціни TF2 показуються як ключі + реф або у вікні трейду відкрита картка «Сплатити рівно», і ввімкнено налаштування TF2 → «Ціна ключа в реф з нашого сервера» (типово ввімкнено); список посилань не частіше ніж раз на добу, поки список збережено (раз на годину, поки його ще немає), лише поки ввімкнено цей перемикач; зберігається у власному сховищі розширення, доки його не замінить новіший, або до «Видалити всі дані Smart Trader»; сам сервер дозволений від початку, у параметрах його можна вимкнути |
| Telegram (`t.me`), канал KEYS.LAND | лише запит публічної сторінки каналу: `GET https://t.me/s/keysland`. Нічого про вас чи ваші предмети, без cookie. Зі сторінки беруться лише ціни ключів, білетів і гемів його останнього придатного поста з цінами (попереднього на сторінці, коли новіші не вдалося прочитати або їхні ціни далекі від останніх відомих) і час поста. | лише коли позначено галочку додаткових сторонніх сервісів і сайтів і браузер дозволяє `t.me`, ціни KEYS.LAND і налаштування Telegram увімкнені, а сервер цін keys.land не відповів; не частіше ніж раз на 30 хвилин (раз на хвилину, поки цін KEYS.LAND немає зовсім) |
| backpack.tf (`backpack.tf`) | публічний SteamID64 профілю чи партнера з обміну, якого ви переглядаєте: `GET https://backpack.tf/api/IGetUsers/v3?steamid=<SteamID64>` | коли ви відкриваєте профіль, пропозицію обміну чи історію обмінів |
| SteamTrades (`www.steamtrades.com`) | той самий SteamID64: `GET https://www.steamtrades.com/user/<SteamID64>`, з вашими власними cookie steamtrades.com (потрібно, щоб пройти його перевірку на ботів) | так само |
| CSGO-Rep (`api.csgo-rep.com`) | той самий SteamID64: `POST https://api.csgo-rep.com` з `{"id": <число>, "query": {"steam_id": "<SteamID64>"}}`; час від часу `GET https://api.csgo-rep.com/config` (нічого про вас) | так само |
| SteamLadder (`steamladder.com`) | той самий SteamID64, в адресі сторінки репутації профілю: `GET https://steamladder.com/profile/<SteamID64>/rep/` (без cookie, без ключа) | коли ви відкриваєте профіль або трейд-офер, лише поки в Налаштуваннях → Профілі й репутація ввімкнено «Репутація SteamLadder» (типово ввімкнено) |
| marketdb.info (`marketdb.info`) | лише ідентифікатор гри й часове вікно цілого списку цін: `GET https://marketdb.info/api/v1/prices?game=<ідентифікатор гри>&hours=<24, 168 або 720>`; раз на день курси валют: `GET https://marketdb.info/api/v1/exchange-rates` (заміна, доки не прочитано власний курс Steam, розділ 4). Нічого про вас чи ваші предмети, ніколи назви предмета. | коли показуються ціни гри, а збережений список старший за кілька годин — лише коли сервіс увімкнено і джерелом цін вибрано marketdb.info або маркетплейс (його курси валют, а його списки цін — коли «marketdb.info після комісії Steam і комісії виведення» оцінює предмети, яких маркетплейс не оцінює); з пресетами цін — поки він є в активному пресеті й до нього доходить предмет; його курси валют — також поки в активному пресеті є маркетплейс (ціни маркетплейса у валюті вашого гаманця) |
| pricempire (`api.pricempire.com`) | ідентифікатор гри, маркетплейс і ваш власний API-ключ: `GET https://api.pricempire.com/v4/trader/items/prices?app_id=<ідентифікатор гри>&sources=<маркетплейс>&currency=USD` (з підпискою `/v4/paid/…`) із заголовком `Authorization: Bearer <ваш ключ>`; час від часу `GET https://api.pricempire.com/v4/free/status` (або `/limits`, `/currencies`) з тим самим заголовком. Більше нічого про вас чи ваші предмети. | коли показуються ціни CS2, а збережений список старший за час оновлення — лише коли pricempire вибрано джерелом цін і сервіс увімкнено; з пресетами цін — поки маркетплейс активного пресету оцінюється через pricempire і до нього доходить предмет |
| файли цін маркетплейсів (`market.csgo.com`, `tf2.tm`, `market.dota2.net`, `rust.tm`, `api.waxpeer.com`, `loot.farm`, `lis-skins.com`) | лише запит публічного файлу цін гри, наприклад `GET https://market.csgo.com/api/v2/prices/USD.json`, `GET https://api.waxpeer.com/v1/prices?game=csgo&minified=1`, `GET https://loot.farm/fullprice.json`, `GET https://lis-skins.com/market_export_json/csgo.json`. Нічого про вас чи ваші предмети, без ключа. | коли показуються ціни гри, а збережений список старший за дві години — лише з маркетплейсу, вибраного джерелом цін, і лише коли сервіс увімкнено; з пресетами цін — лише з маркетплейсу активного пресету, поки до нього доходить предмет |
| steamapis.com (`api.steamapis.com`) | SteamID64, гра й контекст інвентаря, який ви завантажуєте, і де починається його наступна сторінка: `GET https://api.steamapis.com/v2/steam/users/<SteamID64>/inventory/<гра>/<контекст>?count=2000&start_assetid=<id>` із заголовком `x-api-key: <ваш ключ>`. Більше нічого про вас чи ваші предмети. | лише коли позначено галочку додаткових сторонніх сервісів і сайтів, а steamapis.com вибрано джерелом у налаштуваннях Smart Trader (типово вимкнено), коли ви запускаєте завантаження (стаки, набори карток, «Завантажити все» списку цін, масова дія, «Продовжити завантаження» панелі, «Завантажити все» біля списку «Сортування») інвентаря, завеликого для власного ліміту Steam; чужий інвентар — лише після вашого підтвердження для цього профілю (або завжди, якщо ви так вибрали в налаштуваннях); не більше вашої денної кількості запитів |
| ваш власний Telegram-бот (`api.telegram.org`) | тексти обраних вами сповіщень (нікнейми партнерів і, у попередженнях безпеки, їхні SteamID64 — ні те, ні те, поки імена розмито для стрімів, — назва й місце пристрою нової сесії, ваш власний нікнейм, ваші предмети й суми): `POST https://api.telegram.org/bot<ваш токен>/sendMessage` з `{"chat_id": <ваш чат>, "text": "…", "disable_web_page_preview": true}` (звичайний текст, без cookie); на «Знайти чат» — `POST …/getUpdates` (останні повідомлення вашого бота, читаються один раз; зберігається лише номер чату, його ім’я показується один раз); на «Надіслати тестове повідомлення» — `POST …/getMe` і одне повідомлення | лише коли перемикач картки Telegram на сторінці параметрів увімкнено і браузер дозволяє `api.telegram.org` (не під однією галочкою), «Надсилати позначені нижче сповіщення моєму Telegram-боту» і його галочку згоди ввімкнено в налаштуваннях Smart Trader, а вид сповіщення позначено; не частіше одного повідомлення на секунду з кожної відкритої вкладки Steam (у розширенні загалом не більше 20 на хвилину); «Знайти чат» і тест — лише на ваше натискання |
| AI-помічник, з вашим власним ключем Claude API (`api.anthropic.com`) | текст, набраний вами у вікні помічника (повідомлення, у якому Smart Trader розпізнає токен чи ключ API, не надсилається; токен трейд-посилання приховується), розмову до цього або підсумок її старшої частини, а також власні інструкції Smart Trader з описами його налаштувань (однакові для всіх, нічого про вас); коли запитання цього потребує, відповіді інструментів читання помічника, які Smart Trader складає з того, що вже є на відкритій вами сторінці: вид відкритої сторінки й показана на ній гра, чи ви ввійшли, які кнопки масових дій увімкнено, стан масового запуску й чи призупинено автоматичні ціни ринку; кількості (предмети вашого власного інвентарю за видами, скільки з них можна продати на ринку, захищено від продажу чи чекає вашого підтвердження, а також виділених, ваших лотів і вашого останнього масового запуску), вартість інвентарю за вашим постачальником цін, не більше 30 ринкових назв ваших предметів (власні назви предметів у Steam, ніколи не бирка з ім’ям чи опис) і значення налаштувань Smart Trader (ніколи ключ, токен чи згода); коли ви попросили змінити налаштування чи підготувати продаж, ваш вибір у вікні Smart Trader: застосовано чи скасовано, ключі цих налаштувань, кількість предметів до виставлення й пропущених за причинами (ніколи ціна чи сума), або чому нічого не запропоновано (ключ відхиленої зміни й причина з типом, межами чи варіантами налаштування, вимкнений перемикач з його ключем і назвою, скільки з названих предметів не знайдено, продаж, що ще оцінюється чи чекає на вас): `POST https://api.anthropic.com/v1/messages` із заголовками `Authorization: Bearer <ваш ключ>`, `anthropic-version` і `anthropic-dangerous-direct-browser-access` (без cookie); «Перевірити ключ» на сторінці параметрів: `GET https://api.anthropic.com/v1/models` (токени не списуються). Ніколи ваш SteamID, нікнейми, сесію чи токени, баланс гаманця, ключі інших сервісів чи щось про ваших трейд-партнерів, якщо ви не наберете цього самі | лише коли ви надсилаєте повідомлення у вікні помічника (тоді ж робиться й підсумок довгої розмови) або натискаєте «Перевірити ключ», поки ввімкнено перемикач картки AI-помічника на сторінці параметрів і браузер дозволяє `api.anthropic.com` (не під однією галочкою) і в налаштуваннях Smart Trader (AI-агент) увімкнено «AI-агент»; не більше 20 запитів за хвилину й у межах заданого вами денного ліміту |

Результати зберігаються на вашому комп’ютері кілька годин (розділ 2); списки джерел цін — лише як назви предметів із
цінами й кількостями. Сервер цін keys.land тримає автор Smart Trader;
він лише пересилає публічні дані про ціни з KEYS.LAND — незалежного сервісу, дані якого використовуються з дозволу його
власника; він також передає списки цін CS2, які наш власний сервер збирає з cs2.sh (незалежний сервіс цін, дані якого використовуються за його умовами; ключ до нього є лише на нашому сервері, ніколи в розширенні), а розширення надсилає йому лише набір потрібних джерел, нічого про вас чи ваші предмети. Він також передає списки цін marketdb.info, які використовуються з дозволу його автора: наш сервер бере їх із marketdb.info (без ключа, нічого про вас), тримає останню добру копію кожного й віддає з атрибуцією «marketdb.info»; а також список сайтів для «Захист від фішингу та скаму» → «Зовнішні посилання», який наш сервер складає з публічних списків фішингових, шахрайських сайтів і сайтів азартних ігор (налаштування називають кожне джерело з його ліцензією). Сам сервер недовго зберігає лише звичайні журнали (запитану адресу й час) і нічого про ваш акаунт. backpack.tf,
SteamTrades, CSGO-Rep, SteamLadder, marketdb.info, pricempire, steamapis.com, маркетплейси й Telegram застосовують власні умови й політики конфіденційності,
опубліковані на їхніх сайтах.

Поки позначена галочка додаткових сервісів і браузер дозволяє backpack.tf, розширення також додає свої
інструменти на відкриті вами сторінки backpack.tf (ціни лотів у посиланнях на обмін, вартість рюкзака); інакше воно там
зовсім не працює. На цих сторінках сторінці передаються
лише ваші налаштування, стан підказок і значення самих інструментів backpack.tf; ваші збережені посилання для обміну,
партнери, записи пропозицій, результати перевірки репутації, історія покупок і діагностичний журнал — ні.
Наш сервер також читає backpack.tf з нашого власного облікового запису, за умовами API backpack.tf, для ціни ключа в реф із рядка сервера цін вище; розширення ніколи не використовує цей обліковий запис чи його ключ. Запити нашого сервера до backpack.tf мають лише нашу назву (User-Agent `SmartTraderPrices/1`), без контактної адреси й нічого про вас.

Картинки Unusual-ефектів (налаштування Smart Trader → Предмети й інвентар, типово ввімкнено): лише поки позначена галочка
додаткових сторонніх сервісів і сайтів (повідомлення про дані називає itempedia.tf) і ввімкнене
налаштування, браузер вантажить ці картинки з itempedia.tf
(`https://itempedia.tf/assets/particles/<номер ефекту>_94x94.png`). Як і будь-який сервер зображень, він бачить вашу
IP-адресу, браузер, час, сайт Steam як джерело переходу (referrer; за типовим правилом браузера лише його адресу, як-от
`https://steamcommunity.com/`, а не адресу сторінки) і cookie, які itempedia.tf сам записав у вашому браузері; нічого про
вас чи ваш акаунт Steam не надсилається. На сторінці Steam іншою мовою Steam показує назву ефекту
перекладеною й без номера: тоді Smart Trader один раз для кожної перекладеної назви просить у Steam англійський опис
одного предмета, що її показує (запит опису предмета з розділу 4, англійською), і зберігає цю назву з номером ефекту
серед описів предметів на вашому комп’ютері (розділ 2).

3D-перегляд предметів CS2 (налаштування Smart Trader → Предмети й інвентар, типово ввімкнено): нічого не надсилається,
доки ви не натиснете «3D View». Ваш клік відкриває вибраний вами переглядач (типово 3dview.cs2inspects.com;
csmarketcap.com чи swap.gg — з меню ▾), в адресі якого лише посилання огляду предмета — те саме, що Steam показує за «Inspect
in Game…». У розширенні сторінка переглядача (3dview.cs2inspects.com) показується у власному вікні Smart Trader як
вбудована сторінка з тією самою адресою; інші переглядачі відкривають окреме вікно чи вкладку. Дані
ті самі: лише посилання огляду, без cookie (вбудована сторінка завантажується без них), без реферера. Першого разу Smart Trader спершу питає (це питання можна вимкнути). З 2026 року це посилання кодує сам
предмет: тип, фарбу, сід патерну, знос (флоат), наліпки й брелоки з їхнім розташуванням і зносом, лічильник StatTrak™,
текст іменного ярлика та ідентифікатор предмета, і в ньому може бути номер акаунта власника; старіше
посилання натомість містить SteamID64 власника (або ідентифікатор лота на ринку), ідентифікатор предмета й контрольне
число. Жодних cookie, сесії Steam, токена чи трейд-посилання з ним не йде; вкладка відкривається без реферера.
Переглядач бачить вашу IP-адресу, браузер і час і може передати посилання своїм власним сервісам (наприклад, своєму
3D-рендереру); діють його власні умови й політика конфіденційності. Панель
«Подробиці» розшифровує посилання на вашому комп’ютері й нічого не надсилає.

cs2.sh (вкладка CS2 → cs2.sh, типово ввімкнено) відкривається лише за вашим кліком, як звичайне посилання: кнопка «перевірити на cs2.sh» в інвентарі (своєму чи чужому, поки показано його інвентар CS2) і у вікні трейду (поки показано вкладку CS2 інвентаря партнера) відкриває сторінку цього інвентаря на cs2.sh у новій вкладці з публічним SteamID64 акаунта в адресі (вашим, власника профілю чи партнера з трейду), але цю кнопку та її налаштування поки не показано, доки cs2.sh не матиме таких сторінок інвентаря; «Відкрити на cs2.sh» під «View in Community Market» у меню предмета відкриває сторінку предмета там, з ринковою назвою предмета в адресі; посилання «cs2.sh» у заголовку таблиці «Ціни на маркетплейсах (cs2.sh)» на сторінці предмета CS2 на Ринку Steam (вкладка CS2 → «Ціни на маркетплейсах (cs2.sh)», типово ввімкнено) відкриває ту саму сторінку предмета там, з ринковою назвою предмета (знос і StatTrak™ чи Souvenir є її частинами) і, коли ви вибрали в таблиці фазу Doppler, цією фазою в адресі, або першу сторінку cs2.sh, незмінну адресу, для назви, яку Smart Trader не може перетворити на таку адресу. До кліку нічого не надсилається; сам Smart Trader не робить жодного запиту до cs2.sh (списки цін CS2 з розділу 5 надходять із нашого власного сервера). Вкладка відкривається без opener і реферера, без cookie, сесії Steam чи токена; cs2.sh бачить вашу IP-адресу, браузер і час, і діють його власні умови й політика конфіденційності.

steamprice.com (вкладка Dota 2 → «Ціни предметів Dota 2» → її перемикач steamprice.com, типово ввімкнено, вимкнено, поки Dota 2 вимкнено в «Загальні» → «Ігри») відкривається лише за вашим кліком, як звичайне посилання: кнопка «перевірити на steamprice.com» в інвентарі (своєму чи чужому, поки показано його інвентар Dota 2) і у вікні трейду (поки показано вкладку Dota 2 інвентаря партнера) відкриває сторінку цього інвентаря на steamprice.com у новій вкладці (`https://steamprice.com/dota2/inventory/<SteamID64>`) з публічним SteamID64 акаунта в адресі (вашим, власника профілю чи партнера з трейду); посилання «Legacy на steamprice.com», «Баг-предмети на steamprice.com» і «Kinetic на steamprice.com» предмета Dota 2 (у його картці в інвентарі та в його меню у вікні трейду й на сторінках пропозицій) відкривають сторінку steamprice.com про такі предмети (`https://steamprice.com/dota2/legacy`, `/dota2/bugged-items` або `/dota2/kinetic`), незмінну адресу, у якій нічого про вас чи предмет. До кліку нічого не надсилається; сам Smart Trader не робить жодного запиту до steamprice.com. Вкладка відкривається без opener і реферера, без cookie Steam, сесії Steam чи токена (steamprice.com отримує лише cookie, які він сам установив у вашому браузері, якщо такі є); steamprice.com бачить вашу IP-адресу, браузер і час, і діють його власні умови й політика конфіденційності. У тому самому розділі «Позначати, коли ціна може бути вищою (стиль, аура, Infused)» (типово вимкнено) додає для предмета з відкритим стилем чи аурою Greevil посилання «Стилі на marketdb.info» і «Аури Greevil на marketdb.info», які так само відкривають публічні сторінки marketdb.info про ці ознаки (`https://marketdb.info/attrs/570?type=__styles__` або `?type=__greevil_aura__`): лише за вашим кліком, незмінна адреса без назви предмета й нічого про вас.

Партнерські посилання: меню «Купити набори» калькулятора рівня («Калькулятор рівня» на вашій сторінці значків або «Level UP» у меню налаштувань) перелічує сайти, що продають набори карток (steam.supply, duobot.com, steamlevelup.com, slvlup.com); посилання на duobot.com, steamlevelup.com і slvlup.com — партнерські, і Smart Trader може отримати винагороду за покупку там; меню каже про це під списком. Це незалежні сайти, не Steam. До кліку нічого не надсилається: сайт відкривається, лише коли ви виберете його й натиснете «Перейти на <сайт>» у попередженні, що з’явиться, у новій вкладці без opener і реферера, з партнерським кодом Smart Trader в адресі й нічим про вас; сам Smart Trader не робить жодного запиту до цих сайтів. Сайт бачить вашу IP-адресу, браузер і час, і діють його власні умови й політика конфіденційності.

Ваш власний Telegram-бот типово вимкнений і не під галочкою вище: у нього власний перемикач на сторінці параметрів (картка Telegram: його ввімкнення — ваша згода, про це сказано поруч, і браузер у цьому ж натисканні просить дозволити `api.telegram.org`), а в налаштуваннях Smart Trader (Сповіщення → Telegram-бот) — перемикач «Надсилати позначені нижче сповіщення моєму Telegram-боту» з власною галочкою згоди. Новий отримувач: **Telegram** (Telegram FZ-LLC, Дубай; <https://telegram.org/privacy>), через **вашого власного** бота, створеного вами через BotFather від Telegram (<https://t.me/Botfather>), і його токен, який ви вводите на сторінці параметрів. Надсилається: тексти сповіщень Smart Trader, які ви там позначите, — у них можуть бути ваші трейд-партнери (їхні нікнейми Steam, якщо імена не розмито для стрімів), ваші предмети й суми, подробиці попереджень безпеки — а в попередженні безпеки SteamID64 партнерів, про яких воно, назва пристрою нової сесії та місце, а в заголовках ваш власний нікнейм Steam (SteamID64 і нікнейми — лише поки імена не розмито для стрімів; назва й місце пристрою — завжди) — разом із токеном (в адресі) і номером вашого чату, лише поки ввімкнено перемикач картки, це налаштування, його галочку згоди й вид сповіщення; не частіше одного повідомлення на секунду з кожної відкритої вкладки Steam (у розширенні загалом не більше 20 на хвилину), сповіщення за хвилину (налаштування «Збирати сповіщення») — одним повідомленням, нічого в задані вами тихі години, крім попереджень безпеки (і «Steam завершив сесію в цьому браузері»), поки ввімкнено «Надсилати попередження безпеки в тихі години» (типово ввімкнено; коли його вимкнено, вони теж чекають кінця тихих годин). «Знайти чат» один раз читає останні повідомлення вашого бота, щоб знайти чат, який надіслав /start (з них зберігається лише номер цього чату; ім’я, яке Telegram дає цьому чату, один раз показується на екрані, щоб ви бачили, що чат ваш, і не зберігається); «Надіслати тестове повідомлення» запитує ім’я бота й надсилає одне повідомлення. Telegram також бачить вашу IP-адресу, як і будь-який сайт. Smart Trader лише надсилає: він ніколи не читає ваші чати Telegram і не приймає з них команд. Вимкнений перемикач це зупиняє й повертає браузеру `api.telegram.org`, і більше нічого не змінюється (токен і чат лишаються); «Забути ключ» видаляє токен і чат; «Видалити всі дані Smart Trader» теж їх видаляє й повертає дозвіл сайту.

AI-помічник типово вимкнений і не під галочкою вище: у нього власний перемикач на сторінці параметрів (картка «Claude API (Anthropic)»: увімкнути його означає дати згоду, про що сказано поруч, і браузер у тому ж кліку просить дозволити `api.anthropic.com`), ваш власний ключ Claude API, збережений на тій самій картці, і в налаштуваннях Smart Trader (AI-агент) перемикач «AI-агент», який показує його кнопку-робота в заголовку Steam. Новий одержувач: **Anthropic** (Anthropic PBC, Сан-Франциско; <https://www.anthropic.com/legal/privacy>), за його власними умовами й політикою конфіденційності, через **ваш власний** обліковий запис API, який за це платить; ми нічого з цього не отримуємо. Лише коли ви надсилаєте повідомлення у вікні помічника, фонова частина розширення надсилає туди те, що сказано в таблиці вище; помічник відповідає текстом і, коли запитання цього потребує, читає те, що вже є на відкритій вами сторінці (що саме, сказано в таблиці вище; для цього він нічого не запитує в Steam, а його відповіді не зберігаються): сам він нічого не змінює й нічого не продає. На ваше прохання він може запропонувати зміну налаштувань вигляду у власному вікні Smart Trader або підготувати продаж у вікні перегляду масового продажу, і застосовує це лише ваш власний клік там; купувати чи обмінювати він не може. Anthropic також бачить вашу IP-адресу, як будь-який сайт. Вимкнення перемикача картки зупиняє його, видаляє розмову й повертає браузеру `api.anthropic.com`; вимкнення «AI-агент» теж зупиняє його й видаляє розмову. Жодне з них не видаляє ваш ключ, денний ліміт чи денну оцінку: вони лишаються на цьому комп’ютері (розділ 2), доки ви не натиснете на картці «Забути ключ» (ключ) або «Видалити всі дані Smart Trader» (усі три). «Очистити чат» видаляє розмову; «Видалити всі дані Smart Trader» видаляє ключ, розмову, денний ліміт і денну оцінку та повертає дозвіл сайту.

Посилання на інші сайти (наприклад, SteamDB, backpack.tf, SteamTrades, Steam Card Exchange) — звичайні посилання:
ці сайти нічого не отримують, доки ви не відкриєте посилання. Так само працюють кнопки перевірки партнера на сторінках
трейдів і в історії трейдів (Rep.tf, backpack.tf, CSGO-Rep, SteamTrades; типово вимкнені, вмикаються в
«Профілі й репутація» → «Репутація»): клік відкриває сторінку партнера на цьому сайті з публічним SteamID64 партнера
в адресі; і посилання картки «Що нового» на публічну історію змін на github.com. Так само
посилання предмета CS2 на інші його версії на Ринку Steam і на CSFloat (вкладка CS2 → «Інші версії та CSFloat», типово
ввімкнено): пошук csfloat.com з ринковою назвою предмета в адресі та CSFloat DB з номерами фінішу і сідом патерну в
адресі (ніколи, поки імена розмиті для стриму); без Steam ID, без реферального коду; вкладка відкривається без
referrer. Частка синього предметів Case Hardened, яку показує Smart Trader, береться з файлу всередині розширення
(відкритий набір даних CSFloat, MIT): для неї нічого не завантажується й не надсилається.

### 6. Діагностичний журнал
Діагностичний журнал (`dev.log`) вимкнений, доки ви його не ввімкнете (налаштування Smart Trader на сторінці Steam →
Загальні → Діагностика). Поки він увімкнений, він зберігає на вашому комп’ютері лише потрібне, щоб знайти помилки й
повільні місця: час, кількості, повідомлення про помилки (очищені) і стан мережевих запитів, не довше 7 днів і не
більше 4 МБ. Файл, який ви завантажуєте, також називає ваш браузер і його версію, операційну систему, клас розміру
екрана й щільність пікселів, мову інтерфейсу й зсув часового поясу, розширення чи рушій скриптів, що виконує Smart Trader, і його версію,
версії Smart Trader на цьому встановленні й коли його встановлено вперше, ваші налаштування як є (текстові — лише за
ключем, ніколи значення), стан його підказок і випадковий код цього встановлення, який відрізняє його журнали від
журналів іншого. Для кожного перегляду сторінки він позначає вид сторінки Steam і сторінки, з якої ви прийшли
(фіксовані слова, як-от «inventory», ніколи адресу), випадковий код вкладки браузера й те, як сторінку відкрито; те,
що ви робите в інструментах Smart Trader, записується фіксованими словами (яка кнопка чи налаштування), ніколи не те,
що ви ввели. Він також записує кожен ваш клік на власних сторінках Steam, лише фіксованими словами: який це був елемент
(кнопка, посилання чи галочка) і де на сторінці, вид сторінки, куди веде посилання, і хто клікнув — ви чи Smart Trader;
відповіді Steam на ваші відхилення, скасування й скарги на пропозиції обміну та на ваші продажі на ринку, зняті лоти,
купівлі й замовлення на купівлю (яка дія, статус відповіді й скільки вона тривала); і які відомі розширення чи
userscript-и, що можуть із ним конфліктувати (інші інструменти для торгівлі в Steam), знайдено на сторінці, за їхніми
фіксованими назвами. Він ніколи не записує профілі: жодних SteamID, імен, аватарів, посилань на профілі чи обмін, токенів,
ідентифікаторів сесії чи адрес сторінок; ідентифікатори пропозицій і обмінів — лише як односторонні хеші із сіллю.
Він залишає ваш комп’ютер, лише якщо ви самі завантажите його («Завантажити журнал») і надішлете файл; «Очистити
журнал» видаляє його.

### 7. Чого розширення не робить
- Жодної аналітики, стеження чи реклами. Єдині партнерські посилання — у меню «Купити набори» калькулятора рівня
  (розділ 5): Smart Trader може отримати винагороду за покупку там; вони ведуть на незалежні сайти, не Steam,
  відкриваються лише за вашим кліком, і Smart Trader нічого їм не надсилає.
- Жодного продажу, оренди чи передавання ваших даних будь-кому, зокрема рекламним платформам, брокерам даних і
  перепродавцям інформації; жодного використання для оцінки кредитоспроможності чи кредитування.
- Ніхто з людей не читає ваших даних: ми (розробники) їх ніколи не отримуємо.
- Жодного віддаленого коду: увесь код розширення в його пакеті; відповіді з інтернету використовуються лише як дані.
- Усі запити йдуть через HTTPS.

**Limited Use.** Використання даних користувачів у Smart Trader відповідає політиці Chrome Web Store щодо даних
користувачів (Chrome Web Store User Data Policy), зокрема вимогам Limited Use.

### 8. Зберігання й видалення даних
Дані лишаються на вашому комп’ютері, доки ви їх не видалите. У параметрах розширення є «Видалити всі дані Smart
Trader» — це видаляє все з розділу 2, що лежить у сховищі розширення (крім вашої відповіді на повідомлення про
дані й вашого прийняття Ліцензійної угоди), повертає браузеру доступ додаткових сервісів до їхніх сайтів і
видаляє бази даних Smart Trader у власній IndexedDB сайтів Steam — більші кеші з розділу 2 (`ct-cache`), списки джерел
цін (`ct-prices`) і кеші цін інструментів продажу і журнал перевиставлення (`ct-journal`; поки стоїть запис незавершеного перевиставлення, сторінка параметрів попереджає, що частина його предметів може бути знята з ринку, і просить спершу перевірити інвентар) — на steamcommunity.com і store.steampowered.com: через відкриту
вкладку Steam або, якщо жодної не відкрито, через вкладку, яку воно ненадовго відкриває у фоні й знову закриває
(checkout.steampowered.com — лише через відкриту там вкладку). Сторінка параметрів каже, де це зроблено; сайт, на
якому завершити не вдалося, названо, і повторне натискання кнопки з відкритою сторінкою цього сайту це завершує. Після
цього, доки ви не очистите дані цих сайтів у браузері, лишаються кілька дрібних перемикачів у `localStorage` сайтів
Steam (стилі світлої теми, розмиття для стрімів і лічильник кешу інструментів продажу) і cookie налаштувань Steam з розділу 2 (`birthtime`). Видалення розширення теж видаляє його власне сховище, але до сховища сайтів
Steam не дістає: щоб видалити й кеші там, спершу натисніть «Видалити всі дані Smart Trader» (або очистіть дані
steamcommunity.com і store.steampowered.com у браузері). Кеші застарівають і скорочуються самі. Журнал перевиставлення (`ct-journal`, розділ 2) не є кешем: він не скорочується разом із ними, і кнопки очищення кешів його не чіпають; його записи видаляються, щойно їхні лоти виставлено знову, кнопками «Виставити знову», «Перевірити зараз» чи «Забути» або через 14 днів. Галочка додаткових сторонніх сервісів і сайтів (розділ 5) нічого не
видаляє: якщо її зняти, усі вони одразу зупиняються, а доступ до їхніх сайтів повертається браузеру; те, що вони
повернули раніше, лишається в кешах, доки не застаріє або доки ви його не видалите.

### 9. Зміни
Коли змінюється те, що розширення робить з даними, ця політика оновлюється, а зміна записується нижче зі своєю датою.
Коли зміна приносить новий вид даних, нового одержувача, новий дозвіл чи нове читання з вашою сесією Steam, дата
набрання чинності вгорі змінюється, а розширення знову показує повідомлення про дані й чекає вашої згоди, перш ніж щось
робити. Виправлення слів цієї політики, яке не приносить нічого з цього (розширення робить те саме, що й робило;
змінюються лише слова, які це описують), записується нижче як датований запис і лишає дату й повідомлення, з яким ви
погодилися, як і кожна зміна, записана з «жодного нового виду даних, одержувача чи дозволу».

Зміни: 2026-10-07 — запит до SteamTrades несе ваші власні cookie steamtrades.com (розділ 5), лише коли SteamTrades
увімкнено. 2026-10-09 — додаткові джерела цін marketdb.info, pricempire (з вашим власним API-ключем) і публічні файли
цін маркетплейсів (розділи 2 і 5), кожне вимкнене, доки ви його не ввімкнете; сервер keys.land також дає показники
обміну в Steam. 2026-10-09 (1.12.0) — Захист від фішингу та скаму (розділи 2 і 4): список авторизованих пристроїв і
рядки e-mail, телефону й Steam Guard читаються зі Steam і зберігаються лише як односторонні хеші, ваш власний інвентар
читається з сервера Steam для перевірки на підміну (фоновою частиною, з вашими cookie Steam), друзі й особисті чати вебчату читаються на вашому комп’ютері, а
також додаткове автоскасування трейдів, надісланих не з цього браузера (типово вимкнене; потребує згоди на
автоматизацію). 2026-10-10 (1.12.1) — перевірка прихованих надісланих трейдів (розділи 2 і 4): ваша власна сторінка
надісланих трейдів, яку фонова частина читає з вашими cookie Steam лише щоб порівняти з тим, що показує сторінка,
нічого не зберігається (ті самі дані, які вже читає стеження за трейдами, тож нового повідомлення немає);
автоскасування ніколи не скасовує трейд, що вже на утриманні або під захистом трейду Steam (усе віддане в ньому —
предмети Counter-Strike 2), поки ввімкнено нове налаштування безпеки (типово ввімкнене); тривога про приховані трейди
зберігає своїми словами їхні номери (розділ 2); вартість інвентаря біля балансу гаманця зберігається лише як
підсумки (розділи 2 і 4); поки ввімкнено розмиття для стрімів — котрий з трьох його перемикачів увімкнено, у власному
сховищі сайту Steam (розділ 2). 2026-10-10 (1.12.2) — перевірка предметів трейду (розділи 2 і 4): також ваша власна
сторінка вхідних трейдів, яку фонова частина читає з вашими cookie Steam лише щоб порівняти предмети, які показує кожен
трейд, із власним записом Steam про нього, з цього не зберігається нічого, крім номерів трейдів у тривозі (розділ 2)
(ті самі дані, які вже читають стеження за трейдами й автоприйняття); ціни KEYS.LAND увімкнені від початку, а
marketdb.info — типове джерело цін Smart Trader (розділ 5): це оновлення один раз вмикає KEYS.LAND для кожного
встановлення (перемикач цін KEYS.LAND вимикає його знову), типово показує ціни Ринку Steam і marketdb.info як готівку
(показники обміну в Steam із сервера keys.land — той самий запит, що й раніше, тепер і для цього) і робить marketdb.info
типовим джерелом (до нього й далі звертаються лише після того, як ви ввімкнете його тут; доти ціни беруться з Ринку
Steam); 3D-перегляд предметів CS2 (розділ 5): переглядач відкривається в новій вкладці лише за вашим кліком, з
посиланням огляду предмета в адресі; до цього кліку нічого не надсилається. Оскільки KEYS.LAND і готівковий вигляд
вмикаються й для наявних встановлень, розширення знову показує повідомлення про дані (його версія 10). Ця версія
політики також називає те, чого попередні не називали: у розділі 2 — ваш власний нікнейм, предмети надісланих вами
трейдів, нікнейми й аватари збережених посилань для обміну, нікнейм партнера в записах прийнятих трейдів, робочі записи
перевірки чужих трейдів, слова тривоги про самозванця в чаті та вартість інвентаря, збережену під SteamID вашого
акаунта; у розділі 4 — одне читання публічного профілю партнера для нікнейму в тривозі та аватари схожих пар у чаті; у
розділі 6 — усе, що містить файл діагностичного журналу. 2026-10-10 (1.12.4) — провайдери цін працюють за однією
таблицею (розділ 5): «Використовувати ціни KEYS.LAND» — єдиний перемикач цих цін із будь-яким джерелом цін («Ключі,
білети й геми — за готівковою ціною KEYS.LAND» маркетплейсів тепер — цей перемикач), а ціни Ринку Steam чи marketdb.info
можна показувати як ціну ринку, як готівку чи як баланс Steam, який буде отримано; показники обміну із сервера keys.land
запитуються щоразу, коли вони показуються як готівка, з увімкненим чи вимкненим KEYS.LAND — той самий анонімний запит,
що й раніше, ніколи для ціни ринку чи балансу Steam. 2026-10-16 (1.12.10) — подарунки автоприйняття підтверджує власна сторінка кожного трейду (розділ 4): перед тим як
автоприйняття прийме подарунок, фонова частина читає власну сторінку цього трейду
(`steamcommunity.com/tradeoffer/<id>/`, той самий сайт і сесія, що й раніше) замість усієї сторінки вхідних трейдів і
передає сторінці лише запис Steam про цей трейд (номери його предметів, ідентифікатор акаунта партнера, номер трейду, дні
затримки); жодного нового виду даних, одержувача чи дозволу, нічого не зберігається. 2026-10-16 (1.12.14) — 3D-перегляд
предметів CS2 у вікні Smart Trader (розділ 5): у розширенні кнопка «3D» показує 3dview.cs2inspects.com вбудованою
сторінкою у власному вікні розширення (одне вікно, те саме й для наступного предмета) замість нової вкладки; вбудована
сторінка отримує ту саму адресу (лише посилання огляду предмета), завантажується без ваших cookie й без реферера, і
розширення нічим з нею не обмінюється. Інші переглядачі й далі відкриваються у вкладці, юзерскрипт відкриває окреме
спливне вікно, а «Де «3D» показує переглядач» у налаштуваннях повертає вкладку. Жодного нового виду даних, одержувача чи
дозволу. 2026-10-16 (1.14.0) — пресети цін (розділ 5): кілька джерел цін одразу, по черзі; до кожного додаткового
джерела й далі звертаються лише після того, як позначено його прапорець, і тоді лише поки воно є в активному пресеті й
до нього доходить предмет (джерело вище не має його ціни); Waxpeer є в заводському Пресеті 1 для предметів CS2, Dota 2
і Rust без пропозицій на Ринку Steam. Жодного нового виду даних, одержувача чи дозволу. 2026-10-16 (1.15.1) —
виправлення після звірки цієї політики з кодом, без нової поведінки: таблиця розділу 5 каже, коли до кожного джерела
цін звертаються з пресетами цін; розділ 6 повніше називає, що містить файл діагностичного журналу (також вид сторінки й код
вкладки кожного перегляду, ваші дії в інструментах і кожен клік на власних сторінках Steam фіксованими словами, відповіді
Steam на ваші дії з обмінами й на ринку та знайдені розширення чи скрипти, що конфліктують); розділ 9 каже, коли повідомлення про дані
показується знову. Ліцензійну угоду перевидано як версію 2026-10-16 (її розділ 8: сервіс цін питають лише тоді, коли
його використовують ваші налаштування цін; 3D-переглядачі — так, як вони відкриваються тепер). Оскільки ці слова
змінилися, розширення знову показує повідомлення про дані (його версія 11). 2026-10-16 (1.15.2) — skinflow.gg
прибрано з 3D-переглядачів (розділ 5): це той самий сервіс, що й 3dview.cs2inspects.com; кнопка «3D» тепер відкриває
3dview.cs2inspects.com (типово), csmarketcap.com чи swap.gg, а вибраний переглядач skinflow.gg один раз стає
3dview.cs2inspects.com. Розділ 8 Ліцензійної угоди більше його не називає. Жодного нового виду даних, одержувача чи
дозволу. 2026-10-17 (1.16.1) — історія партнерів
Захисту від фішингу та скаму (розділ 2): скільки трейдів у вас було з кожним партнером і дні першого й останнього —
лише як односторонні ключові хеші SteamID партнера з кількостями й днями (а щоб рахувати кожен трейд один раз —
ключові хеші 4 000 найновіших трейдів з їхніми днями), зібрані на вашому комп’ютері зі сторінок
історії трейдів, які ви відкриваєте, трейдів, які ви приймаєте, і прийнятих надісланих трейдів, які стеження за
трейдами вже читає (жодного нового запиту, нічого не надсилається), показані як підказка на сторінках трейдів і у
вікні трейду; «Забути історію партнерів» видаляє її. Оскільки це новий вид даних на вашому комп’ютері, дата набрання
чинності змінюється, а розширення знову показує повідомлення про дані (його версія 12). Той самий випуск додає тривогу
безпеки, коли Steam завершує вашу сесію в цьому браузері, — її помічає власна перевірка стеження за трейдами (одна
тривога на вихід; щоб сказати це один раз, зберігаються лише ключовий хеш акаунта й час): жодного нового виду даних,
одержувача чи читання. 2026-10-17 (1.17.0) — Telegram-канал KEYS.LAND як резерв цін keys.land (розділи 2 і 5): коли
сервер цін keys.land не відповідає, Smart Trader може прочитати публічну сторінку каналу `https://t.me/s/keysland` (не
частіше ніж раз на 30 хвилин, без cookie) і взяти ціни ключів, білетів і гемів з його останнього придатного поста з цінами — з
попереднього на сторінці, коли новіші не вдалося прочитати або їхні ціни далекі від останніх відомих; вони зберігаються на вашому комп’ютері (шість цін, номер і час
поста). Telegram — новий одержувач (він бачить вашу IP-адресу, браузер і час цього запиту), тож дата набрання чинності
змінюється, а розширення знову показує повідомлення про дані (його версія 13); сервіс вимкнено, доки ви не поставите
його галочку. 2026-10-17 (1.18.0) — одна галочка для всіх додаткових сторонніх сервісів і сайтів (розділ 5): «Додаткові
сторонні сервіси й сайти» замість галочки для кожного сервісу на сторінці повідомлення про дані й перемикача для
кожного в параметрах; позначена, вона дозволяє всі одразу (браузер один раз просить дозволу на всі їхні сайти), знята —
вимикає всі й повертає їхні сайти браузеру, а список під нею називає кожен із його сайтами, тим, що він отримує, і тим,
коли до нього звертаються. До кожного й далі звертаються, лише поки його використовує його власне налаштування Smart
Trader. Під цією галочкою — новий додатковий сервіс steamapis.com (розділи 2 і 5): великі інвентарі завантажуються з вашим
власним ключем steamapis.com, який задається лише на сторінці параметрів розширення й надсилається лише до
api.steamapis.com; новий одержувач SteamID64 інвентарів, які ви завантажуєте через нього, — вашого і чужих (після
вашого підтвердження для того профілю або завжди, якщо ви так вибрали в налаштуваннях); типово не використовується —
до нього звертаються лише тоді, коли ви вибрали його джерелом великих інвентарів у налаштуваннях і запускаєте таке
завантаження. Через цього нового одержувача, оскільки вибір тепер один для всіх (попередній вибір окремих сервісів не
переноситься), а Ліцензійну угоду видано як версію 2026-10-17 (її розділ 8), розширення знову показує повідомлення
про дані (його версія 14) з непозначеною галочкою. 2026-10-17 (1.19.2) — Захист від фішингу та скаму (розділ 2) —
експериментальна функція, типово вимкнена: ніщо з його пункту в розділі 2 не читається й не зберігається, доки ви не
ввімкнете його вкладку в налаштуваннях Smart Trader; інсталяція, яка жодного налаштування цієї вкладки не змінювала,
вимикається один раз під час оновлення, а та, що змінювала, зберігає свій вибір. Власний запобіжник автоприйняття в
перевірці предметів трейду (подарунок приймається лише після підтвердження записом Steam про цей трейд — читання
сторінки цього трейду з розділу 4) діє незалежно від перемикача вкладки. Жодного нового виду даних, одержувача чи
читання; текст політики лише каже, що типово читається менше. 2026-10-18 (1.21.2) — запобіжник автоприйняття в
перевірці предметів трейду підпорядковується вкладці Захисту від фішингу та скаму, як і всі інші її перевірки: з
вимкненою вкладкою сторінка трейду подарунка (розділ 4) не читається, і автоприйняття приймає подарунок без
підтвердження записом Steam. Жодного нового виду даних, одержувача чи читання; дата набрання чинності не змінюється.
2026-10-24 (1.21.21) — вікно трейду наперед завантажує списки цін marketdb.info інших ігор, що є в інвентарі будь-якої
сторони (розділ 5; налаштування «marketdb.info: завантажувати списки», у вільний час): той самий запит, що й раніше,
лише id гри та часове вікно; ціна за малою кількістю продажів типово остаточна й більше не передає предмет наступному
джерелу, а пороги цін звільняють наступне джерело від предмета, про який уже відомо, що він дешевий. Жодного нового
виду даних, одержувача чи дозволу; дата набрання чинності не змінюється. 2026-10-24 (1.21.23) — картинки
Unusual-ефектів з itempedia.tf (розділ 5) типово ввімкнені, а в розширенні — серед сайтів для цін і картинок (повідомлення про дані називає itempedia.tf серед них): в адресі картинки лише номер ефекту, як і раніше; на
сторінці Steam іншою мовою англійську назву ефекту один раз для кожної перекладеної назви запитують у Steam (запит
опису предмета з розділу 4) і зберігають з описами предметів (розділ 2). Під час цього оновлення налаштування
вмикається один раз для кожної інсталяції (ваша пізніша зміна зберігається). У тій самій версії згода в розширенні стала одним кроком (розділ 5): сайти для цін і картинок, що не отримують нічого
про вас (marketdb.info, pricempire, файли цін маркетплейсів, Telegram-канал KEYS.LAND, itempedia.tf), більше не мають
галочки — їхні сайти браузер запитує, коли ви натискаєте «Погоджуюсь з Ліцензійною угодою та повідомленням про дані»
(одним запитом; якщо його відхилити, вони вимкнені, доки ви не дозволите їх у параметрах); єдина галочка, що лишилася,
— для сервісів, що отримують Steam ID (backpack.tf, SteamTrades, CSGO-Rep, steamapis.com): не позначена під час першого
запуску й позначена так, як ви її лишили, коли повідомлення показується знову; згоду на автоматичне прийняття
подарункових трейдів питають, коли ви його вмикаєте, а не на тій сторінці. Оскільки itempedia.tf тепер названо серед
цих сайтів, а картинки вмикаються для кожної інсталяції, дата набрання чинності змінюється, і розширення знову показує
повідомлення про дані (його версія 15); жодного нового виду даних. Ліцензійну угоду, показану разом із ним, видано як
версію 2026-10-24: її вступ, розділ 2 і розділ 8 описують цей один крок; її розділ про автоматизацію не змінився, тож
згода на автоматизацію, дана за версією 2026-10-17, зберігається. 2026-10-25 (1.21.24) — виправлення після перевірки
цієї політики за кодом 1.21.23 і плитками CS2 версії 1.21.24 та одна зміна: розділ 4 називає англійський опис класу
предмета TF2 чи CS2, який інструменти запитують у Steam на сторінці Steam мовою, іншою за англійську (з 1.21.23;
щонайбільше 200 за відвідування сторінки, зберігається разом з описами предметів), власний курс Steam, прочитаний із
книги заявок одного еталонного предмета на Торговому майданчику спільноти з вашою сесією Steam (з 1.21.23; курси
marketdb.info — лише заміна доти), одне читання без ваших cookie на сторінці ринку CS2, яку Steam відкриває за адресою
групи (з 1.21.23), книгу заявок предмета в іншій валюті, ніж валюта гаманця (з 1.21.15), і читання кількостей
предметів у шапці Steam (з 1.21.23 ще раз після трейду); розділ 2 — курси та ідентифікатори ваших надісланих трейдів,
що чекають на підтвердження, збережені для кнопки, що блимає в шапці (з 1.21.23), історію книги заявок індексу страху
й жадібності (з 1.21.18), два власні cookie налаштувань Steam, які записують два налаштування (bMarketOptOut,
birthtime), і те, що з 1.21.0 більші кеші зберігаються у власній IndexedDB сайтів Steam, до якої «Видалити всі дані
Smart Trader» до цієї версії не діставало. Зміна (розділ 8): «Видалити всі дані Smart Trader» тепер видаляє й ці бази —
через відкриту вкладку Steam або вкладку, яку воно ненадовго відкриває у фоні; після нього лишаються кілька дрібних
перемикачів у `localStorage` сайтів і два cookie, а видалення розширення, як і раніше, до сховища сайтів Steam не
дістає. Розділ 5 називає кнопку 3D її новою назвою, «3D View». Новий вигляд плиток CS2 і шкала флоату версії 1.21.24
лише показують власні дані Steam про предмет зі сторінки: жодного нового виду даних, одержувача чи читання. У тій самій версії згода в розширенні знову одна галочка (розділ 5, рішення власника від 2026-10-25): усі додаткові сторонні сервіси й сайти — і сайти для цін і картинок, і сервіси, що отримують Steam ID, — під однією галочкою «Використовувати додаткові сторонні сервіси й сайти», порожньою під час першого запуску; «Погоджуюсь з Ліцензійною угодою та повідомленням про дані» тоді приймає лише угоду й повідомлення, а з позначеною галочкою одним запитом просить браузер дозволити всі їхні сайти; коли повідомлення показується знову, галочка позначена так, як ви її лишили, поки браузер ще дозволяє кожен із них, а якщо її зняти там чи в параметрах, усі вони зупиняються, а доступ до їхніх сайтів повертається браузеру. Поки її не позначено, налаштування Smart Trader на Steam показують червону табличку, а його кнопка в шапці Steam блимає червоним. Жодного нового виду даних чи одержувача. Ліцензійну угоду, показану разом із ним, перевидано як версію 2026-10-25: її розділ 8 описує цю одну галочку; її розділ про автоматизацію не змінився, тож згода на автоматизацію, дана за версією 2026-10-17 чи 2026-10-24, зберігається. Оскільки ці
слова виправляють те, що ця політика вам казала, дата набрання чинності змінюється, а розширення знову показує
повідомлення про дані (його версія 16).
2026-10-31 (1.22.0) — нове читання з вашою сесією Steam і
виправлення того, що ця політика вам казала. Нове читання (розділ 4): поки сповіщення про продажі ввімкнено
(«Сповіщення» → «Продажі на Ринку Steam», вимкнено, доки ви їх не ввімкнете), одна вкладка браузера читає вашу власну
історію Ринку Steam з вашою сесією Steam раз за обраний вами період — заради найновіших продажів ваших власних лотів;
нічого нікому не надсилається. Розділ 2 називає, що для них зберігається: один запис для акаунта цього браузера під
його SteamID — найновіші продажі, про які ще не сповіщено (ринкова назва предмета, скільки заплатив покупець і скільки
отримали ви з id валюти, час продажу — для 12 найновіших; старіші лише як їхня кількість і загальні суми за кожною
валютою), час найновішої події вашої історії Ринку з id продажів цієї секунди та час останнього читання й останнього
сповіщення; нічого про покупця; «Видалити всі дані Smart Trader» видаляє його. Виправлення (розділ 2): записи на вашому
комп’ютері, яких ця політика раніше не називала, — трейди на утриманні, на які чекають кількості предметів у шапці
Steam (id трейд-оферу, кінець утримання, інвентарі, до яких надійдуть його предмети; щонайбільше 50, кожен до доби після
кінця утримання), з часом найновішого трейду, побаченого на ваших сторінках історії трейдів або трейд-оферів; темп
Quick accept (мілісекунди на предмет у його чистих прийняттях 20 предметів і більше, останні 10 для кожної гри, лише
числа); рядок діагностики на сторінці параметрів розширення про вашу відповідь на повідомлення про дані (її версія й
час, стан додаткових сервісів, id розширення) з лічильниками, що зберігаються лише в пам’яті браузера; і, у
`localStorage` сайтів Steam, у яких вкладках налаштувань ви залишили розгорнутим блок «Додаткові налаштування» (розділ
8: це значення лишається після «Видалити всі дані Smart Trader»). Розділ 5 каже, якою повертається галочка додаткових
сервісів, коли повідомлення показується знову: позначеною так, як ви її лишили, поки браузер ще дозволяє кожен із їхніх
сайтів або не може цього сказати, і порожньою з рядком під нею, коли котрийсь із них уже не дозволено; розділ 8
Ліцензійної угоди каже те саме (її версія 2026-10-25 лишається, тож згода на автоматизацію теж зберігається). Розділ 1
тепер точно каже, що зберігається до вашої згоди: лише службовий стан встановлення, без особистих даних. Розділи 2 і 5 також називають з 1.22.0 списки цін CS2, які наш сервер збирає з cs2.sh (Ринок Steam і п’ять маркетплейсів) і передає через уже зазначений сервер цін keys.land (надсилається лише набір джерел, нічого про вас чи ваші предмети; один список зберігається 15 хвилин), і cs2.sh серед сайтів, які відкриває лише ваш клік (SteamID64 інвентаря чи назва предмета в адресі, до кліку нічого). Жодного
нового одержувача чи дозволу; ваш вибір щодо додаткових сервісів, перемикач ретранслятора keys.land і ваша згода на
автоматизацію лишаються такими, якими були. Оскільки це нове читання з вашою сесією Steam, а ці слова виправляють те, що
ця політика вам казала, дата набрання чинності змінюється, а розширення знову показує повідомлення про дані — один раз
(його версія 17).
2026-11-08 (1.23.0) — новий необов’язковий отримувач: Telegram, через вашого власного бота (розділ 5; його токен — розділ 3), типово вимкнений і не під галочкою додаткових сервісів: власний перемикач на сторінці параметрів (дозвіл браузера на `api.telegram.org` запитується в його натисканні) і власна галочка згоди в налаштуваннях Smart Trader; тривоги безпеки й далі приходять у його тихі години, поки ввімкнено «Надсилати попередження безпеки в тихі години» (типово ввімкнено). У тому самому випуску, через уже названий сервер цін keys.land і без нового дозволу (розділи 2 і 5): списки цін marketdb.info можуть спершу приходити з нашого сервера, лише для тих, хто вже дозволив marketdb.info, а сам marketdb.info лишається запасним; і поки ввімкнено «Захист від фішингу та скаму» → «Зовнішні посилання» (типово вимкнено, лише розширення браузера), один список фішингових, шахрайських сайтів і сайтів азартних ігор з нашого сервера не частіше ніж раз на добу (раз на годину, доки не прийде перший), а посилання, які ви відкриваєте, перевіряються на вашому комп’ютері й нікуди не надсилаються. Розділ 5 також називає steamprice.com серед сайтів, які відкриває лише ваш клік (кнопка Dota 2 «перевірити на steamprice.com» із SteamID64 інвентаря в адресі та посилання предмета на його сторінки Legacy, баг-предметів і Kinetic, у яких нічого про вас чи предмет), і сторінки ознак marketdb.info, на які може вести предмет Dota 2; і він виправляє те, що ця політика вам казала: рядок сервера цін keys.land тепер називає читання стану сервера після кожного списку цін CS2 (з 1.22.0), а меню «Купити набори» калькулятора рівня має партнерські посилання з 1.22.12 (розділ 5), тож розділ 7 більше не каже, що партнерських посилань немає. Ваш вибір щодо додаткових сервісів, перемикач сервера цін keys.land і ваша згода на автоматизацію лишаються як були. Оскільки це новий отримувач і ці слова виправляють те, що ця політика вам казала, дата набрання чинності змінюється, а розширення знову показує повідомлення про дані — один раз (його версія 18).
2026-11-13 (1.23.9) — версії з 1.23.1 до 1.23.8 додають новий вид даних на вашому комп’ютері й нове читання ваших власних лотів, без нового отримувача й нового дозволу (розділи 2 і 4): одну копію ваших власних «Моїх лотів» в IndexedDB сайту Steam, яку показують лише молодшою за 24 години, щоб наступний візит одразу показав довгий список; для ліміту гаманця Steam суму ваших власних лотів, підраховану в «Моїх лотах» з вашою сесією Steam (один запит на 100 лотів) і збережену в сховищі розширення, тоді як баланс вашого гаманця й ліміти Steam читаються зі сторінки щоразу й ніколи не зберігаються, не пишуться в журнал і не надсилаються; відповіді Steam для перевірки цін «Моїх лотів» (10 хвилин) та історії цін, які читають інструменти продажу (15 хвилин), лише публічні числа ринку; і адреси значків ігор, які називають власні сторінки Steam, для вкладок налаштувань. Цей запис також виправляє те, що ця політика вам казала: з 1.23.1 «Завантажити все» біля списку «Сортування» в інвентарі може йти через steamapis.com, як і інші завантаження, лише з вашим ключем і за тими самими правилами (розділ 5). Розділ 5 тепер називає BotFather його посиланням, а також кнопки перевірки партнера на сторінках трейдів і в історії трейдів, з 1.23.4 типово вимкнені; українською й російською ця політика тепер називає тривоги безпеки «попередженнями», як і налаштування Smart Trader. Ліцензійна угода, показана разом із повідомленням про дані, має нову версію з тією самою датою (її розділи 3, 8, 11 і 15; її розділ про автоматизацію не змінився). Ваш вибір щодо додаткових сервісів, перемикач сервера цін keys.land і ваша згода на автоматизацію лишаються як були. Оскільки це новий вид даних і ці слова виправляють те, що ця політика вам казала, дата набрання чинності змінюється, а розширення знову показує повідомлення про дані, один раз (його версія 19).
2026-11-17 (1.24.3) — новий отримувач під галочкою «Використовувати додаткові сторонні сервіси й сайти» (розділ 5): SteamLadder (steamladder.com) отримує публічний SteamID64 профілю або партнера з обміну, якого ви переглядаєте, в адресі сторінки репутації цього профілю, лише поки в Налаштуваннях → Профілі й репутація ввімкнено «Репутація SteamLadder» (типово вимкнено); зі сторінки зберігається лише кількість позитивних і негативних записів, бали й рівень, у кеші на 6 годин. Розширення знову показує повідомлення про дані (його версія 20).
2026-11-18 (1.24.6) — два налаштування з розділу 5 тепер типово ввімкнені: для нових встановлень, а також один раз у кожному вже наявному встановленні, де вони ще були вимкнені, байдуже, лишені як були чи вимкнені вами (оновлення вмикає їх один раз; якщо ви вимкнете їх після нього, вони залишаться вимкненими): «Репутація steamrep.com» (профіль шукається у збереженій копії останнього списку заблокованих профілів steamrep.com у вашому браузері; нічого про вас не надсилається) і «Репутація SteamLadder» (SteamLadder і далі запитується лише поки стоїть галочка «Використовувати додаткові сторонні сервіси й сайти»; без неї нічого не йде на steamladder.com). Жодного нового виду даних, одержувача чи дозволу: ці сервіси й те, що вони отримують, ті самі, що названі з 1.24.3, тож повідомлення про дані, з яким ви погодилися, лишається (його версія 20), а дата набрання чинності не змінюється.
2026-11-21 (1.24.12) — коли увімкнено «Перевіряти, чи мої лоти того самого предмета вже не найдешевші», ціни, за якими Smart Trader виставив кожен предмет, зберігаються в браузері, а масовий продаж може спершу прочитати «Мої лоти» (розділи 2 і 4). Без нового виду даних, отримувача чи дозволу: ті самі лоти й ті самі читання «Моїх лотів», що й раніше, тож повідомлення про дані, з яким ви погодилися, лишається (його версія 20), а дата набрання чинності не змінюється.
2026-11-22 (1.24.13) — ця політика тепер називає два види даних на вашому комп’ютері, яких раніше не називала (розділ 2): ваші власні ціни предметів, задані в Редакторі цін (з 1.24.9), які Smart Trader показує замість цін ринку, а поки ввімкнено «Використовувати мої власні ціни з Редактора цін», і продає за ними (з 1.24.12), та предмети, позначені «Сповістити, коли можна буде обміняти» в їхній картці в інвентарі (з 1.24.1); ні те, ні інше нікуди не надсилається. Розділ 4 тепер називає запити до Steam функції «Об’єднати розбиті стаки» (Inventory Service Steam, після вашого підтвердження) і автоприйняття через Web API Steam з токеном сторінки, читання для великого трейду, який ще обробляється, сторінки лотів і «Зняти позначені лоти» панелі Smart Trader на сторінках предметів нового ринку Steam, а також «Мої лоти», коли лотів понад 2 000. Розділ 5 більше не називає показники обміну в Steam із сервера keys.land (їх не запитують з 1.24.1: комісія виведення обчислюється на вашому комп’ютері) і каже, що кожна відповідь нашого сервера має мати дійсний цифровий підпис. Нового отримувача й нового дозволу немає. Оскільки це види даних, яких ця політика не називала, і ці слова виправляють те, що вона вам казала, дата набрання чинності змінюється, а розширення знову показує повідомлення про дані, один раз (його версія 21).
2026-11-25 (1.24.16) — новий порядок інвентаря Steam за гемами («Геми: спершу більше» і «Геми: спершу менше» у списку «Сортування») зберігає в браузері вартість у гемах тих типів предметів, які трапилися в цьому інвентарі (розділ 2: номери гри, типу предмета й рамки з кількістю гемів, кожне значення використовується 7 днів; без предмета й без акаунта); її читають зі Steam, лише поки інвентар Steam показано в цьому порядку, тим самим запитом, який уже читає вартість предмета в гемах перед його перетворенням на геми. Рядок ваших власних цін у Редакторі цін тепер також зберігає, чи поставили ви в ньому галочку «Захист від продажу», а поруч із кількістю рядків зберігається кількість таких рядків (розділ 2): такий предмет Smart Trader не виставляє на Ринок Steam. Сторінка Спільноти Steam, яка приходить без свого вебтокена, отримує його з магазину Steam: фонова частина розширення читає запит токена магазину (`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, той самий, який роблять сторінки самого магазину Steam) з вашими cookie магазину й дає токен лише цій сторінці, яка використовує його тільки для акаунта, що його показує; нічого з цього не зберігається й не пишеться в діагностичний журнал (розділи 3 і 4). Жодного нового виду даних, одержувача чи дозволу: ще один кеш власних даних Steam про предмети, прочитаний запитом, який Smart Trader уже робив, ще одне поле запису ваших власних цін і вебтокен, який Smart Trader уже використовував, прочитаний з магазину Steam (сайту, на якому розширення вже працює), тож повідомлення про дані, з яким ви погодилися, лишається (його версія 21), а дата набрання чинності не змінюється. Діалог налаштувань більше не зберігає, які блоки «Додаткові налаштування» лишилися розгорнутими (відкриваючись на сайті Steam, він видаляє це старе значення з `localStorage` цього сайту), тож розділи 2 і 8 його більше не називають.
2026-11-26 (1.24.17) — Steam прибрав класичні сторінки ринку: власні списки Smart Trader на сторінках ринку Steam («Мої лоти» з лотами, що чекають підтвердження, і утримуваними, історія ринку, «Підтвердження ринку» і «Класичний ринок») читають ваші лоти й вашу історію ринку запитами нових сторінок ринку Steam з вашою сесією Steam, а ціни багатьох предметів одразу й популярні предмети «Класичного ринку» через пошук ринку, по 100 предметів за запит (розділ 4); вони зберігають списки «Класичного ринку» 10 хвилин, ринкові ідентифікатори предметів, які називає сторінка мультипродажу Steam, копію «Моїх лотів» частинами й кілька дрібних перемикачів разом зі сталими комісіями вашого гаманця, ніколи не баланс (розділ 2). Smart Trader ніколи не підтверджує лот і ніколи не читає даних вашого мобільного автентифікатора. Налаштування, яке записувало cookie Steam `bMarketOptOut`, прибрано (розділ 2). Кнопки Smart Trader тепер знімають ваші лоти й скасовують ті, що чекають вашого підтвердження, запитами власних сторінок Steam, по одному після вашого натискання (розділ 4); сторінка вашого інвентаря, поки показує предмети, чиї лоти чекають, сама ще раз читає список ваших лотів у Steam, щонайбільше раз на 30 секунд (розділ 4); лоти, що чекають, зберігають номер свого лота в Steam, а дія зберігає невеликий запис свого ходу (розділ 2). Власний список Smart Trader ваших ордерів на купівлю на сторінках ринку Steam читає їх з вашою сесією Steam власним запитом Steam `QueryMyBuyOrders` або зі списку Steam `mylistings`, де вони вже були, ті самі ордери, які його позначки читали на класичних сторінках Steam; його «Скасувати виділені» та «Скасувати всі» скасовують ордери на купівлю одним запитом на ордер після вашого натискання, лише поки ввімкнено їхній новий рядок (розділ 4); ордери на купівлю зберігаються лише в пам’яті сторінки. Пошук ринку читає сторінки з проміжком щонайменше 2 секунди (розділ 4). Старіший пошук Steam по 10 предметів за запит, який більше не відповідає, більше не запитується: де пошуком ринку скористатися не можна, ціни запитуються для кожного предмета окремо (розділ 4). П'ять налаштувань репутації з розділу 5 типово ввімкнені, а також один раз у кожному вже наявному встановленні, де якесь із них було вимкнене, байдуже, лишене як було чи вимкнене вами (оновлення вмикає їх один раз; якщо ви вимкнете якесь після нього, воно залишиться вимкненим): «Довіра backpack.tf», «Репутація SteamTrades» (з вашими cookie steamtrades.com, як і раніше), «Репутація CSGO-Rep», «Репутація SteamLadder» і steamrep.com (профіль шукається у збереженій копії останнього списку заблокованих профілів steamrep.com у вашому браузері; нічого про вас не надсилається). Вимкнений сайт нічого не показує й нічого не отримує. backpack.tf лишається вимкненим, поки вимкнено «Team Fortress 2: працювати з предметами цієї гри», CSGO-Rep, поки вимкнено «Counter-Strike 2: працювати з предметами цієї гри», а backpack.tf, SteamTrades, CSGO-Rep і SteamLadder і далі запитуються лише поки стоїть галочка «Використовувати додаткові сторонні сервіси й сайти»; без неї нічого не йде на ці сайти. Коли Steam відповідає, що ціну лота зараз не можна змінити на місці, час цієї відповіді зберігається у вашому браузері на 15 хвилин, щоб кожна вкладка «Мої лоти» одразу пропонувала зняття й виставлення; нічого про сам лот не зберігається (розділ 2). Поки ввімкнено «Перевиставляти (зняти й виставити знову) кнопками Smart Trader», перевиставлення веде журнал лотів, які воно знімає з ринку, у власній базі даних у вашому браузері (`ct-journal`: номери гри, контексту й предмета кожного лота, його номер, назва предмета, кількість одиниць, стара й нова ціна та стан, а для предмета з кількома одиницями однієї назви ідентифікатори предметів цієї назви до зняттів), з однією невеликою позначкою дії в сховищі розширення, доки кожен лот не виставлено знову, доки «Виставити знову», «Перевірити зараз» чи «Забути» не з’ясують його долю або не мине 14 днів; лот, для якого Steam застосував іншу ціну, ніж надіслала зміна ціни на місці, зберігає свій номер у сховищі розширення 30 днів, щоб його не надсилали знову; ніщо з цього не залишає вашого браузера (розділи 2 і 8). Ці зміни не приносять жодного нового виду даних, одержувача чи дозволу: ті самі сайти репутації, які отримують те, що ця політика називає з 1.24.3, ті самі лоти, історія ринку й ціни ринку, які Smart Trader читав і раніше, тепер запитами нових сторінок ринку Steam, і те саме зняття ваших власних лотів; самі по собі вони лишили б без змін повідомлення про дані, з яким ви погодилися (його версія 21), і дату набрання чинності. Ця версія також приносить нове читання з вашою сесією Steam і новий дозвіл (розділи 2 і 3): коли сторінка Спільноти Steam приходить без свого вебтокена, фонова частина розширення спершу читає вебтокен, який несе ваш вхід у Спільноту Steam, з одного cookie `steamLoginSecure` сайту `steamcommunity.com`, з дозволом браузера «cookies», новим у цій версії (браузер не показує для нього жодного попередження), а без нього, як і раніше, запитує магазин; цей токен, як і токен магазину, тепер тримається в пам’яті контент-скрипта розширення в цій вкладці, який робить запити до Web API Steam, які Smart Trader уже робив, лише для акаунта, який показує сторінка: код Smart Trader на сторінці не отримує жодного з них, і нічого з них не зберігається, не пишеться в діагностичний журнал і нікуди більше не надсилається. Без токена вікно трейду й кнопка надісланих трейдів у шапці Steam тепер кажуть про це, а не показують порожнечу (рядок у вікні трейду й коротка підказка кнопки не частіше ніж раз на день); зберігаються лише часи цих двох повідомлень. Позначки «у трейді» тепер видно і на сторінці вашого інвентаря: там вони читають ваші активні трейди тим самим запитом до Web API, який уже робило вікно трейду (розділ 4, який тепер його називає), щонайбільше один раз за відкриття сторінки і зовсім ні, поки збережено список, молодший за 90 секунд, а недовга копія ідентифікаторів ваших предметів, яку вони зберігають, названа в розділі 2. Оскільки це нове читання з вашою сесією Steam і новий дозвіл, дата набрання чинності змінюється, а розширення знову показує повідомлення про дані, один раз (його версія 22).
2026-11-27 (1.24.19): новий необов’язковий одержувач, Anthropic (`api.anthropic.com`), для чату AI-помічника з вашим власним ключем Claude API (розділ 5; ключ, розділ 3; розмова, розділ 2), типово вимкнений і не під галочкою додаткових сервісів: власний перемикач на сторінці параметрів (дозвіл браузера на `api.anthropic.com` запитується в його кліку) і перемикач «AI-агент» у налаштуваннях Smart Trader. Надсилається лише тоді, коли ви надсилаєте повідомлення в його вікні: набраний вами текст, розмова до цього (або підсумок її старшої частини) і власні інструкції Smart Trader з описами його налаштувань, а також, коли запитання цього потребує, те, що інструменти читання помічника беруть з відкритої вами сторінки (кількості, вартість інвентарю, не більше 30 ринкових назв ваших предметів, значення налаштувань Smart Trader; ніколи ключ, токен, згода чи баланс вашого гаманця; не зберігається), до Anthropic під вашим власним обліковим записом. На ваше прохання помічник може також запропонувати зміну налаштувань показу у власному вікні Smart Trader і підготувати продаж у власному перегляді масового продажу: без вашого кліку там нічого не змінюється й нічого не виставляється, і надсилається не більше, ніж ваш вибір (застосовано чи скасовано, кількість предметів до виставлення й пропущених; ніколи ціна) або чому нічого не запропоновано (чому зміну відхилено, вимкнений перемикач, назви, яких не знайдено, продаж, що ще оцінюється). Підготовлений продаж робить власні запити масового продажу до Steam (завантаження всього інвентарю, читання лотів, що чекають вашого підтвердження, і цін, як і його кнопка), коли помічник його готує, ще до вашого кліку в перегляді. Зберігається на цьому комп’ютері: розмова 7 днів, поки ввімкнено «Пам’ятати розмови» (інакше до закриття браузера), яку «Очистити чат» одразу видаляє, як і вимкнення будь-якого з перемикачів; денна оцінка вартості й денний ліміт, які лишаються разом із ключем, коли перемикач вимикається (розділ 2). Голос, типово вимкнений і лише на цьому пристрої: з увімкненим «Голосове введення» кнопка «Голос» у чаті відкриває вікно розширення, де браузер розпізнає ваше мовлення лише своїм розпізнаванням на пристрої (мікрофон запитується для розширення, ніколи для сайту Steam; без мовного пакета браузера на пристрої нічого не розпізнається, а серверне розпізнавання самого браузера ніколи не використовується); текст, який ви залишите, потрапляє в поле повідомлення чату, де ви його редагуєте й надсилаєте. З увімкненим «Читати відповіді вголос» відповіді читає лише голос, встановлений на цьому комп’ютері. Smart Trader не записує, не зберігає й не надсилає жодного звуку ні Anthropic, ні будь-кому; мовний пакет, якщо потрібен, завантажує сам браузер після вашого кліку. Ліцензійна угода, що показується з повідомленням про дані, має нову версію, 2026-11-25 (одне речення в її розділі 7: відповіді помічника не є фінансовою порадою; її розділ про автоматизацію не змінився). Ваш вибір щодо додаткових сервісів, перемикач ретранслятора keys.land і ваша згода на автоматизацію лишаються як були. Оскільки це новий одержувач, дата набрання чинності змінюється, і розширення ще раз показує своє повідомлення про дані, один раз (його версія 23).
2026-11-28 (1.24.20): ця політика виправляє три речі, які вона вам казала; ці слова нічого не змінюють у тому, що робить розширення. Розділ 5 казав, що, поки галочку додаткових сервісів не позначено, ціни беруться лише з Ринку Steam: вони надходять також через сервер цін keys.land, наш власний сервер (ціни KEYS.LAND на ключі, квитки й самоцвіти, списки цін CS2 з cs2.sh і ціна ключа TF2 в рафінованому металі), який дозволений від початку, має власний перемикач і вже був названий у своєму рядку розділу 5. Розділ 3 казав, що жоден cookie ніколи не записується й не видаляється: це стосується дозволу «cookies», єдине читання через який він тепер описує повністю (у браузера запитується список сховищ cookie, щоб знайти сховище самої вкладки); окрім цього, код Smart Trader на сторінці записує cookie Steam `birthtime` для одного налаштування й один раз видаляє `bMarketOptOut`, як уже казав розділ 2. Розділ 5 також каже, що кнопку «перевірити на cs2.sh» поки не показано. Рядки повідомлення про дані й сторінки параметрів про сервер цін keys.land теж виправлено: вони досі називали показники обміну в Steam, яких у сервера більше не запитують, і казали, що до сервера звертаються, лише поки ціни KEYS.LAND увімкнені; тепер вони називають те саме, що й рядок сервера в розділі 5 (ціни KEYS.LAND, лише поки вони ввімкнені; списки цін CS2 з cs2.sh, списки marketdb.info так, як їх тримає наш сервер, ціна ключа TF2 в реф, останній список заблокованих профілів SteamRep і список сайтів для перевірки зовнішніх посилань, кожне за власним налаштуванням). Перший абзац цього розділу звужено цією самою зміною, і ми кажемо про це прямо: раніше він обіцяв, що зміна, яка виправляє те, що ця політика вам казала, теж змінює дату набрання чинності й знову показує повідомлення про дані; тепер він обіцяє це для нового виду даних, нового одержувача, нового дозволу чи нового читання з вашою сесією Steam, а виправлення слів, яке не приносить нічого з цього, як оце, записується тут як датований запис і лишає повідомлення. За попередніми словами цей запис показав би повідомлення знову. Без нового виду даних, отримувача чи дозволу: ті самі запити й ті самі cookie, що й раніше, кожен уже названий у цій політиці, тож повідомлення про дані, з яким ви погодилися, лишається (його версія 23), а дата набрання чинності не змінюється.
2026-11-28 (1.24.21): ця політика тепер називає запит до Steam, який розширення вже робило і якого вона не називала (розділи 2 і 4): запит Steam про гаманець (`GET steamcommunity.com/market/userbillinginfo`, з вашою сесією Steam; читання, яке нічого не змінює у вашому акаунті), який робиться з версії 1.24.17 на початку продажу, за кнопкою «Продовжити» продажу, призупиненого через ліміт гаманця, і коли Steam відхиляє лот, перед запусками «Моїх лотів», які перевиставляють, виставляють знову чи підвищують ціну, і коли на збережені константи комісії не можна покластися, а з версії 1.24.19 також коли відкривається вікно перегляду перевиставлення. Він читає константи комісії вашого гаманця і, для ліміту гаманця Steam, баланс вашого гаманця, кошти на утриманні й ліміти Steam. Розділи 2 і 4 казали, що баланс, кошти на утриманні й ліміти беруться зі сторінки: на нових сторінках ринку Steam, які не містять даних гаманця, і там, де потрібна новіша відповідь, вони беруться з цього запиту. Зберігаються лише константи комісії (розділ 2 тепер називає також їхній час і те, звідки вони взяті); баланс, кошти на утриманні й ліміти лишаються в пам’яті сторінки, доки сторінку не закрито, і ніколи не зберігаються, не пишуться в діагностичний журнал і нікуди не надсилаються. Із цієї версії «Змінити ціну…» на лоті й «Змінити ціну ×N…» на стаку лотів у «Моїх лотах» роблять той самий запит, коли для валюти вашого гаманця констант комісії не збережено, щоб запитання могло відкритися: той самий запит і ті самі дані, ще в одному випадку. Розділ 5 тепер також каже, що із цієї версії посилання «cs2.sh» у заголовку таблиці «Ціни на маркетплейсах (cs2.sh)» на сторінці предмета CS2 на Ринку Steam відкриває власну сторінку предмета на cs2.sh, з ринковою назвою предмета і вибраною в таблиці фазою Doppler в адресі, там, де раніше воно відкривало першу сторінку cs2.sh: звичайне посилання, яке відкривається лише за вашим кліком, як уже відкривається «Відкрити на cs2.sh», і сам Smart Trader, як і раніше, не робить жодного запиту до cs2.sh. Цей запис також виправляє запис від 2026-10-16 (1.12.14) у цьому списку, який каже, що інша збірка Smart Trader відкриває 3D-переглядач в окремому спливному вікні: цієї збірки більше немає. Smart Trader є лише розширенням браузера, і його кнопка «3D View» показує 3dview.cs2inspects.com у власному вікні розширення, а інші переглядачі у вкладці, або кожен переглядач у вкладці, коли так вказує «Де «3D View» показує переглядач» (розділ 5); той запис лишається таким, яким його написано, як і кожен датований запис. Без нового виду даних, одержувача чи дозволу: ті самі дані гаманця, які Smart Trader читав і раніше, від самого Steam, і посилання на сайт, який ця політика вже називає, з тим, що «Відкрити на cs2.sh» уже ставить в адресу, тож повідомлення про дані, з яким ви погодилися, лишається (його версія 23), а дата набрання чинності не змінюється.

### 10. Контакт
ggggggdev@gmail.com

Smart Trader — незалежний проєкт. Він не пов’язаний з Valve Corporation, не схвалений і не спонсорований нею. Steam і
логотип Steam — товарні знаки та/або зареєстровані товарні знаки Valve Corporation у США та/або інших країнах.

---

## Русский

**Действует с:** 2026-11-27 · **Контакт:** ggggggdev@gmail.com

Smart Trader добавляет инструменты для обмена на страницы Steam: сводки предложений обмена и цены предметов, более
быстрое принятие выбранных вами предложений, помощники для инвентаря и торговой площадки, итоги истории обменов,
проверку репутации партнёров, предупреждения о фишинге и скаме и уведомления на рабочем столе. Эта политика
описывает все данные, с которыми работает расширение, куда они уходят и как их удалить. Она соответствует коду
расширения; если код начнёт иначе обращаться с данными, изменятся и эта политика, и уведомление в расширении, а
расширение снова попросит вашего согласия, прежде чем что-либо делать.

### 1. Ничего не происходит без вашего согласия
После установки расширение показывает уведомление о данных. Пока вы не нажмёте «Согласен», ничего не работает на
страницах Steam и запросов нет; хранится лишь служебное состояние установки (какие дополнительные сервисы включены,
счётчики диагностики), без личных данных.

### 2. Данные на вашем компьютере
Хранятся в вашем браузере на этом компьютере — в хранилище расширения (`chrome.storage.local`), а для более
крупных кешей в собственной IndexedDB сайтов Steam (см. после этого списка) — и никому не отправляются, в том числе
нам:
- ваши настройки Smart Trader и состояние его панелей и туров;
- метки предметов и заметки, которые инструменты ведут о предметах;
- сохранённые вами ссылки для обмена (они содержат токен ссылки партнёра, а после прочтения — никнейм партнёра и адрес
  его аватара) и ваша собственная ссылка (с вашим никнеймом и адресом аватара);
- итоги и кеши с открытых вами страниц: итоги истории обменов и инвентаря, описания предметов, цены торговой
  площадки, результаты проверки репутации, списки друзей, записи принятых вами предложений (с никнеймом партнёра),
  история корзины магазина; цены ключей, билетов и самоцветов, в последний раз прочитанные из Telegram-канала
  KEYS.LAND (шесть цен, номер и время поста, когда страница прочитана и почему последнее чтение не удалось, если так: не
  дольше недели);
- ваш собственный никнейм для каждого аккаунта (сутки), чтобы уведомление на рабочем столе могло быть подписано им;
  предметы трейдов, отправленных из этого браузера (названия и изображения; 60 трейдов на аккаунт, 5 аккаунтов, не
  дольше 15 дней), чтобы уведомление о принятии такого трейда могло их назвать;
- идентификаторы ваших собственных предметов, которые есть в ваших активных трейдах (только игра, контекст и номер
  каждого предмета: без названий, трейдов и контрагентов), на 90 секунд, чтобы окно трейда или страница вашего
  инвентаря, открытые сразу после этого, могли отметить их «в трейде», не спрашивая Steam снова; вместо них, после
  того как трейд отправлен, принят, отклонён или отменён из этого браузера, только время этого, а на 5 минут после
  чтения этого списка, которое ничего не дало, только его время, SteamID64 вашего аккаунта и слово о причине;
- ваши лоты, которые ещё ждут вашего подтверждения (в мобильном приложении Steam или по почте), чтобы инструменты
  продажи никогда не выставляли эти предметы снова; каждый хранится не дольше недели, с номером своего лота в Steam
  (чтобы предмет снова был свободен, как только этот лот отменён);
- то, что инструменты наборов карточек читают из ваших собственных значков Steam: размеры и списки карточек наборов,
  ваши уровни значков и сколько копий каждой карточки у вас есть (хранятся с односторонним хешем вашего аккаунта, так
  что другой аккаунт, входящий в этом браузере, их не видит), а также уровень и XP вашего аккаунта; уровни значков
  чужого профиля держатся только пока открыта его страница и не сохраняются;
- ваш выбор в параметрах расширения (дополнительные сервисы, звук);
- могут ли работать инструменты на страницах backpack.tf: одно «да / нет», которое код Smart Trader на страницах
  Steam копирует из настроек («Страницы backpack.tf» и переключатель игры «Team Fortress 2»), чтобы фоновая часть
  расширения загружала эти инструменты на backpack.tf только пока включены оба;
- ваш API-ключ pricempire, если вы зададите его на странице параметров расширения (никогда на сайте):
  хранится в собственном хранилище расширения отдельно от настроек (его собственная база
  данных, которую не может прочитать ни одна веб-страница и ни одна часть расширения, работающая на странице), никогда
  не передаётся страницам Steam, фоновая часть расширения отправляет его только в pricempire (раздел 5);
- ваш API-ключ steamapis.com, если вы зададите его на странице параметров расширения (никогда на сайте):
  хранится в собственном хранилище расширения отдельно от настроек (его собственная база данных, которую не может прочитать ни одна веб-страница и ни одна часть расширения, работающая на странице), никогда не передаётся страницам Steam, фоновая
  часть расширения отправляет его только на steamapis.com (раздел 5); и, только в этом браузере, сколько запросов прошло
  через него (в этом месяце, сегодня) и их обычное время;
- то, что нужно Защите от фишинга и скама (отдельная вкладка в настройках Smart Trader; экспериментальная функция,
  по умолчанию выключена: ничто из этого пункта не читается и не хранится, пока вы не
  включите одну из её проверок; каждая проверка: свой переключатель), чтобы заметить изменение, — только как односторонние ключевые хеши (отпечатки, сделанные на этом
  компьютере со случайным ключом этой установки; самих данных из них не прочитать): сессии и устройства из списка
  авторизованных устройств вашего аккаунта и строки e-mail, телефона и Steam Guard вашего аккаунта; трейды,
  отправленные из этого браузера (не дольше 15 дней); трейды, которые вы отменяете на страницах трейдов Steam (не
  дольше 15 дней, чтобы собственная отмена никогда не принималась за признак фишинга); сессии, трейды и собеседники, которых вы отметили «Да, это я»
  или «Это другой человек»; сессии и трейды, о которых уже было предупреждение (чтобы оно не повторялось на каждой проверке:
  предупреждение об устройстве, закрытое через ×, возвращается на следующий день, если всё ещё актуально); кроме них — время
  попыток автоматической отмены (для предела 5 в час), сколько предметов в вашем собственном инвентаре на сервере Steam
  для каждой игры (только количества, без предметов), когда проверка ваших трейдов началась для вашего аккаунта,
  ключевой хеш партнёра трейда, который этот браузер сейчас отправляет (10 минут), ваши собственные трейды, отменённые
  где-то ещё (как хеши, 40 минут), отмены, ещё стоящие в очереди, и какая вкладка ведёт проверку. Слова открытого предупреждения
  безопасности (название и место устройства, SteamID и никнейм партнёра, номера трейдов, которых оно касается) хранятся только в
  этом предупреждении, пока вы на него не ответите или не закроете его, не дольше 24 часов; предупреждение о самозванце в чате так же
  хранит своими словами два сравнённых никнейма и SteamID собеседника. Если слежение за трейдами выключено, защита держит фоновое
  слежение за трейдами для своей проверки трейдов, с его обычными записями: SteamID вашего аккаунта со счётчиками
  трейдов и номера прочитанных им принятых отправленных трейдов. Список друзей веб-чата и его открытые личные чаты (имена, имена,
  которые вы дали друзьям, аватары; групповые чаты — никогда) читаются на вашем компьютере, пока открыта страница чата,
  и не сохраняются — кроме слов открытого предупреждения (выше). Ваши страницы входящих и отправленных трейдов, прочитанные для проверки скрытых отправленных трейдов
  и проверки предметов трейда (предметы каждого трейда), сравниваются с тем, что показывает
  страница, в памяти и не сохраняются (их трейды, партнёры, предметы и игры предметов не сохраняются; только предупреждение,
  которое поднимает одна из проверок, хранит своими словами номера трейдов, которых оно касается, — не больше 10 — и,
  для скрытого трейда, отправленного не из этого браузера, SteamID и никнейм его партнёра, пока вы на него не ответите
  или не закроете его, не дольше 24 часов). Ничего из этого никуда не отправляется, кроме самого текста уведомления вашему собственному Telegram-боту, когда вы его включаете (раздел 5);
- (только расширение браузера) пока включено «Защита от фишинга и скама» → «Предупреждать перед переходом по внешним ссылкам …»: список сайтов, которые публичные списки называют фишинговыми, мошенническими или сайтами азартных игр, загруженный с нашего сервера (раздел 5) и сохранённый в собственной базе данных расширения с его меткой, временем и числом сайтов, временем загрузки и последней попытки и словом последней ошибки, если она была; ничего о вас. Ссылка, которую вы открываете через страницу Steam «Leaving Steam», проверяется по нему на вашем компьютере только по имени её хоста, и ничего из этой проверки не сохраняется и не отправляется. Список остаётся, пока его не заменит более новый; «Удалить все данные Smart Trader» удаляет его;
- последние курсы ключа в реф, прочитанные с нашего сервера (два числа, их время и метка сервера), и цена ключа, прочитанная со страницы backpack.tf, которую вы открывали, с её временем; ничего о вас;
- пока включено Репутация → «steamrep.com»: последний список заблокированных профилей SteamRep, загруженный с нашего сервера (раздел 5), с его временем и меткой; ничего о вас. Профиль проверяется по нему на вашем компьютере; «Удалить все данные Smart Trader» удаляет его;
- стоимость ваших собственных инвентарей рядом с балансом кошелька, для каждого аккаунта (не больше трёх):
  источник цен, итоги, количества предметов и время — никогда предмет, название или список, под SteamID аккаунта;
- собственные курсы Steam для используемых валют (вашего кошелька и выбранной в «Показывать цены в
  валюте»): каждый курс со временем чтения, рыночный идентификатор эталонного предмета, из которого он прочитан, а после
  неудачного чтения — его время и сколько неудач было подряд — ничего о вас; курс используется не больше недели,
  «Очистить кэш цен» (Общие → Инструменты) удаляет их;
- для мигающей кнопки в шапке Steam, для каждого аккаунта под его SteamID: идентификаторы ваших
  отправленных трейдов, которые ждут подтверждения в мобильном приложении Steam или по почте (не больше 100, каждый не
  больше 15 дней), и время трейдов, отправленных из этого браузера за последний час (не больше 20); удаляются, пока
  настройка этой кнопки выключена;
- для количества предметов в шапке Steam, для каждого аккаунта под его SteamID (не больше трёх аккаунтов):
  кроме количества в каждом инвентаре и времени, когда оно прочитано, — трейды на удержании, предметов которых ждёт этот
  подсчёт (id трейд-оффера, когда Steam заканчивает удержание и в какие из ваших инвентарей — номера игры и контекста —
  придут его предметы; не больше 50, каждый до суток после конца удержания), и время самого нового трейда, увиденного
  на ваших собственных страницах истории трейдов или трейд-офферов — только количества, идентификаторы и время, без
  названий предметов;
- темп Quick accept: сколько миллисекунд на предмет Steam потратил на чистые принятия 20 предметов и больше
  в этом браузере (последние 10 для каждой игры и для всех игр), для его обратного отсчёта и более долгих ожиданий, пока
  Steam медленный, — только числа, без трейдов и без аккаунта;
- когда уведомления о продажах на вкладке «Уведомления» включены («Продажи на Рынке Steam», выключено, пока
  вы их не включите), одна запись для аккаунта этого браузера, под его SteamID (вход в другой аккаунт начинает её
  заново, ничего не сообщая о прежнем): самые новые продажи ваших собственных лотов на Рынке Steam, которые этот
  браузер увидел и о которых ещё не уведомил (рыночное название предмета, сколько заплатил покупатель и сколько
  получили вы с id валюты Steam, время продажи — для 12 самых новых; для более старых только их количество и общие
  суммы по каждой валюте, со временем самой давней из них), время самого нового события вашей истории Рынка
  (выставление или снятие лота, покупка, продажа) с id лотов и покупок Steam только продаж этой секунды (чтобы
  считать каждую продажу один раз) и время последнего чтения вашей истории Рынка и последнего уведомления — для одного
  уведомления за период; ничего о покупателе; когда вы выключаете уведомления, запись остаётся как есть, «Удалить все
  данные Smart Trader» удаляет её;
- для лимита кошелька Steam (Steam не принимает лот, с которым баланс вашего кошелька вместе с вашими
  лотами превысил бы его): сумма ваших собственных лотов (их количество, сколько платят покупатели и сколько получаете
  вы, в сотых долях валюты вашего кошелька, и время подсчёта), одна запись для аккаунта, который вошёл, под его SteamID
  (другой аккаунт или другая валюта начинает её заново). Баланс вашего кошелька, средства на удержании и лимиты Steam
  читаются со страницы каждый раз, когда проверяется лот, или из запроса Steam о кошельке, названного в разделе 4 (его
  ответ остаётся в памяти этой страницы, пока страница не закрыта), и не сохраняются, не пишутся в диагностический журнал
  и не отправляются;
- адреса значков игр (CS2, TF2, Dota 2 и собственного значка Steam), как их называют данные собственных
  страниц Steam, проверенные как адреса картинок Steam, чтобы их показывали вкладки настроек; ничего о вас;
- сколько трейдов у вас было с каждым торговым партнёром и дни первого и последнего из них — только как
  односторонние ключевые хеши SteamID партнёра с количествами и днями (без имён, без предметов), для каждого аккаунта
  (не больше пяти, по 2 000 партнёров), вместе с ключевыми хешами 4 000 самых новых трейдов (id трейд-оффера или
  партнёра с минутой трейда) и их днями, чтобы считать каждый трейд один раз, и тем, насколько прочитана история
  трейдов, собранные со страниц истории трейдов, которые вы открываете, трейдов, которые вы принимаете, и ваших отправленных трейдов, которые слежение за трейдами читает принятыми; Защита от фишинга и скама
  показывает «Ни одного трейда с <дата>» на трейде от партнёра, которого в ней нет. Ничего никуда не отправляется;
  «Забыть историю партнёров» (настройки Smart Trader → Защита от фишинга и скама) удаляет её;
- ваши собственные цены предметов, заданные в Редакторе цен (настройки Smart Trader → Редактор цен): в каждой
  строке рыночное название предмета и показанное название, его игра, путь картинки Steam, для цены одного
  конкретного предмета («Этот предмет») идентификатор этого предмета, цена и её валюта, время, когда её задали, и
  то, поставили ли вы в этой строке галочку «Защита от продажи»; вместе с ними список игр вашего инвентаря для
  редактора (названия и количество предметов), под SteamID64 вашего аккаунта (список другого аккаунта читается как
  пустой), не больше 5 000 строк, в базе `ct-cache` сайта steamcommunity.com (ниже), с небольшим итогом их
  количества и количества строк с галочкой «Защита от продажи» в хранилище расширения, чтобы другие ваши вкладки
  Steam увидели изменение и чтобы Smart Trader ничего не выставлял на продажу, пока не прочитает строки с галочкой.
  Smart Trader показывает их вместо цен рынка, а пока включено «Использовать мои собственные цены из Редактора цен»,
  продаёт по ним; предмет строки с галочкой «Защита от продажи» (строка «По названию»: любой предмет с этим
  названием) он не выставляет на Рынок Steam независимо от того, включена эта настройка или нет; они никуда не
  отправляются. Их удаляют «Удалить», «Убрать отсутствующие» и «Очистить всё» Редактора цен, а также «Удалить все
  данные Smart Trader»; «Очистить кэш предметов» и «Очистить кэш цен» их не трогают; файл резервной копии настроек,
  который вы экспортируете, тоже их содержит;
- предметы, которые вы отметили «Уведомить, когда можно будет обменять» в их карточке в инвентаре: игра,
  идентификатор предмета и дата, которую даёт Steam, под SteamID64 вашего аккаунта, не больше 200 предметов, чтобы
  вам сказали, когда наступит дата; предмет убирается, как только вам сказали, когда он покидает ваш инвентарь или
  когда вы снимаете отметку; ничего никуда не отправляется (само уведомление идёт вашему собственному Telegram-боту,
  только если вы его включили и отметили этот вид, раздел 5);
- когда Smart Trader в последний раз говорил вам в шапке Steam и в окне трейда, что Steam не дал веб-токена (раздел
  3): только эти два времени и ничего больше, чтобы говорить об этом не чаще одного раза в день;
- для AI-помощника (раздел 5): его разговор (набранные вами сообщения, его ответы, их время и оценку стоимости, а также итог старшей части), только пока помощник включён, в собственной базе расширения 7 дней, пока включено «Помнить разговоры» (по умолчанию включено), иначе в памяти браузера до его закрытия; «Очистить чат» сразу его удаляет, и он удаляется, когда выключается любой из переключателей помощника (его карточка на странице параметров или «AI-агент» в настройках Smart Trader); дневную оценку стоимости (одна сумма за день этого компьютера, растущая после каждого ответа; новый день начинает её с нуля), дневной лимит, установленный вами на странице параметров (хранится только после того, как вы его изменили; иначе 1 доллар в день), и ваш ключ Claude API (раздел 3): эти три остаются, когда переключатель выключается, пока вы не нажмёте «Забыть ключ» (ключ) или «Удалить все данные Smart Trader» (все три);
- ваш ответ на уведомление о данных и ваше принятие Лицензионного соглашения: только его версия, время и ваш выбор
  насчёт автоматизации (автопринятия, автоотмены), без данных аккаунта; страница параметров расширения
  (Обзор) показывает их в строке диагностики под уведомлением о данных вместе с состоянием дополнительных сервисов и id
  расширения, а также счётчики, которые хранятся только в памяти браузера, пока он не закрыт: сколько раз с запуска
  браузера показано уведомление и почему и сколько чтений хранилища расширения не удалось.

Более крупные из этих записей хранятся не в хранилище расширения, а в собственной IndexedDB сайтов Steam в
вашем браузере (база данных `ct-cache` сайта steamcommunity.com, а также store.steampowered.com, когда страницы
магазина пользуются этими кешами): описания предметов (на странице Steam не на английском — вместе с английскими
описаниями из раздела 4: там не больше 20 000 классов предметов, иначе 5 000; английское описание запрашивается снова
через 30 дней), цены Торговой площадки сообщества и цены книг заявок, наборы карточек и уровни значков, предметы
отправленных вами трейдов, история партнёров, журнал времени Quick accept (идентификаторы трейдов только как короткие
коды), названия предметов, которые предлагают настройки шапки, и история книги заявок каждой открытой
вами страницы предмета для индекса страха и жадности (время, количество лотов и заявок на покупку, спред и индекс:
строка в час за 7 дней, строка в день до этого, не больше 30 дней и 500 предметов); также одну копию ваших собственных «Моих
лотов» (номер каждого лота, название, игру и изображение предмета, две цены и дату выставления, как их показал Steam,
с коротким кодом вашего аккаунта, а не самим SteamID; показывается только моложе 24 часов; записывается только после
того, как прочитаны все страницы Steam списка от 300 лотов), чтобы следующий визит сразу показал список, пока
грузятся страницы Steam; а также ответы Steam для проверки цен «Моих лотов» (10 минут) и истории цен, которые читают
инструменты продажи (15 минут): только публичные числа рынка. Ничего из этого никуда не отправляется. Копию ваших
собственных лотов, которую хранят для быстрого показа «Моих лотов», удаляют, когда вы в следующий раз откроете «Мои
лоты», если она принадлежит другому аккаунту, другой валюте кошелька или другому языку Steam, устарела или больше не
используется; на следующей странице Сообщества Steam, которую вы откроете, как только ей больше 24 часов, функция
выключена или кэш очищен; и когда вы откроете страницу рынка без входа в аккаунт. «Очистить кэш предметов» (описания,
наборы карточек и уровни, предлагаемые названия) и «Очистить кэш цен» (цены и история индекса страха и жадности), оба
также копию «Моих лотов», в настройках Smart Trader → Общие → Инструменты, а также «Забыть
историю партнёров» их удаляют; «Удалить все данные Smart Trader» на странице параметров расширения тоже
удаляет эту базу — вместе с другими базами данных Smart Trader на сайтах Steam (раздел 8). Когда включено «Проверять, не самые ли дешёвые мои лоты того же предмета», эта база
также хранит цены, по которым Smart Trader выставил каждый предмет (игра, валюта кошелька, название предмета, цена для
покупателя, количество и время, с тем же коротким кодом вашего аккаунта; не больше 30 дней и 5 000 предметов), чтобы
массовая продажа не выставляла ниже вашего собственного лота; «Очистить кэш цен» их удаляет, и они никуда не отправляются.
Для порядка инвентаря Steam по самоцветам («Самоцветы: сначала больше» или «Самоцветы: сначала меньше» в списке
«Сортировка») эта база также хранит стоимость в самоцветах тех типов предметов, которые встретились в этом инвентаре:
номера игры, типа предмета и рамки, количество самоцветов, в которые превращается один такой предмет, и время, когда
её прочитали (это стоимость типа предмета в Steam: без предмета, без идентификатора предмета и без аккаунта). Её
читают из Steam, только пока инвентарь Steam показан в этом порядке, один раз на тип предмета, тем же запросом к
Steam, который читает стоимость предмета в самоцветах перед его превращением в самоцветы, и хранят, чтобы в следующий
раз порядок появился сразу: значение используется 7 дней, хранится не больше 60 000 типов предметов, а более давние
значения и те, что сверх этого числа, удаляются, когда страница инвентаря в следующий раз открывается с выбранным
порядком по самоцветам. «Удалить все данные Smart Trader» их удаляет; «Очистить кэш предметов» и «Очистить кэш цен»
их не трогают; они никуда не отправляются.
Ваши собственные цены из Редактора цен (выше) тоже хранятся в этой базе.
Для собственных списков Smart Trader на страницах рынка Steam (раздел 4) эта база также хранит списки самых популярных предметов каждой игры для «Классического рынка» так, как их дал поиск рынка Steam (названия, изображения, количества и собственные тексты цен Steam: публичные данные рынка, ничего о вас; 10 минут), и рыночные идентификаторы (item_nameid) предметов, которые называет страница мультипродажи Steam, чтобы страница предмета могла показать книгу заявок в другой валюте (публичные числа, которые никогда не меняются; не больше 5 000, без ограничения возраста); копия «Моих лотов» (выше) хранится частями по 500 строк, и заново записываются только изменившиеся части. Хранилище расширения хранит для этих страниц несколько мелких значений: включена ли галочка «Стаки» каждого списка, показывают ли «Мои лоты» и история список Smart Trader или страницу Steam, развёрнут ли собственный список игр главной страницы рынка, постоянные комиссии вашего кошелька (его валюта, комиссия Steam, обычная комиссия игры, минимум рынка и шаг цены, со временем, когда они сохранены, и с тем, взяты ли они со страницы или из запроса Steam о кошельке `steamcommunity.com/market/userbillinginfo` (раздел 4), не больше чем для 3 валют; никогда не баланс) и то, как Steam записывает валюту, адреса рынка, на которые Steam ответил своей страницей вместо данных (чтобы их не запрашивали снова сразу, с короткими пометками вашего аккаунта и сессии, никогда не самой сессией), и время, когда список рынка Steam в последний раз изменился. Ничего из этого никуда не отправляется; «Удалить все данные Smart Trader» удаляет всё это. Пока Smart Trader снимает или отменяет ваши лоты либо массовая продажа инвентаря их выставляет (раздел 4), хранилище расширения держит в этом браузере одну небольшую запись об этом действии (его вид, сколько в нём лотов, сколько уже выполнено, приостановлено ли оно и когда, а также случайное слово, которое обозначает его вкладку: ни лота, ни предмета, ни аккаунта), чтобы другая вкладка Smart Trader ждала его, а страница, закрытая посреди него, могла сказать, сколько успели; конец действия её удаляет, а запись старше 7 дней больше не используется и удаляется, когда Smart Trader в следующий раз к ней обратится. Пока Smart Trader перевыставляет ваши лоты, снимая их с рынка и выставляя снова («Перевыставлять (снять и выставить снова) кнопками Smart Trader»), он ведёт журнал этого действия в этом браузере, в собственной базе данных steamcommunity.com (`ct-journal`), записывая его перед каждым шагом, чтобы страница, закрытая посреди действия, могла сказать, какие лоты сняты с рынка и не выставлены снова: одна запись на лот, под короткой пометкой вашего аккаунта, с номерами его игры и контекста, идентификатором его предмета и номером лота в Steam, рыночным названием предмета, количеством единиц, старой и новой ценой единицы с валютой, его состоянием (снимается, снят с рынка, выставляется, неясно), а после нового выставления ещё и отправленными единицами и номером нового лота; для предмета, которого в вашем инвентаре несколько единиц одного названия, также идентификаторы предметов этого названия в вашем инвентаре до снятий этого действия (до 100 в самой записи; больше хранятся один раз на действие и название в отдельной записи, не больше 50 000 идентификаторов на действие), чтобы вернувшуюся единицу можно было отличить от тех, что оставались у вас. Вместе с ним хранилище расширения держит одну небольшую пометку незавершённого действия (сколько лотов в нём запланировано, идентификатор и время действия, короткую пометку вашего аккаунта и контрольный код, который отличает собственные записи журнала от записанных скриптом страницы: ни лота, ни предмета, ни цены). Запись удаляется, как только её лот выставлен снова (или выяснилось, что он так и не был снят с рынка), кнопками «Выставить снова» и «Проверить сейчас» в строке, которую показывает следующая страница рынка или инвентаря, когда его предмет выставлен снова или продан, кнопкой «Забыть» там же и не позже чем через 14 дней; записи названий и пометка действия удаляются вместе с последней записью действия; не больше 250 записей. «Очистить кэш предметов», «Очистить кэш цен» и собственное сокращение кешей журнал не трогают; «Удалить все данные Smart Trader» его удаляет (раздел 8). Ничего из этого не покидает ваш браузер: журнал никогда не отправляется, не пишется в диагностический журнал и не попадает в резервную копию настроек. Когда Steam применяет другую цену, чем отправило изменение цены на месте, хранилище расширения хранит номер этого лота с короткой пометкой вашего аккаунта не дольше 30 дней (не больше 50; без предмета и цены), чтобы Smart Trader сам не отправлял цену этого лота снова ни в одной вкладке; а когда Steam отвечает, что цену лота сейчас нельзя изменить на месте, 15 минут хранится время этого ответа (ничего о самом лоте).

Несколько функций страниц также хранят небольшие значения в собственном хранилище сайта Steam в вашем браузере
(`localStorage` и IndexedDB сайтов steamcommunity.com или store.steampowered.com, например кеш цен торговой
площадки для инструментов продажи и списки цен включённых вами источников цен: названия предметов с ценами и
количествами, ничего о вас; также один список цен CS2 (Рынок Steam и пять маркетплейсов), который сервер цен keys.land передаёт с cs2.sh, хранится по умолчанию 60 минут («Список cs2.sh: спрашивать снова через» на вкладке CS-2), названия предметов с ценами и количествами и ничего о вас, удаляется кнопкой «Очистить» на вкладке «Источники цен»; также идентификаторы предметов CS2 на маркетплейсах (Buff, Youpin, C5GAME) для ссылок в карточке предмета, один файл с того же сервера, хранится 24 часа, ничего о вас, удаляется той же кнопкой «Очистить»; запись списка цен marketdb.info также говорит, откуда он (копия нашего сервера цен или сам marketdb.info), а после неудачного чтения нашего сервера хранится его ожидание (его конец, причина и число сетевых сбоев подряд), ничего о вас; пока включено размытие для стримов, — какое из трёх включено: кошелёк, имена,
аватары, чтобы оно действовало с первого кадра страницы), как это делают и сами страницы Steam. «Удалить все
данные Smart Trader» удаляет и эти базы IndexedDB (раздел 8); несколько значений в `localStorage` остаются, пока вы не
очистите данные этого сайта в браузере. Одна настройка также записывает собственный cookie настроек Steam, как это
делает кнопка самого Steam: «Пропускать проверку возраста в магазине» (Магазин Steam, по умолчанию включено)
записывает `birthtime` на store.steampowered.com: постоянную дату рождения (1 января 1980 года), которая отвечает на
проверку возраста магазина. Steam читает его вместе со своими страницами; в нём нет ничего о вас, и никуда больше он не
отправляется. Steam убрал классические страницы рынка: настройка, которая записывала для них cookie Steam
`bMarketOptOut`, убрана, а cookie, записанный предыдущей версией расширения, удаляется один раз.

### 3. Ваша сессия Steam и токены
Когда вы пользуетесь страницами Steam, код расширения на странице использует идентификатор сессии и веб-токен,
которые держит сама открытая страница Steam, и токены ссылок для обмена. Они используются **только** в запросах к
Steam (`steamcommunity.com`, `store.steampowered.com`, `checkout.steampowered.com`, `api.steampowered.com`) — так же,
как их использовала бы страница Steam. Идентификатор сессии и веб-токен расширение никогда не сохраняет и не передаёт
своей фоновой части.
Страница Сообщества Steam, которая приходит без своего веб-токена, получает его через расширение. Сначала фоновая
часть читает веб-токен, который уже несёт ваш вход в Сообщество Steam: один cookie `steamLoginSecure` сайта
`steamcommunity.com`, прочитанный в браузере с разрешением «cookies» (браузер не показывает для него никакого
предупреждения), из cookie той вкладки, которая просит (для вкладки в режиме инкогнито только её собственные, никогда
не cookie профиля другого окна): чтобы найти их, она запрашивает у браузера его список хранилищ cookie
(`chrome.cookies.getAllCookieStores`: идентификаторы хранилищ и номера их вкладок, ни одного cookie), а для вкладки,
которую этот список не называет, cookie не читается вообще. Через это разрешение никакой другой cookie не читается, не
записывается и не удаляется; кроме этого, код Smart Trader на странице только записывает собственный cookie настроек
Steam `birthtime` для одной настройки и один раз удаляет cookie `bMarketOptOut`, записанный предыдущей версией, как
говорит раздел 2. Из cookie `steamLoginSecure` фоновая часть берёт только токен, и только такой, который принадлежит тому же аккаунту, предназначен для
Сообщества Steam и не истекает в течение 5 минут. Если такого нет, она запрашивает токен у магазина Steam
(`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, тот же запрос, который делают страницы самого магазина
Steam) с вашими cookie магазина. Любой из этих токенов держится только в памяти контент-скрипта Smart Trader в этой
вкладке, той части расширения, до которой не достают ни страница Steam, ни другие скрипты на ней: код Smart Trader на
странице получает заменитель, который ничего не стоит вне расширения, а сам контент-скрипт делает запросы этого кода к
`api.steampowered.com`, названные в разделе 4, с токеном, только для аккаунта, который показывает страница. Токен
никогда не хранится, не пишется в диагностический журнал и никуда больше не отправляется; его запрашивают заново,
когда он истекает или Steam его отклоняет. Без токена окно трейда и кнопка отправленных трейдов в шапке Steam говорят
об этом (откройте один раз магазин Steam, затем перезагрузите страницу; или, если браузер теперь вошёл в другой
аккаунт Steam, перезагрузите страницу), а не показывают пустоту; строка в окне трейда и короткая подсказка кнопки
появляются не чаще одного раза в день.
Токены ссылок хранятся только внутри сохранённых вами ссылок (раздел 2). Ни один из них никуда
больше не отправляется: фоновая часть расширения отклоняет любой запрос к сайту не Steam, похожий на содержащий его.

Токен вашего собственного Telegram-бота (только если вы его настроили, раздел 5) — не токен Steam: он хранится только на этом компьютере, в собственной базе данных расширения, вводится только на странице его параметров и отправляется только на `api.telegram.org`, в адресе собственных запросов бота, как того требует Bot API Telegram. Он никогда не передаётся веб-странице, не пишется в диагностический журнал, не попадает в резервную копию настроек и не синхронизируется с другим компьютером.

Ваш собственный ключ Claude API (только если вы его сохраните, раздел 5) тоже не токен Steam: он хранится только на этом компьютере, в собственной базе расширения, вводится только на странице его параметров (которая показывает только его начало и конец) и отправляется только на `api.anthropic.com`, в заголовке собственных запросов помощника. Он никогда не передаётся веб-странице, никогда не записывается в диагностический журнал, никогда не попадает в резервную копию настроек и никогда не синхронизируется с другим компьютером.

### 4. Запросы к Steam
Инструменты читают открытые вами страницы Steam и запрашивают у Steam больше того же (историю, описания предметов,
цены, состояние предложений) с вашей сессией Steam, как это сделала бы страница. На странице Steam на языке, отличном
от английского, они также запрашивают у Steam английское описание класса предмета TF2 или CS2, строки которого не
могут прочитать на этом языке (не более 200 за посещение страницы, в фоне; хранится вместе с описаниями предметов
раздела 2 и запрашивается снова через 30 дней); это уходит только в Steam. Пока уведомления о продажах на
вкладке «Уведомления» включены, одна вкладка браузера читает вашу собственную историю Рынка Steam
(`steamcommunity.com/market/myhistory/`) с вашей сессией Steam раз за выбранный вами период (по умолчанию 15 минут) —
ради самых новых продаж ваших собственных лотов; ничего никому не отправляется, кроме уведомления о продаже вашему собственному Telegram-боту, когда вы его включаете и отмечаете этот вид (раздел 5). Инструменты наборов карточек читают у
Steam подробности ваших собственных значков (наборы карточек, ваши уровни и XP), а страницы значков публичного
профиля — только когда вы просите уровни этого профиля. Крафт значков из наборов карточек — это изменение в вашем
аккаунте: он отправляется в Steam (по одному крафту) только после того, как вы увидели план — игры, наборы и XP — и
подтвердили его; его можно остановить в любой момент. Остальные изменения в вашем аккаунте отправляются в Steam
только тогда, когда вы сами их запускаете: принятие выбранных вами предложений, выставление предметов на продажу на
торговой площадке (после просмотра цен или — когда вы после предупреждения выбираете «Продавать, как только прочитана
цена» — каждый предмет, как только прочитана его цена) или снятие лотов, превращение предметов в самоцветы и открытие
наборов карточек. Первое исключение — автопринятие (по умолчанию выключено): после вашего отдельного согласия (собственный
флажок «Разрешить автоматическое принятие входящих подарочных трейдов», выключен, пока вы его не отметите) и когда вы
его включите, оно само принимает входящие предложения, в которых вы ничего не отдаёте. Второе исключение — автоотмена
Защиты от фишинга и скама (по умолчанию «Выключено»): она требует того же согласия на автоматизацию (без
него настройка читается как «Выключено»), и когда вы выберете «Только по признакам фишинга» или «Все, отправленные не
из этого браузера», она сама отменяет трейды, отправленные с вашего аккаунта не из этого браузера, — один запрос к
Steam на трейд, не более 5 попыток в час (неудачная попытка тоже считается); трейд, отправленный из этого браузера,
никогда не отменяется, как и трейд, уже находящийся на удержании или под защитой трейда Steam (всё, что вы в
нём отдаёте, — предметы Counter-Strike 2), пока включено «Не отменять автоматически трейды, уже находящиеся на
удержании (escrow) или под защитой трейда (trade protection)» (по умолчанию включено). Проверки защиты только читают с вашей сессией Steam: список авторизованных устройств вашего
аккаунта (`api.steampowered.com` с веб-токеном страницы, по умолчанию каждые 20 минут, из одной вкладки) и каждый
третий раз страницу Security & Devices (`store.steampowered.com/account/authorizeddevices`) для строк e-mail, телефона
и Steam Guard (читается из открытой вкладки `store.steampowered.com`; пока такой нет, эти строки ждут); ваши
отправленные трейды — собственными запросами фонового слежения за трейдами (его счётчики; его список отправленных —
когда эти счётчики меняются, и не чаще раза в 5 минут, пока какой-то ваш отправленный трейд ждёт; если слежение
за трейдами или его уведомление о принятых трейдах выключены, эти чтения списка делаются для этой проверки; для
предупреждения о таком трейде — одно чтение публичного профиля Steam его партнёра, а по признаку фишинга — и партнёра
отменённого трейда, чтобы предупреждение показало никнейм); ваш собственный инвентарь с сервера Steam, чтобы сравнить с тем,
что показывает страница инвентаря, — когда вы открываете свой инвентарь (по умолчанию не чаще раза в 6 часов; примерно
один запрос на игру и категорию предметов), а в промежутках только его общие количества из одной вкладки;
вашу собственную страницу отправленных трейдов (`steamcommunity.com/…/tradeoffers/sent/`, адрес, который вы открыли), когда
вы её открываете или окно отправленного вами трейда, — не чаще одного запроса в минуту из одной вкладки, ответ
используется 5 минут, — только чтобы
сравнить с тем, что показывает страница (трейд, который что-то в вашем браузере скрывает); вашу
собственную страницу входящих трейдов (`steamcommunity.com/…/tradeoffers/`) так же, когда вы открываете её или окно
одного из ваших трейдов, — только чтобы сравнить предметы, которые показывает каждый трейд, с собственной записью Steam о
нём (дорисованные или скрытые предметы); перед тем как автопринятие примет подарок, — собственную страницу
этого трейда (`steamcommunity.com/tradeoffer/<id>/`), один раз за попытку, только чтобы по собственной записи Steam об
этом трейде убедиться, что вы в нём ничего не отдаёте. Друзья и диалоги веб-чата читаются на самой странице чата, без запросов к серверам Steam — только аватары
похожих пар загружаются с серверов изображений Steam (avatars.fastly.steamstatic.com или собственный хост аватаров страницы чата), как их загружает и сама страница, без
cookie и реферера. Фоновая часть обращается к публичному API магазина
Steam (`store.steampowered.com/api/appdetails`, `/api/packagedetails`) за ценами и изображениями игр и пакетов без
ваших cookie, а только для проверки инвентаря читает ваш собственный инвентарь (`steamcommunity.com/inventory/…`,
ничего другого) с вашими cookie Steam, чтобы ни один скрипт страницы не видел и не менял ответа: cookie добавляет сам
браузер; фоновая часть их не читает и не хранит, не следует переадресации и не отправляет их ни на какой другой адрес.
Фоновая часть расширения так же читает и ваши страницы отправленных и входящих трейдов на
steamcommunity.com, а перед тем как автопринятие примет подарок, — собственную страницу этого трейда
`steamcommunity.com/tradeoffer/<id>/`, один раз за попытку (только эти адреса), только чтобы сравнить их с
тем, что показывает страница; из собственной страницы трейда страница получает только запись Steam об этом трейде
(номера его предметов, идентификатор аккаунта партнёра (SteamID64), номер трейда и дни задержки трейда, которые называет
страница: то, что страница уже показывает), никогда саму страницу; для подарка, который принимает автопринятие, это одно
чтение заменяет и собственное чтение страницы этого трейда; ничего не сохраняется.
Для страницы steamcommunity.com, которая пришла без своего веб-токена, фоновая часть так же читает и запрос токена
магазина (`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, только этот адрес, не чаще раза в 10 минут на
странице) с вашими cookie магазина (без переадресации, ни на какой другой адрес) и даёт только токен контент-скрипту
Smart Trader в этой странице, никогда собственным скриптам страницы (раздел 3); ничего не сохраняется.
Стоимость инвентаря рядом с балансом кошелька читает ваши собственные инвентари (TF2, CS2,
Dota 2, Steam; Rust, если ваш источник цен его оценивает) из Steam собственными запросами страницы, из одной вкладки,
по клику на Σ или, когда выбрано «Автоматически», сама каждые 30 минут, никогда во время приёма или отправки трейда.
Изображения предметов загружаются с серверов изображений Steam. Пока используется валюта, отличная от
доллара США (вашего кошелька или выбранная в «Показывать цены в валюте»), собственный курс Steam читается с Торговой
площадки сообщества: книга заявок одного эталонного предмета (ключа TF2, иначе мешка самоцветов, иначе кейса CS2) в
долларах США и в каждой такой валюте (`steamcommunity.com/market/itemordershistogram`, с вашей сессией Steam, как её
запрашивает страница предмета на рынке), в фоне примерно раз в сутки на весь браузер, после неудачи — не больше
нескольких раз в сутки (ожидание удваивается до суток), а страница эталонного предмета на рынке — только когда его
известный идентификатор не имеет книги заявок; до тех пор их заменяют ежедневные курсы marketdb.info (раздел 5).
Книга заявок предмета в другой валюте, чем валюта кошелька, — ещё один запрос к
собственной книге заявок Steam в этой валюте, когда вы её выбираете. Количество предметов в шапке Steam (по умолчанию
ключи, билеты и мешки самоцветов) читается из вашего собственного инвентаря (конечная точка инвентаря Steam, с вашей
сессией Steam) не чаще раза в 15 минут одной вкладкой и когда вы открываете страницу инвентаря, а также ещё
один раз примерно через 20 секунд после трейда, который видит Smart Trader (несколько трейдов подряд — одно чтение;
для трейда, принятого в другом месте, — один список ваших входящих трейдов и один запрос на трейд за его предметами,
не больше трёх). Перед продажей, быстрой продажей или перевыставлением инструменты продажи считают ваши
собственные лоты в «Моих лотах» (`steamcommunity.com/market/mylistings`, с вашей сессией Steam, один запрос на 100
лотов; подсчёт действует час), чтобы ни один лот не превысил лимит кошелька Steam; баланс вашего кошелька, средства
на удержании и лимиты Steam берутся с самой страницы (раздел 2) или из запроса Steam о кошельке, названного далее.
Запрос Steam о кошельке (`GET steamcommunity.com/market/userbillinginfo`, с вашей сессией Steam; чтение, которое ничего
не меняет в вашем аккаунте): новые страницы рынка Steam не содержат данных кошелька, а данные страницы инвентаря так же
стары, как сама страница, поэтому Smart Trader запрашивает их у Steam там, где они нужны. Из ответа он читает только
часть о кошельке (`wallet_info`): валюту вашего кошелька, комиссию Steam, обычную комиссию игры, минимум рынка и шаг
цены (с собственным минимумом и базой комиссии, которые только проверяются) и, для лимита кошелька Steam, баланс вашего
кошелька, средства на удержании и два лимита Steam. Его делают: в начале массовой продажи, быстрой продажи и продажи
нескольких копий из диалога продажи Steam, по кнопке «Продолжить» продажи, приостановленной из-за лимита кошелька, и
когда Steam отклоняет лот продажи или запуска «Моих лотов» (чтобы выяснить, в лимите ли кошелька причина; раз за запуск
в «Моих лотах»); в «Моих лотах», когда открывается окно просмотра перевыставления, перед запуском, который снимает лоты с рынка
и выставляет их снова или выставляет снова («Перевыставить выделенные», «Перевыставить завышенные», «Выставить снова»;
ещё раз, когда у страницы ещё нет идентификатора сессии), перед изменением цены, которое повышает цену, перед запуском,
который меняет цены или перевыставляет, когда на сохранённые константы комиссии нельзя положиться (их нет, они для
другой валюты, старше 30 дней или не воспроизводят собственных чисел комиссии Steam для лота; раз за просмотр страницы),
и когда вы нажимаете «Изменить цену…» на лоте или «Изменить цену ×N…» на стаке лотов, а для валюты вашего кошелька констант комиссии не сохранено. По одному запросу, в
очереди чтений рынка; ответ моложе минуты используется снова там, где новый не обязателен. Из него сохраняются только
константы комиссии (раздел 2). Баланс вашего кошелька, средства на удержании и лимиты Steam остаются в памяти этой
страницы, пока страница не закрыта: они никогда не сохраняются, не пишутся в диагностический журнал и никуда не
отправляются. Вкладки игр в настройках показывают
собственные значки игр, загруженные с серверов изображений Steam только на страницах Steam, по адресам, которые дают
данные собственных страниц Steam. Когда включено «Проверять, не самые ли дешёвые мои лоты того же предмета»,
массовая продажа перед расчётом цен читает тот же список ваших собственных лотов (не больше 20 запросов и только тогда,
когда у вас до 2 000 лотов; полное чтение за последние 10 минут на той же странице используется снова). Пока включено автопринятие, оно ищет новые
трейды через Web API Steam с собственным веб-токеном страницы (`api.steampowered.com/IEconService/GetTradeOffersSummary`,
несколько сотен байтов, а когда есть что-то новое, `GetTradeOffers` для ваших активных полученных трейдов без описаний
предметов) и читает страницу входящих трейдов только тогда, когда такого ответа нет. Отметки «в трейде» (по умолчанию
включены) читают ваши активные отправленные и полученные трейды через тот же Web API с собственным веб-токеном
страницы (`GetTradeOffers`, только активные трейды, с идентификаторами ваших собственных предметов в них и без
описаний предметов): в окне трейда, когда оно открывается, и каждые 2 минуты, пока оно открыто и видно, а на странице
вашего инвентаря один раз за открытие страницы, совсем нет, пока сохранён список моложе 90 секунд, 5 минут после
чтения, которое ничего не дало, и пока Steam просит Smart Trader подождать; никогда в чужом инвентаре. Когда Steam отвечает на принятие
трейда на 300 предметов и больше собственным тайм-аутом, Steam спрашивают об этом трейде один раз, в нужное ему время;
на странице ошибки Steam по адресу трейдов ваши активные отправленные трейды читаются один раз, чтобы найти такой
большой трейд, который ещё обрабатывается. «Объединить разбитые стаки» (для игр, чьи предметы Steam показывает
несколькими стаками одного вида, не инвентари Steam, TF2, CS2 и Dota 2) меняет ваш аккаунт и отправляется только после
подсчёта и вашего подтверждения: на каждую копию один запрос к Inventory Service Steam
(`POST api.steampowered.com/IInventoryService/CombineItemStacks`, с веб-токеном страницы, без cookies), с игрой,
идентификаторами двух предметов, количеством и вашим SteamID64; ничего не продаётся и не передаётся. На странице
предмета рынка Steam панель Smart Trader читает страницы лотов, которые вы открываете, после первых, присланных Steam
со страницей (`steamcommunity.com/market/actions?q=QueryListingsForItem`, тот же запрос, который делает собственный
список Steam, когда вы его прокручиваете), а «Снять отмеченные лоты» снимает отмеченные вами лоты по одному после
вашего подтверждения. Когда лотов больше 2 000, «Мои лоты» загружают только страницу, которую показывает Steam, пока
вы не нажмёте «Загрузить все лоты». Собственные списки Smart Trader на страницах рынка Steam (классические страницы Steam убрал) читают те же данные, что и собственные страницы Steam там, с вашей сессией Steam, по одному запросу в темпе рынка и ничего, пока список ждёт в фоновой вкладке: ваши лоты (активные, ожидающие подтверждения и удерживаемые) из собственных данных страницы, из списка Steam `steamcommunity.com/market/mylistings` (по 100 за запрос) или собственным запросом Steam `steamcommunity.com/market/actions?q=QueryMyListings`; вашу историю рынка, когда вы её открываете, из `steamcommunity.com/market/myhistory` или запросом `QueryMyHistory`; и поиск рынка (`steamcommunity.com/market/actions?q=Search`, до 100 предметов за запрос в валюте вашего кошелька) для популярных предметов «Классического рынка» (один запрос на игру, хранится 10 минут) и, для всех игр, кроме Counter-Strike 2, для цен многих предметов сразу, нужных странице (с промежутком не меньше 2 секунд, учитываются вместе с другими автоматическими запросами цен; «Цены многих предметов сразу из поиска Рынка Steam» выключает это). Список ваших ордеров на покупку от Smart Trader читает их, когда вы его открываете, собственным запросом Steam `steamcommunity.com/market/actions?q=QueryMyBuyOrders` (или из списка Steam `steamcommunity.com/market/mylistings`, где они тоже есть), а страница предмета называет ваш ордер на этот предмет из собственных данных страницы; «Отменить выделенные» и «Отменить все» там, пока включено «Отменять ордера на покупку кнопками Smart Trader», отправляют в Steam один запрос на ордер (`steamcommunity.com/market/cancelbuyorder`), по одному после вашего нажатия. Smart Trader никогда не создаёт ордеров на покупку. Smart Trader никогда не подтверждает лот и никогда не читает и не хранит данные вашего мобильного аутентификатора: «Подтверждения рынка» только показывают лоты, которые ждут вашего подтверждения в мобильном приложении Steam. Кнопки Smart Trader, которые снимают ваши лоты («Мои лоты», страница предмета) или отменяют те, что ждут вашего подтверждения («Подтверждения рынка»; в инвентаре лоты продажи и «Отменить» быстрой продажи), отправляют в Steam один запрос на лот, такой, как отправляют собственные страницы Steam (`POST steamcommunity.com/market/actions` с `CancelSellListing` и номером лота или более старый запрос Steam `steamcommunity.com/market/removelisting/<номер>`), с вашей сессией Steam, по одному в темпе рынка и только после вашего нажатия; одно такое действие в браузере одновременно. Отмена сначала ещё раз читает ожидающие лоты и счётчики Steam, а пока идёт, читает счётчики каждые 30 секунд. Пока ваша собственная страница инвентаря показывает предметы, чьи лоты ждут вашего подтверждения, эта страница сама ещё раз читает список ваших лотов в Steam (`steamcommunity.com/market/mylistings`, один запрос на 100, с вашей сессией Steam), когда он мог измениться: когда вы возвращаетесь во вкладку и когда другая вкладка Smart Trader изменила ваши лоты; не чаще раза в 30 секунд, никогда в фоновой вкладке и никогда, пока идёт снятие, отмена или продажа, только чтобы узнать, какие из этих лотов отменены или подтверждены.

### 5. Дополнительные сервисы
Все дополнительные сторонние сервисы и сайты — под одним флажком: «Использовать дополнительные сторонние сервисы и сайты» на странице, показанной перед началом работы Smart Trader, и «Разрешить дополнительные сервисы и сайты» в параметрах расширения (тот же флажок).
Под ним: источники цен marketdb.info, pricempire и публичные файлы цен маркетплейсов (Market.CSGO и его сайты TF2, Dota 2 и Rust, Waxpeer, LOOT.FARM, Lis-Skins), Telegram-канал KEYS.LAND и картинки Unusual-эффектов TF2 с itempedia.tf, которые не получают ничего о вас или ваших предметах; четыре сайта репутации (backpack.tf, SteamTrades, CSGO-Rep и SteamLadder), которые получают публичный SteamID64 партнёра по обмену, которого вы просматриваете; и steamapis.com, который получает ваш собственный ключ и SteamID64 каждого инвентаря, загруженного через него.
При первом запуске флажок пустой, и «Согласен с Лицензионным соглашением и уведомлением о данных» тогда принимает только соглашение и уведомление о данных: у браузера ничего не запрашивается, и ни один из этих сервисов не работает. С отмеченным флажком та же кнопка также одним запросом просит браузер разрешить все их сайты, и флажок считается отмеченным, только когда браузер держит каждый из них; если вы отклоните этот запрос, ваше согласие всё равно будет записано, а эти сервисы останутся выключенными, пока вы не отметите флажок в параметрах. Когда страница спрашивает снова после обновления, флажок отмечен так, как вы его оставили, пока браузер ещё разрешает каждый из этих сайтов или когда браузер не может этого сказать (тогда «Согласен» с флажком, оставленным как есть, сохраняет ваши сервисы такими, какими они были: ничего не запрашивается, не выключается и не возвращается); когда какой-то из этих сайтов уже не разрешён, флажок пустой, а строка под ним говорит, что раньше вы его отметили, — отметьте его снова, и та же кнопка попросит браузер разрешить их.
Если его снять — на той странице, когда она спрашивает снова, или в параметрах, — выключаются все они, а доступ к их сайтам возвращается браузеру; забрать разрешение сайта можно также в собственных настройках доступа к сайтам для расширения в браузере или кнопкой «Удалить все данные Smart Trader».
Пока флажок не отмечен, цены берутся только с Рынка Steam и через сервер цен keys.land, наш собственный сервер (цены KEYS.LAND на ключи, билеты и самоцветы, списки цен CS2, которые он собирает с cs2.sh, и цена ключа TF2 в рафинированном металле, каждое так, как говорит строка этого сервера ниже; сервер цен keys.land разрешён с самого начала и имеет собственный переключатель в параметрах), без картинок Unusual-эффектов, без файлов цен маркетплейсов, без резерва KEYS.LAND и без репутации партнёров с этих сайтов; настройки Smart Trader на Steam показывают красную табличку с кнопкой к параметрам, а его кнопка в шапке Steam мигает красным.
Настройки Smart Trader по умолчанию используют цены marketdb.info и файл цен Waxpeer (заводской Пресет 1), резерв KEYS.LAND из Telegram (когда сервер keys.land не отвечает), картинки Unusual-эффектов TF2 с itempedia.tf и сайты репутации, поэтому отмеченный флажок сразу их запускает: репутация партнёров с backpack.tf (с его инструментами на страницах backpack.tf), SteamTrades (с вашими cookie steamtrades.com) и CSGO-Rep.
К pricempire обращаются, только когда вы введёте собственный API-ключ, к файлам цен других маркетплейсов — только когда вы их выберете.
steamapis.com по умолчанию не используется: только когда вы выберете его источником больших инвентарей в настройках и сохраните собственный ключ на странице параметров.
Списки на той странице называют каждый с его сайтами, тем, что он получает, и тем, когда к нему обращаются.
К каждому всё равно обращаются, только пока его использует его собственная настройка Smart Trader: к источнику цен — только пока он выбран источником цен в настройках (к marketdb.info — также когда выбран маркетплейс: его курсы валют переводят цены в долларах США, а его
списки цен оценивают предметы, которые маркетплейс не оценивает, когда для «Предметы, которые маркетплейс не оценивает»
выбрано «marketdb.info после комиссии Steam и комиссии вывода»). marketdb.info — источник цен Smart Trader по умолчанию: пока не отмечен флажок (и браузер не разрешит его сайт), Smart Trader берёт цены с сервера цен keys.land и с Рынка Steam. Smart Trader может брать цены из нескольких
источников сразу, по порядку (пресеты цен, по умолчанию включены): тогда к источнику обращаются, только пока он есть в
активном пресете и до него доходит предмет — у источника выше нет цены этого предмета (заводской Пресет 1 — KEYS.LAND →
marketdb.info → Рынок Steam (cs2.sh) → Маркетплейсы (cs2.sh) → Waxpeer → Рынок Steam: файл цен Waxpeer только для предметов CS2, Dota 2 и Rust, которые не оценил ни один источник перед ним,
перед Рынком Steam, и только пока отмечен флажок). Окно трейда также заранее загружает списки цен
marketdb.info других игр, которые есть в инвентаре любой стороны (настройка «marketdb.info: загружать списки»; в
свободное время, сначала открытые вкладки): тот же запрос, что и выше, только id игры и временное окно. Они
ничего не получают о вас или ваших предметах: только игру, временное окно или маркетплейс целого списка цен, а
pricempire — ещё и ваш собственный API-ключ. pricempire работает только с вашим собственным ключом вашего аккаунта
pricempire: вы задаёте его на странице параметров расширения (ключ, найденный в настройках Smart
Trader, один раз переносится туда), он хранится в собственной базе данных расширения на этом компьютере отдельно от
настроек, и фоновая часть расширения отправляет его только на `api.pricempire.com` как заголовок `Authorization` его
запросов, никогда в адресе и никогда на другой хост; он никогда не передаётся веб-страницам, в том числе страницам
Steam, и не записывается в диагностический журнал. Сервер цен keys.land разрешён с самого начала (его хост устанавливается вместе с
расширением), и Smart Trader обращается к нему только тогда, когда эти цены включены в настройках Smart Trader
(KEYS.LAND → «Использовать цены KEYS.LAND», включено с самого начала; переключатель цен KEYS.LAND их
выключает; это единственный переключатель этих цен с любым источником цен, в том числе маркетплейсом), а за другими списками своей строки ниже так, как говорит та строка; он ничего о вас не получает.
Telegram-канал KEYS.LAND — резерв этих цен: он под одним флажком, а Smart Trader читает его одну публичную страницу только
тогда, когда сервер цен keys.land не ответил, а «Использовать цены KEYS.LAND» и
собственная настройка (KEYS.LAND → «Когда keys.land недоступен, брать его цены из его публичного Telegram-канала»)
включены, — не чаще раза в 30 минут (раз в минуту, пока цен KEYS.LAND нет совсем) для всех ваших вкладок вместе; Telegram ничего о вас не получает. Снять флажок можно в параметрах в любой момент (все они останавливаются), разрешение отдельного сайта можно забрать в собственных настройках доступа к сайтам для расширения в браузере, а каждый отдельно выключается его собственной настройкой в Smart Trader. Ни один из них не получает от расширения cookie, кроме SteamTrades: запрос к SteamTrades несёт ваши собственные
cookie steamtrades.com, поэтому сайт отвечает так же, как в вашей вкладке (это нужно, чтобы пройти его проверку на
ботов); это происходит только когда SteamTrades включён, только в этом одном запросе, а токены форм его страницы
удаляются из ответа, прежде чем Smart Trader его читает. Каждый из
них, как и любой сайт, видит ваш IP-адрес, название и версию браузера (User-Agent) и время запроса.

steamapis.com — под тем же флажком, и по умолчанию он не используется: он работает только с
вашим собственным API-ключом steamapis.com, который вы задаёте на странице параметров расширения, и только после того,
как вы выберете его источником больших инвентарей в настройках Smart Trader (по умолчанию выключено). Smart Trader никогда не просит API-ключ
на сайте, в чате или в обмене. Ключ хранится в хранилище расширения на этом компьютере, никогда не передаётся страницам
Steam, а фоновая часть расширения отправляет его только на `api.steamapis.com` как заголовок `x-api-key` его запросов,
никогда в адресе и никогда на другой хост. Smart Trader обращается к steamapis.com только тогда, когда вы запускаете
загрузку инвентаря, слишком большого для собственного лимита Steam («загрузить остальное» стаков или наборов карточек,
«Загрузить всё» списка цен, массовое действие, «Продолжить загрузку» панели), никогда сам; перед первым запросом он
говорит о стоимости, а перед тем, как через него пойдёт чужой инвентарь, один раз спрашивает вас об этом профиле
(настройка может разрешить только ваш собственный или любой профиль). steamapis.com — независимый платный сервис
(Datagrab OÜ, Эстония); по собственной политике он хранит журналы запросов с вашим IP-адресом и SteamID, которые вы
просматриваете (в том числе чужими), до 2 лет.

| Сервис | Что отправляется | Когда |
| --- | --- | --- |
| Сервер цен keys.land (хост, указанный в разрешениях расширения) | только то, какая цена нужна: `GET …/kl/v1/market/series?item=key` (или `ticket`, `gems`) `&range=24h`. Ничего о вас или вашей учётной записи. Списки цен CS2, которые наш сервер собирает с cs2.sh (Рынок Steam и пять маркетплейсов: BUFF, Youpin, CSFloat, Skinport, C5Game): `GET …/v1/cs2sh/latest?sources=<источники>` отправляет только набор источников; ничего о вас или ваших предметах, никогда название предмета. Раз в сутки также идентификаторы предметов CS2 на маркетплейсах для ссылок в карточке предмета (`GET …/v1/cs2sh/ids`, без параметров): ничего о вас. После каждого чтения списка также состояние сервера (`GET …/v1/cs2sh/health`, без параметров: работает, с перебоями или не работает, время списка, число предметов в нём и следующий сбор; хранится вместе со списком): ничего о вас. Списки цен marketdb.info так, как их хранит наш сервер (взятые с marketdb.info с разрешения его автора): `GET …/v1/mdb/prices?game=<идентификатор игры>&hours=<24, 168 или 720>&stat=<median, last или avg>` отправляет только игру, временное окно и статистику; ничего о вас или ваших предметах, никогда название предмета. Цена ключа Team Fortress 2 в рафинированном металле, которую наш сервер собирает с backpack.tf раз в час с нашего собственного аккаунта (живой курс торговых ботов backpack.tf и цена сообщества backpack.tf): `GET …/v1/tf2/rates` (без параметров). Ничего о вас или ваших предметах; ключ и токен для backpack.tf есть только на нашем сервере, никогда в расширении. Пока включено Репутация → «steamrep.com» (по умолчанию включено), последний список заблокированных профилей SteamRep (steamrep.com закрыт; его список 2024 года, около 120 КБ): `GET …/v1/steamrep/banned`, без параметров, обычно не чаще раза в сутки (с меткой уже сохранённого списка, чтобы неизменённый список не отправлялся снова): ничего о вас или профилях, которые вы просматриваете; профиль проверяется по списку на вашем компьютере, его SteamID никуда не отправляется. Пока включено «Защита от фишинга и скама» → «Предупреждать перед переходом по внешним ссылкам на сайты из списков фишинга, мошенничества или азартных игр и на адреса, похожие на адреса Steam» (по умолчанию выключено; только расширение браузера), список сайтов, которые публичные списки называют фишинговыми, мошенническими или сайтами азартных игр (`GET …/v1/links/latest`, без параметров, около 4 МБ; с меткой уже сохранённого списка, чтобы неизменённый список не отправлялся снова): ничего о вас, вашей учётной записи или ссылках, которые вы открываете; наш сервер видит только, что ваш IP-адрес загрузил список. Ссылки, которые вы открываете, проверяются на вашем компьютере: их адреса никуда не отправляются. Каждый ответ нашего сервера несёт цифровую подпись, которую расширение проверяет по встроенным в него открытым ключам; ответ без действительной подписи отклоняется и не используется. | когда показываются цены ключей TF2, билетов или самоцветов (не чаще раза в минуту) — только когда цены KEYS.LAND включены в настройках Smart Trader (включено с самого начала; переключатель цен KEYS.LAND их выключает; с любым источником цен, в том числе маркетплейсом); список цен CS2: один список, по умолчанию хранится 60 минут, когда предмету CS2 нужна цена от члена cs2.sh вашего активного пресета («Рынок Steam (cs2.sh)», «Маркетплейсы (cs2.sh)») или включены цены на маркетплейсах вкладки CS2 и страница показывает предметы CS2; файл идентификаторов раз в сутки при том же условии (хранится 24 часа); списки marketdb.info сначала с нашего сервера, когда строка marketdb.info ниже запросила бы marketdb.info, и только пока сам marketdb.info разрешён (один флажок и разрешение браузера на его сайт); когда наш сервер не может дать более нового списка, сам marketdb.info, как говорит та строка; цена ключа в реф: не чаще раза в час, только пока цены TF2 показываются как ключи + реф или в окне трейда открыта карточка «Заплатить ровно», и включена настройка TF2 → «Цена ключа в реф с нашего сервера» (включена по умолчанию); список ссылок не чаще раза в сутки, пока список сохранён (раз в час, пока его ещё нет), только пока включён этот переключатель; хранится в собственном хранилище расширения, пока его не заменит более новый, или до «Удалить все данные Smart Trader»; сам сервер разрешён с самого начала, в параметрах его можно выключить |
| Telegram (`t.me`), канал KEYS.LAND | только запрос публичной страницы канала: `GET https://t.me/s/keysland`. Ничего о вас или ваших предметах, без cookie. Со страницы берутся только цены ключей, билетов и самоцветов его последнего пригодного поста с ценами (более раннего на странице, когда более новые не удалось прочитать или их цены далеки от последних известных) и время поста. | только когда отмечен флажок дополнительных сторонних сервисов и сайтов и браузер разрешает `t.me`, цены KEYS.LAND и настройка Telegram включены, а сервер цен keys.land не ответил; не чаще раза в 30 минут (раз в минуту, пока цен KEYS.LAND нет совсем) |
| backpack.tf (`backpack.tf`) | публичный SteamID64 профиля или партнёра по обмену, которого вы просматриваете: `GET https://backpack.tf/api/IGetUsers/v3?steamid=<SteamID64>` | когда вы открываете профиль, предложение обмена или историю обменов |
| SteamTrades (`www.steamtrades.com`) | тот же SteamID64: `GET https://www.steamtrades.com/user/<SteamID64>`, с вашими собственными cookie steamtrades.com (нужно, чтобы пройти его проверку на ботов) | так же |
| CSGO-Rep (`api.csgo-rep.com`) | тот же SteamID64: `POST https://api.csgo-rep.com` с `{"id": <число>, "query": {"steam_id": "<SteamID64>"}}`; время от времени `GET https://api.csgo-rep.com/config` (ничего о вас) | так же |
| SteamLadder (`steamladder.com`) | тот же SteamID64, в адресе страницы репутации профиля: `GET https://steamladder.com/profile/<SteamID64>/rep/` (без cookie, без ключа) | когда вы открываете профиль или трейд-оффер, только пока в Настройках → Профили и репутация включена «Репутация SteamLadder» (по умолчанию включено) |
| marketdb.info (`marketdb.info`) | только идентификатор игры и временное окно целого списка цен: `GET https://marketdb.info/api/v1/prices?game=<идентификатор игры>&hours=<24, 168 или 720>`; раз в день курсы валют: `GET https://marketdb.info/api/v1/exchange-rates` (замена, пока не прочитан собственный курс Steam, раздел 4). Ничего о вас или ваших предметах, никогда названия предмета. | когда показываются цены игры, а сохранённый список старше нескольких часов — только когда сервис включён и источником цен выбран marketdb.info или маркетплейс (его курсы валют, а его списки цен — когда «marketdb.info после комиссии Steam и комиссии вывода» оценивает предметы, которые маркетплейс не оценивает); с пресетами цен: пока он есть в активном пресете и до него доходит предмет; его курсы валют — также пока в активном пресете есть маркетплейс (цены маркетплейса в валюте вашего кошелька) |
| pricempire (`api.pricempire.com`) | идентификатор игры, маркетплейс и ваш собственный API-ключ: `GET https://api.pricempire.com/v4/trader/items/prices?app_id=<идентификатор игры>&sources=<маркетплейс>&currency=USD` (с подпиской `/v4/paid/…`) с заголовком `Authorization: Bearer <ваш ключ>`; время от времени `GET https://api.pricempire.com/v4/free/status` (или `/limits`, `/currencies`) с тем же заголовком. Больше ничего о вас или ваших предметах. | когда показываются цены CS2, а сохранённый список старше времени обновления — только когда pricempire выбран источником цен и сервис включён; с пресетами цен: пока маркетплейс активного пресета оценивается через pricempire и до него доходит предмет |
| файлы цен маркетплейсов (`market.csgo.com`, `tf2.tm`, `market.dota2.net`, `rust.tm`, `api.waxpeer.com`, `loot.farm`, `lis-skins.com`) | только запрос публичного файла цен игры, например `GET https://market.csgo.com/api/v2/prices/USD.json`, `GET https://api.waxpeer.com/v1/prices?game=csgo&minified=1`, `GET https://loot.farm/fullprice.json`, `GET https://lis-skins.com/market_export_json/csgo.json`. Ничего о вас или ваших предметах, без ключа. | когда показываются цены игры, а сохранённый список старше двух часов — только с маркетплейса, выбранного источником цен, и только когда сервис включён; с пресетами цен: только с маркетплейса активного пресета, пока до него доходит предмет |
| steamapis.com (`api.steamapis.com`) | SteamID64, игра и контекст инвентаря, который вы загружаете, и где начинается его следующая страница: `GET https://api.steamapis.com/v2/steam/users/<SteamID64>/inventory/<игра>/<контекст>?count=2000&start_assetid=<id>` с заголовком `x-api-key: <ваш ключ>`. Больше ничего о вас или ваших предметах. | только когда отмечен флажок дополнительных сторонних сервисов и сайтов, а steamapis.com выбран источником в настройках Smart Trader (по умолчанию выключено), когда вы запускаете загрузку (стаки, наборы карточек, «Загрузить всё» списка цен, массовое действие, «Продолжить загрузку» панели, «Загрузить всё» рядом со списком «Сортировка») инвентаря, слишком большого для собственного лимита Steam; чужой инвентарь — только после вашего подтверждения для этого профиля (или всегда, если вы так выбрали в настройках); не больше вашего дневного числа запросов |
| ваш собственный Telegram-бот (`api.telegram.org`) | тексты выбранных вами уведомлений (никнеймы партнёров и, в предупреждениях безопасности, их SteamID64 — ни то, ни другое, пока имена размыты для стримов, — название и место устройства новой сессии, ваш собственный никнейм, ваши предметы и суммы): `POST https://api.telegram.org/bot<ваш токен>/sendMessage` с `{"chat_id": <ваш чат>, "text": "…", "disable_web_page_preview": true}` (обычный текст, без cookie); на «Найти чат» — `POST …/getUpdates` (последние сообщения вашего бота, читаются один раз; сохраняется только номер чата, его имя показывается один раз); на «Отправить тестовое сообщение» — `POST …/getMe` и одно сообщение | только когда переключатель карточки Telegram на странице параметров включён и браузер разрешает `api.telegram.org` (не под одним флажком), «Отправлять отмеченные ниже уведомления моему Telegram-боту» и его флажок согласия включены в настройках Smart Trader, а вид уведомления отмечен; не чаще одного сообщения в секунду с каждой открытой вкладки Steam (в расширении всего не больше 20 в минуту); «Найти чат» и тест — только по вашему нажатию |
| AI-помощник, с вашим собственным ключом Claude API (`api.anthropic.com`) | текст, набранный вами в окне помощника (сообщение, в котором Smart Trader распознаёт токен или ключ API, не отправляется; токен трейд-ссылки скрывается), разговор до этого или итог его старшей части, а также собственные инструкции Smart Trader с описаниями его настроек (одинаковые для всех, ничего о вас); когда вопрос этого требует, ответы инструментов чтения помощника, которые Smart Trader составляет из того, что уже есть на открытой вами странице: вид открытой страницы и показанная на ней игра, вошли ли вы, какие кнопки массовых действий включены, состояние массового запуска и приостановлены ли автоматические цены рынка; количества (предметы вашего собственного инвентаря по видам, сколько из них можно продать на рынке, защищено от продажи или ждёт вашего подтверждения, а также выделенных, ваших лотов и вашего последнего массового запуска), стоимость инвентаря по вашему поставщику цен, не более 30 рыночных названий ваших предметов (собственные названия предметов в Steam, никогда не бирка с именем или описание) и значения настроек Smart Trader (никогда ключ, токен или согласие); когда вы попросили изменить настройки или подготовить продажу, ваш выбор в окне Smart Trader: применено или отменено, ключи этих настроек, количество предметов к выставлению и пропущенных по причинам (никогда цена или сумма), или почему ничего не предложено (ключ отклонённого изменения и причина с типом, пределами или вариантами настройки, выключенный переключатель с его ключом и названием, сколько из названных предметов не найдено, продажа, которая ещё оценивается или ждёт вас): `POST https://api.anthropic.com/v1/messages` с заголовками `Authorization: Bearer <ваш ключ>`, `anthropic-version` и `anthropic-dangerous-direct-browser-access` (без cookie); «Проверить ключ» на странице параметров: `GET https://api.anthropic.com/v1/models` (токены не списываются). Никогда ваш SteamID, никнеймы, сессию или токены, баланс кошелька, ключи других сервисов или что-либо о ваших трейд-партнёрах, если вы не наберёте этого сами | только когда вы отправляете сообщение в окне помощника (тогда же делается и итог длинного разговора) или нажимаете «Проверить ключ», пока включён переключатель карточки AI-помощника на странице параметров и браузер разрешает `api.anthropic.com` (не под одним флажком) и в настройках Smart Trader (AI-агент) включён «AI-агент»; не более 20 запросов в минуту и в пределах заданного вами дневного лимита |

Результаты хранятся на вашем компьютере несколько часов (раздел 2); списки источников цен — только как названия
предметов с ценами и количествами. Сервер цен keys.land держит автор Smart Trader;
он только пересылает публичные данные о ценах с KEYS.LAND — независимого сервиса, данные которого используются с
разрешения его владельца; он также передаёт списки цен CS2, которые наш собственный сервер собирает с cs2.sh (независимый сервис цен, данные которого используются по его условиям; ключ к нему есть только на нашем сервере, никогда в расширении), а расширение отправляет ему только набор нужных источников, ничего о вас или ваших предметах. Он также передаёт списки цен marketdb.info, которые используются с разрешения его автора: наш сервер берёт их с marketdb.info (без ключа, ничего о вас), хранит последнюю хорошую копию каждого и отдаёт с атрибуцией «marketdb.info»; а также список сайтов для «Защита от фишинга и скама» → «Внешние ссылки», который наш сервер составляет из публичных списков фишинговых, мошеннических сайтов и сайтов азартных игр (настройки называют каждый источник с его лицензией). Сам сервер недолго хранит только обычные журналы (запрошенный адрес и время) и ничего о вашем
аккаунте. backpack.tf, SteamTrades, CSGO-Rep, SteamLadder, marketdb.info, pricempire, steamapis.com, маркетплейсы и Telegram применяют собственные условия
и политики конфиденциальности, опубликованные на их сайтах.

Пока отмечен флажок дополнительных сервисов и браузер разрешает backpack.tf, расширение также добавляет свои
инструменты на открытые вами страницы backpack.tf (цены лотов в ссылках на обмен, стоимость рюкзака); иначе оно там
вовсе не работает. На этих страницах странице
передаются только ваши настройки, состояние подсказок и значения самих инструментов backpack.tf; ваши сохранённые
ссылки для обмена, партнёры, записи предложений, результаты проверки репутации, история покупок и диагностический
журнал — нет.
Наш сервер также читает backpack.tf с нашего собственного аккаунта, по условиям API backpack.tf, для цены ключа в реф из строки сервера цен выше; расширение никогда не использует этот аккаунт или его ключ. Запросы нашего сервера к backpack.tf несут только наше имя (User-Agent `SmartTraderPrices/1`), без контактного адреса и ничего о вас.

Картинки Unusual-эффектов (настройки Smart Trader → Предметы и инвентарь, по умолчанию включено): только пока
отмечен флажок дополнительных сторонних сервисов и сайтов (уведомление о данных называет itempedia.tf) и включена настройка, браузер загружает эти картинки с itempedia.tf
(`https://itempedia.tf/assets/particles/<номер эффекта>_94x94.png`). Как и любой сервер изображений, он видит ваш
IP-адрес, браузер, время, сайт Steam как источник перехода (referrer; по стандартному правилу браузера только его адрес,
например `https://steamcommunity.com/`, а не адрес страницы) и cookie, которые itempedia.tf сам записал в вашем
браузере; ничего о вас или вашем аккаунте Steam не отправляется. На странице Steam на другом языке Steam показывает название
эффекта переведённым и без номера: тогда Smart Trader один раз для каждого переведённого названия запрашивает у Steam
английское описание одного предмета, который его показывает (запрос описания предмета из раздела 4, на английском), и
хранит это название с номером эффекта среди описаний предметов на вашем компьютере (раздел 2).

3D-просмотр предметов CS2 (настройки Smart Trader → Предметы и инвентарь, по умолчанию включено): ничего не
отправляется, пока вы не нажмёте «3D View». Ваш клик открывает выбранный вами просмотрщик (по умолчанию
3dview.cs2inspects.com; csmarketcap.com или swap.gg — из меню ▾), в адресе которого только ссылка осмотра предмета — та же, что Steam
показывает за «Inspect in Game…». В расширении страница просмотрщика (3dview.cs2inspects.com) показывается в собственном
окне Smart Trader как встроенная страница с тем же адресом; другие просмотрщики открывают отдельное
окно или вкладку. Данные те же: только ссылка осмотра, без cookie (встроенная страница загружается без них), без
реферера. В первый раз Smart Trader сначала спрашивает (этот вопрос можно выключить). С 2026 года
эта ссылка кодирует сам предмет: тип, раскраску, сид паттерна, износ (флоат), наклейки и брелоки с их расположением и
износом, счётчик StatTrak™, текст именного ярлыка и идентификатор предмета, и в ней может быть номер аккаунта
владельца; более старая ссылка вместо этого содержит SteamID64 владельца (или идентификатор лота на рынке),
идентификатор предмета и контрольное число. Никаких cookie, сессии Steam, токена или трейд-ссылки с ней не уходит;
вкладка открывается без реферера. Просмотрщик видит ваш IP-адрес, браузер и время и может передать ссылку своим
собственным сервисам (например, своему 3D-рендереру); действуют его собственные условия и политика конфиденциальности. Панель «Подробности» расшифровывает ссылку на вашем компьютере и ничего не отправляет.

cs2.sh (вкладка CS2 → cs2.sh, по умолчанию включено) открывается только по вашему клику, как обычная ссылка: кнопка «проверить на cs2.sh» в инвентаре (своём или чужом, пока показан его инвентарь CS2) и в окне трейда (пока показана вкладка CS2 инвентаря партнёра) открывает страницу этого инвентаря на cs2.sh в новой вкладке с публичным SteamID64 аккаунта в адресе (вашим, владельца профиля или партнёра по трейду), но эта кнопка и её настройки не показаны до тех пор, пока у cs2.sh не появятся такие страницы инвентаря; «Открыть на cs2.sh» под «View in Community Market» в меню предмета открывает страницу предмета там, с рыночным названием предмета в адресе; ссылка «cs2.sh» в заголовке таблицы «Цены на маркетплейсах (cs2.sh)» на странице предмета CS2 на Рынке Steam (вкладка CS2 → «Цены на маркетплейсах (cs2.sh)», по умолчанию включено) открывает ту же страницу предмета там, с рыночным названием предмета (износ и StatTrak™ или Souvenir являются его частями) и, когда вы выбрали в таблице фазу Doppler, этой фазой в адресе, либо первую страницу cs2.sh, неизменный адрес, для названия, которое Smart Trader не может превратить в такой адрес. До клика ничего не отправляется; сам Smart Trader не делает ни одного запроса к cs2.sh (списки цен CS2 из раздела 5 приходят с нашего собственного сервера). Вкладка открывается без opener и реферера, без cookie, сессии Steam или токена; cs2.sh видит ваш IP-адрес, браузер и время, и действуют его собственные условия и политика конфиденциальности.

steamprice.com (вкладка Dota 2 → «Цены предметов Dota 2» → её переключатель steamprice.com, по умолчанию включено, выключено, пока Dota 2 выключена в «Общие» → «Игры») открывается только по вашему клику, как обычная ссылка: кнопка «проверить на steamprice.com» в инвентаре (своём или чужом, пока показан его инвентарь Dota 2) и в окне трейда (пока показана вкладка Dota 2 инвентаря партнёра) открывает страницу этого инвентаря на steamprice.com в новой вкладке (`https://steamprice.com/dota2/inventory/<SteamID64>`) с публичным SteamID64 аккаунта в адресе (вашим, владельца профиля или партнёра по трейду); ссылки «Legacy на steamprice.com», «Баг-предметы на steamprice.com» и «Kinetic на steamprice.com» предмета Dota 2 (в его карточке в инвентаре и в его меню в окне трейда и на страницах предложений) открывают страницу steamprice.com о таких предметах (`https://steamprice.com/dota2/legacy`, `/dota2/bugged-items` или `/dota2/kinetic`), неизменный адрес, в котором ничего о вас или предмете. До клика ничего не отправляется; сам Smart Trader не делает ни одного запроса к steamprice.com. Вкладка открывается без opener и реферера, без cookie Steam, сессии Steam или токена (steamprice.com получает только cookie, которые он сам установил в вашем браузере, если такие есть); steamprice.com видит ваш IP-адрес, браузер и время, и действуют его собственные условия и политика конфиденциальности. В том же разделе «Помечать, когда цена может быть выше (стиль, аура, Infused)» (по умолчанию выключено) добавляет для предмета с открытым стилем или аурой Greevil ссылки «Стили на marketdb.info» и «Ауры Greevil на marketdb.info», которые так же открывают публичные страницы marketdb.info об этих признаках (`https://marketdb.info/attrs/570?type=__styles__` или `?type=__greevil_aura__`): только по вашему клику, неизменный адрес без названия предмета и ничего о вас.

Партнёрские ссылки: меню «Купить наборы» калькулятора уровня («Калькулятор уровня» на вашей странице значков или «Level UP» в меню настроек) перечисляет сайты, продающие наборы карточек (steam.supply, duobot.com, steamlevelup.com, slvlup.com); ссылки на duobot.com, steamlevelup.com и slvlup.com — партнёрские, и Smart Trader может получить вознаграждение за покупку там; меню говорит об этом под списком. Это независимые сайты, не Steam. До клика ничего не отправляется: сайт открывается, только когда вы выберете его и нажмёте «Перейти на <сайт>» в появившемся предупреждении, в новой вкладке без opener и реферера, с партнёрским кодом Smart Trader в адресе и ничем о вас; сам Smart Trader не делает ни одного запроса к этим сайтам. Сайт видит ваш IP-адрес, браузер и время, и действуют его собственные условия и политика конфиденциальности.

Ваш собственный Telegram-бот по умолчанию выключен и не под флажком выше: у него собственный переключатель на странице параметров (карточка Telegram: его включение — ваше согласие, об этом сказано рядом, и браузер в этом же нажатии просит разрешить `api.telegram.org`), а в настройках Smart Trader (Уведомления → Telegram-бот) — переключатель «Отправлять отмеченные ниже уведомления моему Telegram-боту» с собственным флажком согласия. Новый получатель: **Telegram** (Telegram FZ-LLC, Дубай; <https://telegram.org/privacy>), через **вашего собственного** бота, созданного вами через BotFather от Telegram (<https://t.me/Botfather>), и его токен, который вы вводите на странице параметров. Отправляется: тексты уведомлений Smart Trader, отмеченных вами там, — в них могут быть ваши трейд-партнёры (их никнеймы Steam, если имена не размыты для стримов), ваши предметы и суммы, подробности предупреждений безопасности — а в предупреждении безопасности SteamID64 партнёров, о которых оно, название устройства новой сессии и место, а в заголовках ваш собственный никнейм Steam (SteamID64 и никнеймы — только пока имена не размыты для стримов; название и место устройства — всегда) — вместе с токеном (в адресе) и номером вашего чата, только пока включены переключатель карточки, эта настройка, её флажок согласия и вид уведомления; не чаще одного сообщения в секунду с каждой открытой вкладки Steam (в расширении всего не больше 20 в минуту), уведомления за минуту (настройка «Собирать уведомления») — одним сообщением, ничего в заданные вами тихие часы, кроме предупреждений безопасности (и «Steam завершил сессию в этом браузере»), пока включено «Отправлять предупреждения безопасности в тихие часы» (по умолчанию включено; когда оно выключено, они тоже ждут конца тихих часов). «Найти чат» один раз читает последние сообщения вашего бота, чтобы найти чат, отправивший /start (из них сохраняется только номер этого чата; имя, которое Telegram даёт этому чату, один раз показывается на экране, чтобы вы видели, что чат ваш, и не сохраняется); «Отправить тестовое сообщение» запрашивает имя бота и отправляет одно сообщение. Telegram также видит ваш IP-адрес, как и любой сайт. Smart Trader только отправляет: он никогда не читает ваши чаты Telegram и не принимает из них команд. Выключенный переключатель это останавливает и возвращает браузеру `api.telegram.org`, и больше ничего не меняется (токен и чат остаются); «Забыть ключ» удаляет токен и чат; «Удалить все данные Smart Trader» тоже их удаляет и возвращает разрешение сайта.

AI-помощник по умолчанию выключен и не под флажком выше: у него собственный переключатель на странице параметров (карточка «Claude API (Anthropic)»: включить его значит дать согласие, о чём сказано рядом, и браузер в том же клике просит разрешить `api.anthropic.com`), ваш собственный ключ Claude API, сохранённый на той же карточке, и в настройках Smart Trader (AI-агент) переключатель «AI-агент», который показывает его кнопку-робота в заголовке Steam. Новый получатель: **Anthropic** (Anthropic PBC, Сан-Франциско; <https://www.anthropic.com/legal/privacy>), по его собственным условиям и политике конфиденциальности, через **ваш собственный** аккаунт API, который за это платит; мы ничего из этого не получаем. Только когда вы отправляете сообщение в окне помощника, фоновая часть расширения отправляет туда то, что сказано в таблице выше; помощник отвечает текстом и, когда вопрос этого требует, читает то, что уже есть на открытой вами странице (что именно, сказано в таблице выше; для этого он ничего не запрашивает у Steam, а его ответы не сохраняются): сам он ничего не меняет и ничего не продаёт. По вашей просьбе он может предложить изменение настроек вида в собственном окне Smart Trader или подготовить продажу в окне просмотра массовой продажи, и применяет это только ваш собственный клик там; покупать или обменивать он не может. Anthropic также видит ваш IP-адрес, как любой сайт. Выключение переключателя карточки останавливает его, удаляет разговор и возвращает браузеру `api.anthropic.com`; выключение «AI-агент» тоже останавливает его и удаляет разговор. Ни то, ни другое не удаляет ваш ключ, дневной лимит или дневную оценку: они остаются на этом компьютере (раздел 2), пока вы не нажмёте на карточке «Забыть ключ» (ключ) или «Удалить все данные Smart Trader» (все три). «Очистить чат» удаляет разговор; «Удалить все данные Smart Trader» удаляет ключ, разговор, дневной лимит и дневную оценку и возвращает разрешение сайта.

Ссылки на другие сайты (например, SteamDB, backpack.tf, SteamTrades, Steam Card Exchange) — обычные ссылки: эти
сайты ничего не получают, пока вы не откроете ссылку. Так же работают кнопки проверки партнёра на страницах трейдов и
в истории трейдов (Rep.tf, backpack.tf, CSGO-Rep, SteamTrades; по умолчанию выключены, включаются в
«Профили и репутация» → «Репутация»): клик открывает страницу партнёра на этом сайте с публичным SteamID64 партнёра
в адресе; и ссылка карточки «Что нового» на публичную историю изменений на github.com. Так же работают
ссылки предмета CS2 на другие его версии на Рынке Steam и на CSFloat (вкладка CS2 → «Другие версии и CSFloat», по
умолчанию включено): поиск csfloat.com с рыночным названием предмета в адресе и CSFloat DB с номерами финиша и сидом
паттерна в адресе (никогда, пока имена размыты для стрима); без Steam ID, без реферального кода; вкладка открывается
без referrer. Доля синего предметов Case Hardened, которую показывает Smart Trader, берётся из файла внутри расширения
(открытый набор данных CSFloat, MIT): для неё ничего не загружается и не отправляется.

### 6. Диагностический журнал
Диагностический журнал (`dev.log`) выключен, пока вы его не включите (настройки Smart Trader на странице Steam → Общие
→ Диагностика). Пока он включён, он хранит на вашем компьютере только нужное, чтобы найти ошибки и медленные места:
время, количества, сообщения об ошибках (очищенные) и состояние сетевых запросов, не дольше 7 дней и не больше 4 МБ.
Файл, который вы скачиваете, также называет ваш браузер и его версию, операционную систему, класс размера экрана и плотность
пикселей, язык интерфейса и смещение часового пояса, расширение или движок скриптов, выполняющий Smart Trader, и его версию, версии
Smart Trader на этой установке и когда она была сделана впервые, ваши настройки как есть (текстовые — только по ключу,
никогда значение), состояние его подсказок и случайный код этой установки, отличающий его журналы от журналов другой.
Для каждого просмотра страницы он отмечает вид страницы Steam и страницы, с которой вы пришли (фиксированные слова,
например «inventory», никогда адрес), случайный код вкладки браузера и то, как страница открыта; то, что вы делаете в
инструментах Smart Trader, записывается фиксированными словами (какая кнопка или настройка), никогда не то, что вы
ввели. Он также записывает каждый ваш клик на собственных страницах Steam, только фиксированными словами: какой это был
элемент (кнопка, ссылка или галочка) и где на странице, вид страницы, куда ведёт ссылка, и кто кликнул — вы или Smart
Trader; ответы Steam на ваши отклонения, отмены и жалобы на предложения обмена и на ваши продажи на рынке, снятые лоты,
покупки и заказы на покупку (какое действие, статус ответа и сколько он длился); и какие известные расширения или
userscript-ы, которые могут с ним конфликтовать (другие инструменты для торговли в Steam), найдены на странице, по их
фиксированным названиям. Он никогда не записывает профили: никаких SteamID, имён, аватаров, ссылок на профили или обмен, токенов,
идентификаторов сессии или адресов страниц; идентификаторы предложений и обменов — только как односторонние хеши с
солью. Он покидает ваш компьютер, только если вы сами скачаете его («Скачать журнал») и отправите файл; «Очистить
журнал» удаляет его.

### 7. Чего расширение не делает
- Никакой аналитики, слежки или рекламы. Единственные партнёрские ссылки — в меню «Купить наборы» калькулятора уровня
  (раздел 5): Smart Trader может получить вознаграждение за покупку там; они ведут на независимые сайты, не Steam,
  открываются только по вашему клику, и Smart Trader ничего им не отправляет.
- Никакой продажи, аренды или передачи ваших данных кому-либо, в том числе рекламным платформам, брокерам данных и
  перепродавцам информации; никакого использования для оценки кредитоспособности или кредитования.
- Никто из людей не читает ваши данные: мы (разработчики) их никогда не получаем.
- Никакого удалённого кода: весь код расширения в его пакете; ответы из интернета используются только как данные.
- Все запросы идут через HTTPS.

**Limited Use.** Использование данных пользователей в Smart Trader соответствует политике Chrome Web Store в отношении
данных пользователей (Chrome Web Store User Data Policy), включая требования Limited Use.

### 8. Хранение и удаление данных
Данные остаются на вашем компьютере, пока вы их не удалите. В параметрах расширения есть «Удалить все данные Smart
Trader» — это удаляет всё из раздела 2, что лежит в хранилище расширения (кроме вашего ответа на уведомление о
данных и вашего принятия Лицензионного соглашения), возвращает браузеру доступ дополнительных сервисов к их сайтам и
удаляет базы данных Smart Trader в собственной IndexedDB сайтов Steam — более крупные кеши из раздела 2
(`ct-cache`), списки источников цен (`ct-prices`) и кеши цен инструментов продажи и журнал перевыставления (`ct-journal`; пока стоит запись незавершённого перевыставления, страница параметров предупреждает, что часть его предметов может быть снята с рынка, и просит сначала проверить инвентарь) — на steamcommunity.com и
store.steampowered.com: через открытую вкладку Steam или, если ни одна не открыта, через вкладку, которую оно ненадолго
открывает в фоне и снова закрывает (checkout.steampowered.com — только через открытую там вкладку). Страница
параметров говорит, где это сделано; сайт, на котором завершить не удалось, назван, и повторное нажатие кнопки с
открытой страницей этого сайта это завершает. После этого, пока вы не очистите данные этих сайтов в браузере,
остаются несколько мелких переключателей в `localStorage` сайтов Steam (стили светлой темы, размытие для стримов
и счётчик кеша инструментов продажи) и cookie настроек Steam из раздела 2 (`birthtime`). Удаление
расширения тоже удаляет его собственное хранилище, но до хранилища сайтов Steam не достаёт: чтобы удалить и кеши там,
сначала нажмите «Удалить все данные Smart Trader» (или очистите данные steamcommunity.com и store.steampowered.com в
браузере). Кеши устаревают и сокращаются сами. Журнал перевыставления (`ct-journal`, раздел 2) не является кешем: он не сокращается вместе с ними, и кнопки очистки кешей его не трогают; его записи удаляются, как только их лоты выставлены снова, кнопками «Выставить снова», «Проверить сейчас» или «Забыть» или через 14 дней. Флажок дополнительных сторонних сервисов и сайтов (раздел 5) ничего не
удаляет: если его снять, все они сразу останавливаются, а доступ к их сайтам возвращается браузеру; то, что они
вернули раньше, остаётся в кешах, пока не устареет или пока вы его не удалите.

### 9. Изменения
Когда меняется то, что расширение делает с данными, эта политика обновляется, а изменение записывается ниже со своей
датой. Когда изменение приносит новый вид данных, нового получателя, новое разрешение или новое чтение с вашей сессией
Steam, дата вступления в силу вверху меняется, а расширение снова показывает уведомление о данных и ждёт вашего
согласия, прежде чем что-либо делать. Исправление слов этой политики, которое не приносит ничего из этого (расширение
делает то же, что и делало; меняются только слова, которые это описывают), записывается ниже как датированная запись и
оставляет дату и уведомление, с которым вы согласились, как и каждое изменение, записанное с «никакого нового вида
данных, получателя или разрешения».

Изменения: 2026-10-07 — запрос к SteamTrades несёт ваши собственные cookie steamtrades.com (раздел 5), только когда
SteamTrades включён. 2026-10-09 — дополнительные источники цен marketdb.info, pricempire (с вашим собственным
API-ключом) и публичные файлы цен маркетплейсов (разделы 2 и 5), каждый выключен, пока вы его не включите; сервер
keys.land также даёт показатели обмена в Steam. 2026-10-09 (1.12.0) — Защита от фишинга и скама (разделы 2 и 4):
список авторизованных устройств и строки e-mail, телефона и Steam Guard читаются из Steam и хранятся только как
односторонние хеши, ваш собственный инвентарь читается с сервера Steam для проверки на подмену (фоновой частью, с вашими cookie Steam), друзья и личные чаты
веб-чата читаются на вашем компьютере, а также дополнительная автоотмена трейдов, отправленных не из этого браузера
(по умолчанию выключена; требует согласия на автоматизацию). 2026-10-10 (1.12.1) — проверка скрытых отправленных
трейдов (разделы 2 и 4): ваша собственная страница отправленных трейдов, которую фоновая часть читает с вашими cookie
Steam только чтобы сравнить с тем, что показывает страница, ничего не сохраняется (те же данные, которые уже читает
слежение за трейдами, поэтому нового уведомления нет); автоотмена никогда не отменяет трейд, уже находящийся на
удержании или под защитой трейда Steam (всё отданное в нём — предметы Counter-Strike 2), пока включена новая настройка
безопасности (по умолчанию включена); тревога о скрытых трейдах хранит своими словами их номера (раздел 2); стоимость
инвентаря рядом с балансом кошелька хранится только как итоги (разделы 2 и 4); пока включено размытие для стримов —
какой из трёх его переключателей включён, в собственном хранилище сайта Steam (раздел 2). 2026-10-10 (1.12.2) —
проверка предметов трейда (разделы 2 и 4): также ваша собственная страница входящих трейдов, которую фоновая часть
читает с вашими cookie Steam только чтобы сравнить предметы, которые показывает каждый трейд, с собственной записью Steam
о нём, из этого не сохраняется ничего, кроме номеров трейдов в тревоге (раздел 2) (те же данные, которые уже читают
слежение за трейдами и автопринятие); цены KEYS.LAND включены с самого начала, а marketdb.info — источник цен Smart
Trader по умолчанию (раздел 5): это обновление один раз включает KEYS.LAND для каждой установки (переключатель цен
KEYS.LAND выключает его снова), по умолчанию показывает цены Рынка Steam и marketdb.info как наличные (показатели обмена
в Steam с сервера keys.land — тот же запрос, что и раньше, теперь и для этого) и делает marketdb.info источником по
умолчанию (к нему по-прежнему обращаются только после того, как вы включите его здесь; до того цены берутся с Рынка
Steam); 3D-просмотр предметов CS2 (раздел 5): просмотрщик открывается в новой вкладке только по вашему клику, со
ссылкой осмотра предмета в адресе; до этого клика ничего не отправляется. Поскольку KEYS.LAND и наличный вид включаются
и для существующих установок, расширение снова показывает уведомление о данных (его версия 10). Эта версия политики
также называет то, чего прежние не называли: в разделе 2 — ваш собственный никнейм, предметы отправленных вами трейдов,
никнеймы и аватары сохранённых ссылок для обмена, никнейм партнёра в записях принятых трейдов, рабочие записи проверки
чужих трейдов, слова тревоги о самозванце в чате и стоимость инвентаря, сохранённую под SteamID вашего аккаунта; в
разделе 4 — одно чтение публичного профиля партнёра для никнейма в тревоге и аватары похожих пар в чате; в разделе 6 —
всё, что содержит файл диагностического журнала. 2026-10-10 (1.12.4) — источники цен работают по одной таблице (раздел
5): «Использовать цены KEYS.LAND» — единственный переключатель этих цен с любым источником цен («Ключи, билеты и гемы —
по наличной цене KEYS.LAND» маркетплейсов теперь — этот переключатель), а цены Рынка Steam или marketdb.info можно
показывать как цену рынка, как наличные или как баланс Steam, который будет получен; показатели обмена с сервера
keys.land запрашиваются всякий раз, когда они показываются как наличные, с включённым или выключенным KEYS.LAND — тот
же анонимный запрос, что и раньше, никогда для цены рынка или баланса Steam. 2026-10-16 (1.12.10) — подарки автопринятия подтверждает собственная страница каждого трейда (раздел 4): перед тем как
автопринятие примет подарок, фоновая часть читает собственную страницу этого трейда
(`steamcommunity.com/tradeoffer/<id>/`, тот же сайт и сессия, что и раньше) вместо всей страницы входящих трейдов и
передаёт странице только запись Steam об этом трейде (номера его предметов, идентификатор аккаунта партнёра, номер
трейда, дни задержки); никакого нового вида данных, получателя или разрешения, ничего не сохраняется. 2026-10-16
(1.12.14) — 3D-просмотр предметов CS2 в окне Smart Trader (раздел 5): в расширении кнопка «3D» показывает
3dview.cs2inspects.com встроенной страницей в собственном окне расширения (одно окно, то же и для следующего предмета)
вместо новой вкладки; встроенная страница получает тот же адрес (только ссылку осмотра предмета), загружается без ваших
cookie и без реферера, и расширение ничем с ней не обменивается. Другие просмотрщики по-прежнему открываются во вкладке,
юзерскрипт открывает отдельное всплывающее окно, а «Где «3D» показывает просмотрщик» в настройках возвращает вкладку.
Никакого нового вида данных, получателя или разрешения. 2026-10-16 (1.14.0) — пресеты цен (раздел 5): несколько
источников цен сразу, по порядку; к каждому дополнительному источнику по-прежнему обращаются только после того, как
отмечен его флажок, и тогда только пока он есть в активном пресете и до него доходит предмет (у источника выше нет его
цены); Waxpeer есть в заводском Пресете 1 для предметов CS2, Dota 2 и Rust без предложений на Рынке Steam. Никакого
нового вида данных, получателя или разрешения. 2026-10-16 (1.15.1) — исправления после сверки этой политики с кодом,
без нового поведения: таблица раздела 5 говорит, когда к каждому источнику цен обращаются с пресетами цен; раздел 6
полнее называет, что содержит файл диагностического журнала (также вид страницы и код вкладки каждого просмотра, ваши
действия в инструментах и каждый клик на собственных страницах Steam фиксированными словами, ответы Steam на ваши
действия с обменами и на рынке и найденные конфликтующие расширения или скрипты); раздел 9 говорит, когда уведомление о данных показывается снова.
Лицензионное соглашение переиздано как версия 2026-10-16 (его раздел 8: сервис цен спрашивается, только когда его
используют ваши настройки цен; 3D-просмотрщики — так, как они открываются теперь). Поскольку эти слова изменились,
расширение снова показывает уведомление о данных (его версия 11). 2026-10-16 (1.15.2) — skinflow.gg убран из
3D-просмотрщиков (раздел 5): это тот же сервис, что и 3dview.cs2inspects.com; кнопка «3D» теперь открывает
3dview.cs2inspects.com (по умолчанию), csmarketcap.com или swap.gg, а выбранный просмотрщик skinflow.gg один раз
становится 3dview.cs2inspects.com. Раздел 8 Лицензионного соглашения больше его не называет. Никакого нового вида
данных, получателя или разрешения. 2026-10-17 (1.16.1) — история партнёров Защиты от
фишинга и скама (раздел 2): сколько трейдов у вас было с каждым партнёром и дни первого и последнего — только как
односторонние ключевые хеши SteamID партнёра с количествами и днями (а чтобы считать каждый трейд один раз —
ключевые хеши 4 000 самых новых трейдов с их днями), собранные на вашем компьютере со страниц истории
трейдов, которые вы открываете, трейдов, которые вы принимаете, и принятых отправленных трейдов, которые слежение за
трейдами уже читает (ни одного нового запроса, ничего не отправляется), показанные как подсказка на страницах трейдов
и в окне трейда; «Забыть историю партнёров» удаляет её. Поскольку это новый вид данных на вашем компьютере, дата
вступления в силу меняется, а расширение снова показывает уведомление о данных (его версия 12). Тот же выпуск
добавляет тревогу безопасности, когда Steam завершает вашу сессию в этом браузере, — её замечает собственная проверка
слежения за трейдами (одна тревога на выход; чтобы сказать это один раз, хранятся только ключевой хеш аккаунта и
время): никакого нового вида данных, получателя или чтения. 2026-10-17 (1.17.0) — Telegram-канал KEYS.LAND как
резерв цен keys.land (разделы 2 и 5): когда сервер цен keys.land не отвечает, Smart Trader может прочитать публичную
страницу канала `https://t.me/s/keysland` (не чаще раза в 30 минут, без cookie) и взять цены ключей, билетов и
самоцветов из его последнего пригодного поста с ценами — из более раннего на странице, когда более новые не удалось прочитать или их цены далеки от последних известных; они хранятся на
вашем компьютере (шесть цен, номер и время поста). Telegram — новый получатель (он видит ваш IP-адрес, браузер и время
этого запроса), поэтому дата вступления в силу меняется, а расширение снова показывает уведомление о данных (его версия
13); сервис выключен, пока вы не отметите его флажок. 2026-10-17 (1.18.0) — один флажок для всех дополнительных
сторонних сервисов и сайтов (раздел 5): «Сторонние сервисы и сайты» вместо флажка для каждого сервиса на
странице уведомления о данных и переключателя для каждого в параметрах; отмеченный, он разрешает все сразу (браузер
один раз просит разрешения на все их сайты), снятый — выключает все и возвращает их сайты браузеру, а список под ним
называет каждый с его сайтами, тем, что он получает, и тем, когда к нему обращаются. К каждому по-прежнему обращаются,
только пока его использует его собственная настройка Smart Trader. Под этим флажком — новый дополнительный сервис steamapis.com (разделы 2 и 5): большие инвентари загружаются с вашим
собственным ключом steamapis.com, который задаётся только на странице параметров расширения и отправляется только на
api.steamapis.com; новый получатель SteamID64 инвентарей, которые вы загружаете через него, — вашего и чужих (после
вашего подтверждения для того профиля или всегда, если вы так выбрали в настройках); по умолчанию не используется —
к нему обращаются только тогда, когда вы выбрали его источником больших инвентарей в настройках и запускаете такую
загрузку. Из-за этого нового получателя, поскольку выбор теперь один для всех (прежний выбор отдельных сервисов не
переносится), а Лицензионное соглашение выпущено как версия 2026-10-17 (его раздел 8), расширение снова показывает
уведомление о данных (его версия 14) с неотмеченным флажком. 2026-10-17 (1.19.2) — Защита от фишинга и скама
(раздел 2) — экспериментальная функция, по умолчанию выключена: ничто из её пункта в разделе 2 не читается и не
хранится, пока вы не включите её вкладку в настройках Smart Trader; установка, которая ни одной настройки этой вкладки
не меняла, выключается один раз при обновлении, а та, что меняла, сохраняет свой выбор. Собственный предохранитель
автопринятия в проверке предметов трейда (подарок принимается только после подтверждения записью Steam об этом
трейде — чтение страницы этого трейда из раздела 4) действует независимо от переключателя вкладки. Никакого нового
вида данных, получателя или чтения; текст политики лишь говорит, что по умолчанию читается меньше. 2026-10-18
(1.21.2) — предохранитель автопринятия в проверке предметов трейда подчиняется вкладке Защиты от фишинга и скама, как
и все остальные её проверки: с выключенной вкладкой страница трейда подарка (раздел 4) не читается, и автопринятие
принимает подарок без подтверждения записью Steam. Никакого нового вида данных, получателя или чтения; дата
вступления в силу не меняется. 2026-10-24 (1.21.21) — окно трейда заранее загружает списки цен marketdb.info других
игр, которые есть в инвентаре любой стороны (раздел 5; настройка «marketdb.info: загружать списки», в свободное время):
тот же запрос, что и раньше, только id игры и временное окно; цена по малому числу продаж по умолчанию окончательна и
больше не передаёт предмет следующему источнику, а пороги цен избавляют следующий источник от предмета, о котором уже
известно, что он дешёвый. Никакого нового вида данных, получателя или разрешения; дата вступления в силу не меняется.
2026-10-24 (1.21.23) — картинки Unusual-эффектов с itempedia.tf (раздел 5) по умолчанию включены, а в расширении — среди сайтов для цен и картинок (уведомление о данных называет itempedia.tf среди них): в адресе картинки
только номер эффекта, как и раньше; на странице Steam на другом языке английское название эффекта один раз для
каждого переведённого названия запрашивают у Steam (запрос описания предмета из раздела 4) и хранят с описаниями
предметов (раздел 2). При этом обновлении настройка включается один раз для каждой установки (ваше позднее
изменение сохраняется). В той же версии согласие в расширении стало одним шагом (раздел 5): сайты для цен и картинок, которые ничего не
получают о вас (marketdb.info, pricempire, файлы цен маркетплейсов, Telegram-канал KEYS.LAND, itempedia.tf), больше не
имеют флажка — их сайты браузер запрашивает, когда вы нажимаете «Согласен с Лицензионным соглашением и уведомлением о
данных» (одним запросом; если его отклонить, они выключены, пока вы не разрешите их в параметрах); единственный
оставшийся флажок — для сервисов, получающих Steam ID (backpack.tf, SteamTrades, CSGO-Rep, steamapis.com): не отмечен
при первом запуске и отмечен так, как вы его оставили, когда уведомление показывается снова; согласие на
автоматическое принятие подарочных трейдов спрашивают, когда вы его включаете, а не на той странице. Поскольку
itempedia.tf теперь назван среди этих сайтов, а картинки включаются для каждой установки, дата вступления в силу
меняется, и расширение снова показывает уведомление о данных (его версия 15); никакого нового вида данных.
Лицензионное соглашение, показанное вместе с ним, выпущено как версия 2026-10-24: его вступление, раздел 2 и раздел 8
описывают этот один шаг; его раздел об автоматизации не изменился, поэтому согласие на автоматизацию, данное по версии
2026-10-17, сохраняется. 2026-10-25 (1.21.24) — исправления после проверки этой политики по коду 1.21.23 и плиткам
CS2 версии 1.21.24 и одно изменение: раздел 4 называет английское описание класса предмета TF2 или CS2, которое
инструменты запрашивают у Steam на странице Steam на языке, отличном от английского (с 1.21.23; не более 200 за
посещение страницы, хранится вместе с описаниями предметов), собственный курс Steam, прочитанный из книги заявок
одного эталонного предмета на Торговой площадке сообщества с вашей сессией Steam (с 1.21.23; курсы marketdb.info —
лишь замена до тех пор), одно чтение без ваших cookie на странице рынка CS2, которую Steam открывает по адресу группы
(с 1.21.23), книгу заявок предмета в другой валюте, чем валюта кошелька (с 1.21.15), и чтение количества предметов в
шапке Steam (с 1.21.23 ещё раз после трейда); раздел 2 — курсы и идентификаторы ваших отправленных трейдов, ждущих
подтверждения, сохранённые для кнопки, мигающей в шапке (с 1.21.23), историю книги заявок индекса страха и жадности
(с 1.21.18), два собственных cookie настроек Steam, которые записывают две настройки (bMarketOptOut, birthtime), и
то, что с 1.21.0 более крупные кеши хранятся в собственной IndexedDB сайтов Steam, до которой «Удалить все данные
Smart Trader» до этой версии не доставало. Изменение (раздел 8): «Удалить все данные Smart Trader» теперь удаляет и
эти базы — через открытую вкладку Steam или вкладку, которую оно ненадолго открывает в фоне; после него остаются
несколько мелких переключателей в `localStorage` сайтов и два cookie, а удаление расширения, как и раньше, до
хранилища сайтов Steam не достаёт. Раздел 5 называет кнопку 3D её новым именем, «3D View». Новый вид плиток CS2 и
шкала флоата версии 1.21.24 только показывают собственные данные Steam о предмете со страницы: никакого нового вида
данных, получателя или чтения. В той же версии согласие в расширении снова один флажок (раздел 5, решение владельца от 2026-10-25): все дополнительные сторонние сервисы и сайты — и сайты для цен и картинок, и сервисы, получающие Steam ID, — под одним флажком «Использовать дополнительные сторонние сервисы и сайты», пустым при первом запуске; «Согласен с Лицензионным соглашением и уведомлением о данных» тогда принимает только соглашение и уведомление, а с отмеченным флажком одним запросом просит браузер разрешить все их сайты; когда уведомление показывается снова, флажок отмечен так, как вы его оставили, пока браузер ещё разрешает каждый из них, а если его снять там или в параметрах, все они останавливаются, а доступ к их сайтам возвращается браузеру. Пока он не отмечен, настройки Smart Trader на Steam показывают красную табличку, а его кнопка в шапке Steam мигает красным. Никакого нового вида данных или получателя. Лицензионное соглашение, показанное вместе с ним, переиздано как версия 2026-10-25: его раздел 8 описывает этот один флажок; его раздел об автоматизации не изменился, поэтому согласие на автоматизацию, данное по версии 2026-10-17 или 2026-10-24, сохраняется. Поскольку эти слова исправляют то, что эта политика вам говорила, дата вступления в
силу меняется, и расширение снова показывает уведомление о данных (его версия 16).
2026-10-31 (1.22.0) — новое чтение с вашей сессией Steam и
исправления того, что эта политика вам говорила. Новое чтение (раздел 4): пока уведомления о продажах включены
(«Уведомления» → «Продажи на Рынке Steam», выключено, пока вы их не включите), одна вкладка браузера читает вашу
собственную историю Рынка Steam с вашей сессией Steam раз за выбранный вами период — ради самых новых продаж ваших
собственных лотов; ничего никому не отправляется. Раздел 2 называет, что для них хранится: одна запись для аккаунта
этого браузера под его SteamID — самые новые продажи, о которых ещё не уведомлено (рыночное название предмета, сколько
заплатил покупатель и сколько получили вы с id валюты, время продажи — для 12 самых новых; более старые только как их
количество и общие суммы по каждой валюте), время самого нового события вашей истории Рынка с id продаж этой секунды и
время последнего чтения и последнего уведомления; ничего о покупателе; «Удалить все данные Smart Trader» удаляет её.
Исправления (раздел 2): записи на вашем компьютере, которых эта политика раньше не называла, — трейды на удержании,
которых ждёт подсчёт предметов в шапке Steam (id трейд-оффера, конец удержания, инвентари, в которые придут его
предметы; не больше 50, каждый до суток после конца удержания), со временем самого нового трейда, увиденного на ваших
страницах истории трейдов или трейд-офферов; темп Quick accept (миллисекунды на предмет в его чистых принятиях 20
предметов и больше, последние 10 для каждой игры, только числа); строка диагностики на странице параметров расширения о
вашем ответе на уведомление о данных (его версия и время, состояние дополнительных сервисов, id расширения) со
счётчиками, которые хранятся только в памяти браузера; и, в `localStorage` сайтов Steam, в каких вкладках настроек вы
оставили развёрнутым блок «Дополнительные настройки» (раздел 8: это значение остаётся после «Удалить все данные Smart
Trader»). Раздел 5 говорит, каким возвращается флажок дополнительных сервисов, когда уведомление показывается снова:
отмеченным так, как вы его оставили, пока браузер ещё разрешает каждый из их сайтов или не может этого сказать, и
пустым со строкой под ним, когда какой-то из них уже не разрешён; раздел 8 Лицензионного соглашения говорит то же самое
(его версия 2026-10-25 остаётся, поэтому согласие на автоматизацию тоже сохраняется). Раздел 1 теперь точно говорит,
что хранится до вашего согласия: только служебное состояние установки, без личных данных. Разделы 2 и 5 также называют с 1.22.0 списки цен CS2, которые наш сервер собирает с cs2.sh (Рынок Steam и пять маркетплейсов) и передаёт через уже указанный сервер цен keys.land (отправляется только набор источников, ничего о вас или ваших предметах; один список хранится 15 минут), и cs2.sh среди сайтов, которые открывает только ваш клик (SteamID64 инвентаря или название предмета в адресе, до клика ничего). Никакого нового получателя или
разрешения; ваш выбор насчёт дополнительных сервисов, переключатель ретранслятора keys.land и ваше согласие на
автоматизацию остаются такими, какими были. Поскольку это новое чтение с вашей сессией Steam, а эти слова исправляют
то, что эта политика вам говорила, дата вступления в силу меняется, и расширение снова показывает уведомление о данных —
один раз (его версия 17).
2026-11-08 (1.23.0) — новый необязательный получатель: Telegram, через вашего собственного бота (раздел 5; его токен — раздел 3), по умолчанию выключен и не под флажком дополнительных сервисов: собственный переключатель на странице параметров (разрешение браузера на `api.telegram.org` запрашивается в его нажатии) и собственный флажок согласия в настройках Smart Trader; тревоги безопасности по-прежнему приходят в его тихие часы, пока включено «Отправлять предупреждения безопасности в тихие часы» (по умолчанию включено). В том же выпуске, через уже названный сервер цен keys.land и без нового разрешения (разделы 2 и 5): списки цен marketdb.info могут сначала приходить с нашего сервера, только для тех, кто уже разрешил marketdb.info, а сам marketdb.info остаётся запасным; и пока включено «Защита от фишинга и скама» → «Внешние ссылки» (по умолчанию выключено, только расширение браузера), один список фишинговых, мошеннических сайтов и сайтов азартных игр с нашего сервера не чаще раза в сутки (раз в час, пока не придёт первый), а ссылки, которые вы открываете, проверяются на вашем компьютере и никуда не отправляются. Раздел 5 также называет steamprice.com среди сайтов, которые открывает только ваш клик (кнопка Dota 2 «проверить на steamprice.com» с SteamID64 инвентаря в адресе и ссылки предмета на его страницы Legacy, баг-предметов и Kinetic, в которых ничего о вас или предмете), и страницы признаков marketdb.info, на которые может вести предмет Dota 2; и он исправляет то, что эта политика вам говорила: строка сервера цен keys.land теперь называет чтение состояния сервера после каждого списка цен CS2 (с 1.22.0), а меню «Купить наборы» калькулятора уровня имеет партнёрские ссылки с 1.22.12 (раздел 5), поэтому раздел 7 больше не говорит, что партнёрских ссылок нет. Ваш выбор в отношении дополнительных сервисов, переключатель сервера цен keys.land и ваше согласие на автоматизацию остаются как были. Поскольку это новый получатель и эти слова исправляют то, что эта политика вам говорила, дата вступления в силу меняется, и расширение снова показывает уведомление о данных — один раз (его версия 18).
2026-11-13 (1.23.9) — версии с 1.23.1 по 1.23.8 добавляют новый вид данных на вашем компьютере и новое чтение ваших собственных лотов, без нового получателя и нового разрешения (разделы 2 и 4): одну копию ваших собственных «Моих лотов» в IndexedDB сайта Steam, которую показывают только моложе 24 часов, чтобы следующий визит сразу показал длинный список; для лимита кошелька Steam сумму ваших собственных лотов, подсчитанную в «Моих лотах» с вашей сессией Steam (один запрос на 100 лотов) и сохранённую в хранилище расширения, тогда как баланс вашего кошелька и лимиты Steam читаются со страницы каждый раз и никогда не сохраняются, не пишутся в журнал и не отправляются; ответы Steam для проверки цен «Моих лотов» (10 минут) и истории цен, которые читают инструменты продажи (15 минут), только публичные числа рынка; и адреса значков игр, которые называют собственные страницы Steam, для вкладок настроек. Эта запись также исправляет то, что эта политика вам говорила: с 1.23.1 «Загрузить всё» рядом со списком «Сортировка» в инвентаре может идти через steamapis.com, как и другие загрузки, только с вашим ключом и по тем же правилам (раздел 5). Раздел 5 теперь называет BotFather его ссылкой, а также кнопки проверки партнёра на страницах трейдов и в истории трейдов, с 1.23.4 по умолчанию выключенные; на украинском и русском эта политика теперь называет тревоги безопасности «предупреждениями», как и настройки Smart Trader. Лицензионное соглашение, показанное вместе с уведомлением о данных, имеет новую версию с той же датой (его разделы 3, 8, 11 и 15; его раздел об автоматизации не изменился). Ваш выбор в отношении дополнительных сервисов, переключатель сервера цен keys.land и ваше согласие на автоматизацию остаются как были. Поскольку это новый вид данных и эти слова исправляют то, что эта политика вам говорила, дата вступления в силу меняется, и расширение снова показывает уведомление о данных, один раз (его версия 19).
2026-11-17 (1.24.3) — новый получатель под галочкой «Использовать дополнительные сторонние сервисы и сайты» (раздел 5): SteamLadder (steamladder.com) получает публичный SteamID64 профиля или партнёра по обмену, которого вы просматриваете, в адресе страницы репутации этого профиля, только пока в Настройках → Профили и репутация включена «Репутация SteamLadder» (по умолчанию выключено); со страницы сохраняется только число положительных и отрицательных записей, баллы и уровень, в кэше на 6 часов. Расширение снова показывает уведомление о данных (его версия 20).
2026-11-18 (1.24.6) — две настройки из раздела 5 теперь по умолчанию включены: для новых установок, а также один раз в каждой уже имеющейся установке, где они ещё были выключены, независимо от того, оставлены как были или выключены вами (обновление включает их один раз; если вы выключите их после него, они останутся выключенными): «Репутация steamrep.com» (профиль ищется в сохранённой копии последнего списка заблокированных профилей steamrep.com в вашем браузере; ничего о вас не отправляется) и «Репутация SteamLadder» (SteamLadder по-прежнему запрашивается только пока стоит флажок «Использовать дополнительные сторонние сервисы и сайты»; без него ничего не уходит на steamladder.com). Никакого нового вида данных, получателя или разрешения: эти сервисы и то, что они получают, те же, что названы с 1.24.3, поэтому уведомление о данных, с которым вы согласились, остаётся (его версия 20), а дата вступления в силу не меняется.
2026-11-21 (1.24.12) — когда включено «Проверять, не самые ли дешёвые мои лоты того же предмета», цены, по которым Smart Trader выставил каждый предмет, хранятся в браузере, а массовая продажа может сначала прочитать «Мои лоты» (разделы 2 и 4). Без нового вида данных, получателя или разрешения: те же лоты и те же чтения «Моих лотов», что и раньше, поэтому уведомление о данных, с которым вы согласились, остаётся (его версия 20), а дата вступления в силу не меняется.
2026-11-22 (1.24.13) — эта политика теперь называет два вида данных на вашем компьютере, которых раньше не называла (раздел 2): ваши собственные цены предметов, заданные в Редакторе цен (с 1.24.9), которые Smart Trader показывает вместо цен рынка, а пока включено «Использовать мои собственные цены из Редактора цен», и продаёт по ним (с 1.24.12), и предметы, отмеченные «Уведомить, когда можно будет обменять» в их карточке в инвентаре (с 1.24.1); ни то, ни другое никуда не отправляется. Раздел 4 теперь называет запросы к Steam функции «Объединить разбитые стаки» (Inventory Service Steam, после вашего подтверждения) и автопринятия через Web API Steam с токеном страницы, чтения для большого трейда, который ещё обрабатывается, страницы лотов и «Снять отмеченные лоты» панели Smart Trader на страницах предметов нового рынка Steam, а также «Мои лоты», когда лотов больше 2 000. Раздел 5 больше не называет показатели обмена в Steam с сервера keys.land (их не запрашивают с 1.24.1: комиссия вывода считается на вашем компьютере) и говорит, что каждый ответ нашего сервера должен нести действительную цифровую подпись. Нового получателя и нового разрешения нет. Поскольку это виды данных, которых эта политика не называла, и эти слова исправляют то, что она вам говорила, дата вступления в силу меняется, и расширение снова показывает уведомление о данных, один раз (его версия 21).
2026-11-25 (1.24.16) — новый порядок инвентаря Steam по самоцветам («Самоцветы: сначала больше» и «Самоцветы: сначала меньше» в списке «Сортировка») хранит в браузере стоимость в самоцветах тех типов предметов, которые встретились в этом инвентаре (раздел 2: номера игры, типа предмета и рамки с количеством самоцветов, каждое значение используется 7 дней; без предмета и без аккаунта); её читают из Steam, только пока инвентарь Steam показан в этом порядке, тем же запросом, который уже читает стоимость предмета в самоцветах перед его превращением в самоцветы. Строка ваших собственных цен в Редакторе цен теперь также хранит, поставили ли вы в ней галочку «Защита от продажи», а рядом с количеством строк хранится количество таких строк (раздел 2): такой предмет Smart Trader не выставляет на Рынок Steam. Страница Сообщества Steam, которая приходит без своего веб-токена, получает его из магазина Steam: фоновая часть расширения читает запрос токена магазина (`store.steampowered.com/pointssummary/ajaxgetasyncconfig`, тот же, который делают страницы самого магазина Steam) с вашими cookie магазина и даёт токен только этой странице, которая использует его только для аккаунта, который она показывает; ничего из этого не хранится и не пишется в диагностический журнал (разделы 3 и 4). Никакого нового вида данных, получателя или разрешения: ещё один кэш собственных данных Steam о предметах, прочитанный запросом, который Smart Trader уже делал, ещё одно поле записи ваших собственных цен и веб-токен, который Smart Trader уже использовал, прочитанный из магазина Steam (сайта, на котором расширение уже работает), поэтому уведомление о данных, с которым вы согласились, остаётся (его версия 21), а дата вступления в силу не меняется. Диалог настроек больше не хранит, какие блоки «Дополнительные настройки» остались развёрнутыми (открываясь на сайте Steam, он удаляет это старое значение из `localStorage` этого сайта), поэтому разделы 2 и 8 его больше не называют.
2026-11-26 (1.24.17) — Steam убрал классические страницы рынка: собственные списки Smart Trader на страницах рынка Steam («Мои лоты» с лотами, ожидающими подтверждения, и удерживаемыми, история рынка, «Подтверждения рынка» и «Классический рынок») читают ваши лоты и вашу историю рынка запросами новых страниц рынка Steam с вашей сессией Steam, а цены многих предметов сразу и популярные предметы «Классического рынка» через поиск рынка, по 100 предметов за запрос (раздел 4); они хранят списки «Классического рынка» 10 минут, рыночные идентификаторы предметов, которые называет страница мультипродажи Steam, копию «Моих лотов» частями и несколько мелких переключателей вместе с постоянными комиссиями вашего кошелька, никогда не баланс (раздел 2). Smart Trader никогда не подтверждает лот и никогда не читает данные вашего мобильного аутентификатора. Настройка, которая записывала cookie Steam `bMarketOptOut`, убрана (раздел 2). Кнопки Smart Trader теперь снимают ваши лоты и отменяют те, что ждут вашего подтверждения, запросами собственных страниц Steam, по одному после вашего нажатия (раздел 4); страница вашего инвентаря, пока показывает предметы, чьи лоты ждут, сама ещё раз читает список ваших лотов в Steam, не чаще раза в 30 секунд (раздел 4); ожидающие лоты хранят номер своего лота в Steam, а действие хранит небольшую запись своего хода (раздел 2). Собственный список Smart Trader ваших ордеров на покупку на страницах рынка Steam читает их с вашей сессией Steam собственным запросом Steam `QueryMyBuyOrders` или из списка Steam `mylistings`, где они уже были, те же ордера, которые его пометки читали на классических страницах Steam; его «Отменить выделенные» и «Отменить все» отменяют ордера на покупку одним запросом на ордер после вашего нажатия, только пока включена их новая строка (раздел 4); ордера на покупку хранятся только в памяти страницы. Поиск рынка читает страницы с промежутком не меньше 2 секунд (раздел 4). Более старый поиск Steam по 10 предметов за запрос, который больше не отвечает, больше не запрашивается: где поиском рынка воспользоваться нельзя, цены запрашиваются для каждого предмета отдельно (раздел 4). Пять настроек репутации из раздела 5 по умолчанию включены, а также один раз в каждой уже имеющейся установке, где какая-то из них была выключена, независимо от того, оставлена как была или выключена вами (обновление включает их один раз; если вы выключите какую-то после него, она останется выключенной): «Доверие backpack.tf», «Репутация SteamTrades» (с вашими cookie steamtrades.com, как и раньше), «Репутация CSGO-Rep», «Репутация SteamLadder» и steamrep.com (профиль ищется в сохранённой копии последнего списка заблокированных профилей steamrep.com в вашем браузере; ничего о вас не отправляется). Выключенный сайт ничего не показывает и ничего не получает. backpack.tf остаётся выключенным, пока выключено «Team Fortress 2: работать с предметами этой игры», CSGO-Rep, пока выключено «Counter-Strike 2: работать с предметами этой игры», а backpack.tf, SteamTrades, CSGO-Rep и SteamLadder по-прежнему запрашиваются только пока стоит флажок «Использовать дополнительные сторонние сервисы и сайты»; без него ничего не уходит на эти сайты. Когда Steam отвечает, что цену лота сейчас нельзя изменить на месте, время этого ответа хранится в вашем браузере 15 минут, чтобы каждая вкладка «Мои лоты» сразу предлагала снятие и выставление; ничего о самом лоте не хранится (раздел 2). Пока включено «Перевыставлять (снять и выставить снова) кнопками Smart Trader», перевыставление ведёт журнал лотов, которые оно снимает с рынка, в собственной базе данных в вашем браузере (`ct-journal`: номера игры, контекста и предмета каждого лота, его номер, название предмета, количество единиц, старая и новая цена и состояние, а для предмета с несколькими единицами одного названия идентификаторы предметов этого названия до снятий), с одной небольшой пометкой действия в хранилище расширения, пока каждый лот не выставлен снова, пока «Выставить снова», «Проверить сейчас» или «Забыть» не выяснят его судьбу или не пройдёт 14 дней; лот, для которого Steam применил другую цену, чем отправило изменение цены на месте, хранит свой номер в хранилище расширения 30 дней, чтобы его не отправляли снова; ничего из этого не покидает ваш браузер (разделы 2 и 8). Эти изменения не приносят никакого нового вида данных, получателя или разрешения: те же сайты репутации, получающие то, что эта политика называет с 1.24.3, те же лоты, история рынка и цены рынка, которые Smart Trader читал и раньше, теперь запросами новых страниц рынка Steam, и то же снятие ваших собственных лотов; сами по себе они оставили бы без изменений уведомление о данных, с которым вы согласились (его версия 21), и дату вступления в силу. Эта версия также приносит новое чтение с вашей сессией Steam и новое разрешение (разделы 2 и 3): когда страница Сообщества Steam приходит без своего веб-токена, фоновая часть расширения сначала читает веб-токен, который несёт ваш вход в Сообщество Steam, из одного cookie `steamLoginSecure` сайта `steamcommunity.com`, с разрешением браузера «cookies», новым в этой версии (браузер не показывает для него никакого предупреждения), а без него, как и раньше, запрашивает магазин; этот токен, как и токен магазина, теперь держится в памяти контент-скрипта расширения в этой вкладке, который делает запросы к Web API Steam, которые Smart Trader уже делал, только для аккаунта, который показывает страница: код Smart Trader на странице не получает ни одного из них, и ничего из них не хранится, не пишется в диагностический журнал и никуда больше не отправляется. Без токена окно трейда и кнопка отправленных трейдов в шапке Steam теперь говорят об этом, а не показывают пустоту (строка в окне трейда и короткая подсказка кнопки не чаще одного раза в день); хранятся только времена этих двух уведомлений. Отметки «в трейде» теперь видны и на странице вашего инвентаря: там они читают ваши активные трейды тем же запросом к Web API, который уже делало окно трейда (раздел 4, который теперь его называет), не больше одного раза за открытие страницы и совсем нет, пока сохранён список моложе 90 секунд, а недолгая копия идентификаторов ваших предметов, которую они хранят, названа в разделе 2. Поскольку это новое чтение с вашей сессией Steam и новое разрешение, дата вступления в силу меняется, и расширение снова показывает уведомление о данных, один раз (его версия 22).
2026-11-27 (1.24.19): новый необязательный получатель, Anthropic (`api.anthropic.com`), для чата AI-помощника с вашим собственным ключом Claude API (раздел 5; ключ, раздел 3; разговор, раздел 2), по умолчанию выключенный и не под флажком дополнительных сервисов: собственный переключатель на странице параметров (разрешение браузера на `api.anthropic.com` запрашивается в его клике) и переключатель «AI-агент» в настройках Smart Trader. Отправляется только тогда, когда вы отправляете сообщение в его окне: набранный вами текст, разговор до этого (или итог его старшей части) и собственные инструкции Smart Trader с описаниями его настроек, а также, когда вопрос этого требует, то, что инструменты чтения помощника берут с открытой вами страницы (количества, стоимость инвентаря, не более 30 рыночных названий ваших предметов, значения настроек Smart Trader; никогда ключ, токен, согласие или баланс вашего кошелька; не сохраняется), в Anthropic под вашим собственным аккаунтом. По вашей просьбе помощник может также предложить изменение настроек отображения в собственном окне Smart Trader и подготовить продажу в собственном просмотре массовой продажи: без вашего клика там ничего не меняется и ничего не выставляется, и отправляется не больше, чем ваш выбор (применено или отменено, количество предметов к выставлению и пропущенных; никогда цена) или почему ничего не предложено (почему изменение отклонено, выключенный переключатель, названия, которые не найдены, продажа, которая ещё оценивается). Подготовленная продажа делает собственные запросы массовой продажи к Steam (загрузка всего инвентаря, чтение лотов, ждущих вашего подтверждения, и цен, как и её кнопка), когда помощник её готовит, ещё до вашего клика в просмотре. Хранится на этом компьютере: разговор 7 дней, пока включено «Помнить разговоры» (иначе до закрытия браузера), который «Очистить чат» сразу удаляет, как и выключение любого из переключателей; дневная оценка стоимости и дневной лимит, которые остаются вместе с ключом, когда переключатель выключается (раздел 2). Голос, по умолчанию выключенный и только на этом устройстве: с включённым «Голосовой ввод» кнопка «Голос» в чате открывает окно расширения, где браузер распознаёт вашу речь только своим распознаванием на устройстве (микрофон запрашивается для расширения, никогда для сайта Steam; без языкового пакета браузера на устройстве ничего не распознаётся, а серверное распознавание самого браузера никогда не используется); текст, который вы оставите, попадает в поле сообщения чата, где вы его редактируете и отправляете. С включённым «Читать ответы вслух» ответы читает только голос, установленный на этом компьютере. Smart Trader не записывает, не хранит и не отправляет никакой звук ни Anthropic, ни кому-либо; языковой пакет, если нужен, загружает сам браузер после вашего клика. Лицензионное соглашение, показываемое с уведомлением о данных, имеет новую версию, 2026-11-25 (одно предложение в его разделе 7: ответы помощника не являются финансовой консультацией; его раздел об автоматизации не изменился). Ваш выбор насчёт дополнительных сервисов, переключатель ретранслятора keys.land и ваше согласие на автоматизацию остаются как были. Поскольку это новый получатель, дата вступления в силу меняется, и расширение ещё раз показывает своё уведомление о данных, один раз (его версия 23).
2026-11-28 (1.24.20): эта политика исправляет три вещи, которые она вам говорила; эти слова ничего не меняют в том, что делает расширение. Раздел 5 говорил, что, пока флажок дополнительных сервисов не отмечен, цены берутся только с Рынка Steam: они приходят также через сервер цен keys.land, наш собственный сервер (цены KEYS.LAND на ключи, билеты и самоцветы, списки цен CS2 с cs2.sh и цена ключа TF2 в рафинированном металле), который разрешён с самого начала, имеет собственный переключатель и уже был назван в своей строке раздела 5. Раздел 3 говорил, что ни один cookie никогда не записывается и не удаляется: это относится к разрешению «cookies», единственное чтение через которое он теперь описывает полностью (у браузера запрашивается список хранилищ cookie, чтобы найти хранилище самой вкладки); кроме этого, код Smart Trader на странице записывает cookie Steam `birthtime` для одной настройки и один раз удаляет `bMarketOptOut`, как уже говорил раздел 2. Раздел 5 также говорит, что кнопка «проверить на cs2.sh» пока не показана. Строки уведомления о данных и страницы параметров о сервере цен keys.land тоже исправлены: они всё ещё называли показатели обмена в Steam, которые у сервера больше не запрашиваются, и говорили, что к серверу обращаются, только пока цены KEYS.LAND включены; теперь они называют то же, что и строка сервера в разделе 5 (цены KEYS.LAND, только пока они включены; списки цен CS2 с cs2.sh, списки marketdb.info так, как их хранит наш сервер, цена ключа TF2 в реф, последний список заблокированных профилей SteamRep и список сайтов для проверки внешних ссылок, каждое по собственной настройке). Первый абзац этого раздела сужен этим же изменением, и мы говорим об этом прямо: раньше он обещал, что изменение, которое исправляет то, что эта политика вам говорила, тоже меняет дату вступления в силу и снова показывает уведомление о данных; теперь он обещает это для нового вида данных, нового получателя, нового разрешения или нового чтения с вашей сессией Steam, а исправление слов, которое не приносит ничего из этого, как это, записывается здесь как датированная запись и оставляет уведомление. По прежним словам эта запись показала бы уведомление снова. Без нового вида данных, получателя или разрешения: те же запросы и те же cookie, что и раньше, каждый уже назван в этой политике, поэтому уведомление о данных, с которым вы согласились, остаётся (его версия 23), а дата вступления в силу не меняется.
2026-11-28 (1.24.21): эта политика теперь называет запрос к Steam, который расширение уже делало и который она не называла (разделы 2 и 4): запрос Steam о кошельке (`GET steamcommunity.com/market/userbillinginfo`, с вашей сессией Steam; чтение, которое ничего не меняет в вашем аккаунте), который делается с версии 1.24.17 в начале продажи, по кнопке «Продолжить» продажи, приостановленной из-за лимита кошелька, и когда Steam отклоняет лот, перед запусками «Моих лотов», которые перевыставляют, выставляют снова или повышают цену, и когда на сохранённые константы комиссии нельзя положиться, а с версии 1.24.19 также когда открывается окно просмотра перевыставления. Он читает константы комиссии вашего кошелька и, для лимита кошелька Steam, баланс вашего кошелька, средства на удержании и лимиты Steam. Разделы 2 и 4 говорили, что баланс, средства на удержании и лимиты берутся со страницы: на новых страницах рынка Steam, которые не содержат данных кошелька, и там, где нужен более новый ответ, они берутся из этого запроса. Сохраняются только константы комиссии (раздел 2 теперь называет также их время и то, откуда они взяты); баланс, средства на удержании и лимиты остаются в памяти страницы, пока страница не закрыта, и никогда не сохраняются, не пишутся в диагностический журнал и никуда не отправляются. С этой версии «Изменить цену…» на лоте и «Изменить цену ×N…» на стаке лотов в «Моих лотах» делают тот же запрос, когда для валюты вашего кошелька констант комиссии не сохранено, чтобы вопрос мог открыться: тот же запрос и те же данные, ещё в одном случае. Раздел 5 теперь также говорит, что с этой версии ссылка «cs2.sh» в заголовке таблицы «Цены на маркетплейсах (cs2.sh)» на странице предмета CS2 на Рынке Steam открывает собственную страницу предмета на cs2.sh, с рыночным названием предмета и выбранной в таблице фазой Doppler в адресе, там, где раньше она открывала первую страницу cs2.sh: обычная ссылка, которая открывается только по вашему клику, как уже открывается «Открыть на cs2.sh», и сам Smart Trader по-прежнему не делает ни одного запроса к cs2.sh. Эта запись также исправляет запись от 2026-10-16 (1.12.14) в этом списке, которая говорит, что другая сборка Smart Trader открывает 3D-просмотрщик в отдельном всплывающем окне: этой сборки больше нет. Smart Trader является только расширением браузера, и его кнопка «3D View» показывает 3dview.cs2inspects.com в собственном окне расширения, а другие просмотрщики во вкладке, или каждый просмотрщик во вкладке, когда так указывает «Где «3D View» показывает просмотрщик» (раздел 5); та запись остаётся такой, какой она написана, как и каждая датированная запись. Без нового вида данных, получателя или разрешения: те же данные кошелька, которые Smart Trader читал и раньше, от самого Steam, и ссылка на сайт, который эта политика уже называет, с тем, что «Открыть на cs2.sh» уже ставит в адрес, поэтому уведомление о данных, с которым вы согласились, остаётся (его версия 23), а дата вступления в силу не меняется.

### 10. Контакт
ggggggdev@gmail.com

Smart Trader — независимый проект. Он не связан с Valve Corporation, не одобрен и не спонсируется ею. Steam и логотип
Steam — товарные знаки и/или зарегистрированные товарные знаки Valve Corporation в США и/или других странах.
