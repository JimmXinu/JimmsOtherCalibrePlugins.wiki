# Kobo and KOReader

One user's journey.  

I'm now using [KOReader v2025.08](https://github.com/koreader/koreader/releases/tag/v2025.08).  This was originally written for [KOReader v2025.04](https://github.com/koreader/koreader/releases/tag/v2025.04) as helpfully packaged by NiLuJe for [One-Click Install Packages](https://www.mobileread.com/forums/showthread.php?t=314220)

## Motivation:

I bumped the Airplane Mode button on my Kindle Paperwhite(10th) a few weeks ago and got an unwanted, unremovable update.

I assume that update improved something, for someone, somewhere.

But for me, it only introduced new irritations (who thought four *and a quarter* books was a good book list length??) and forceably demonstrated my fundamental lack of control over a device I nominally own.  Plus, with Amazon removing download for USB transfer, I had already lost the ability to manage my Amazon purchased books in Calibre with everything else.

## Kobo

Kobo has been on my radar for years.  10 years ago, I briefly had a Kobo Glo HD. But I sent it back because of how poorly it met my use case.  More on that later.

### Kobo Clara Colour Hardware

I'll be honest--it was the color that sold me on this.  I went looking when the color version was sold out and couldn't justify changing to Kobo BW just for the Kindle annoyance.  But when Colour came back in stock, I was prepared to chance it.

Speaking first purely about the device itself:

**Pros:**
- ~Same size and shape as Kindle Paperwhite(10th)
- Waterproof.  I read in the bathtub.
- Color is cool.
- Tint adjustable back light (meh)
- Button on the back instead of bottom is an improvement

**Cons:**
- Back plastic is surprisingly slippery.  OTOH, it doesn't have the oily dirty appearance my Kindles always have.
- Might be less durable?  Back might be a little loose after dropping it a few times.  I drop ereaders regularly -- Kindle Voyage used to show dinged corners, and Kindle Paperwhite(10th) is unphased.
  - However, Kobo is also designed to be opened.  But I'm not opening it to find out, I don't want to compromise the waterproofing.

### Kobo Native Software AKA "Nickel"

**Pros:**
- UI is very quick and very polished.
- Allows for a lot more customization than Kindle, albeit not in the GUI
  - Sideload only mode
  - NickelMenu, KOReader, etc.
  - Set custom screen save images
- Is still color in epub, some sources said needed kepub for color.  May have meant color highlights?
  
**Cons:**
- Having to update Table of Contents to get updates.
  - This is the deal killer for me.  Yes, the Calibre [Kobo Utilities](https://www.mobileread.com/forums/showthread.php?t=366110) plugin can do it, but it's another, sometimes lengthy, step.  In 2015, I don't believe it was even possible without deleting the book entirely.
- Having to connect, send, disconnect (for Kobo to import), *then* reconnect to update certain metadata
- Can't do initial import of more than ~250-500 books at time without crashing.  And then continuing to crash until they're removed.
- Certain files can cause import failure.
  - I found *one* book in my library that crashed Kobo every time.  Even after converting and editing.  Ended up just deleting it from my library.
- Calibre auto-kepub conversion w/o saving puts in cover image, but not page, which is a problem because:
- Expects first HTML page of kepub to be a cover and applies off-the-screen margins even if it isn't a cover
- Dogear/bookmark only works after using ToC to jump at least once?  
- Kepub conversion / format vs epub.  I just don't see the benefit.
- Setting font size by pinching is imprecise at best and there's no ability to preset favorite sizes.
- Surprising amount of ghosting on the screen  -- while using the keyboard to enter a search for example, each letter key used stays faintly grey.
- Search doesn't include subtitles, still need full plug board title for tags 

I only used Kobo's native software for a few days before the Cons, especially ToC update, grated enough to try KOReader.  Again.  Let me explain.

### KOReader Software:

I tried to get KOReader running on a couple Kindles before ordering the Kobo without success.  One Kindle was too new--that unwanted update blocked the jailbreak; and one was too old--remember when ereaders didn't have touch screens, or built-in lights?  No idea where the two Kindle Voyages I had in between have gone.

Getting KOReader running on Kobo, OTOH, was fairly easy using the [One-Click Kobo Package](https://www.mobileread.com/forums/showthread.php?t=314220).

I'll be honest, the first time I used KOReader, I was even more put off than native Kobo.  The (seemingly) absolute devotion to file directory was a big turn off, along with the absolute crapton of settings, and not initially finding the 'web site style mode' to give me spaces between paragraphs.  I uninstalled it.

But I came back a few days later.

**Pros:**
- Open Source
  - Always a plus.  A very big plus in this case, it turned out.
- *Very* configurable.  
   - **Important tip:** Hidden away under the 'hamburger' (3 horz lines) icon, then Help, is the 'Menu search' feature which is a huge help finding options/settings I know I saw *somewhere*.
   - **Important tip 2:** A number of options will give help text or offer more options if long pressed.
   - Plugin Manager -- Can turn off and effectively remove entire features I don't want to use.
   - Profiles -- Create my own macros and presets and menus, oh my!
   - Gesture Manager allows *significant* customization of the UX.  Mind you, I turned most of the gestures *off*.
- Quick to update from Calibre
- KOReader's Calibre koplugin(a plugin in KOReader, not a Calibre plugin) gives a very useful subset of Calibre metadata search features.
- Color works *almost* as well as native.
  - Kobo Native doesn't show blue links, but KOReader does.
  - Doesn't support CSS text-shadow yet.  OTOH, I didn't even know text-shadow was thing until one story starting to use it; but that was an impetus toward a color device.

**Cons:**
- *Much* slower than Kobo Native at displaying lengthy file browser lists.  OTOH, once inside reader ToC jumps and page turns are fast.  Everything else (initially) is at speeds that remind of 1st Gen Nook.
- Very much wedded to do-it-yourself directory structure book storage.  There are some features to help with users coming from a 'library' POV, but they a bit slow, IMO.
  - Collections - A KOReader can be 'connected' to a directory or directories (including subdirs) to basically be view merging those dirs.  But then trying to arrange that collection by Title or Author took literally +30 *minutes* with 6700 books.
  - Pre-Caching metadata for full library took nearly 2 hours, but improved connected collection performance to 'only' 10s of seconds.
- *Very* configurable / Open Source
  - I love Open Source, but I have to acknowledge we tend to go heavy on customization and feature-rich at the expense of easy-to-figure-out.
- Plugging in USB doesn't wake it up to connect when the device is asleep.  Minor.
- Cached metadata doesn't update automatically if the underlying book is updated.  No problems with ToC, though.
- Initial paragraph display mode for books was indented, no blank between--ie, like books.  I had to find 'Document' (printed page icon) menu > Style tweaks > Paragraphs > Generic web browser paragraph style' to get my preferred appearance.

## Where I Ended Up

After some customization--and some custom code--both in KOReader and Calibre, I have a set up I'm happy with.

I basically avoid the KOReader file manager as much as possible, relying on KOReader's History list and KOReader's Calibre metadata features to find what I want to read.

In past, I used Calibre plugboards to populate each book's title with my own 'new to read' marker (leading 000), word count, and tags.  I kept the 000 marker (I've been using that for 20 years), and word count, but removed tags as redundant.

I also added a new '!000' tag to mirror the '000' in title, but easier to search in KOReader's Calibre metadata.  Admittedly redundant.

I elected not to use KOReader's builtin status feature.

### Calibre Device

Because I'm not using Kobo's native software, the time Calibre's KoboTouch driver spents messing around with Kobo's DB & files is unnecessary.

Worse, Calibre's KoboTouch driver won't even recognize books are on the device until after *Kobo native* has imported it.  So when only using KOReader, new books *never* appear on device to Calibre.

I first disabled KoboTouch and used Calibre's User Defined USB driver, which was an improvement.  Uploads were quick and easy.  Downsides: KOReader cached metadata still don't automatically update when books change, and I didn't have a convenient 'recent updates' list.

I then made my own [KOReader plugin driver](../tree/main/KOReader) extending the User Defined USB driver that deletes each updated book from KOReader's cached metadata DB and updates the History list to also act as a recent updates list.

I based it on User Defined USB for simplicity (I don't need any of the Kobo specific stuff), and in case it's useful to KOReader users on other devices.  Needs to be configured appropriately for the device's Vendor, Product and Revision IDs just like User Defined USB.

### Various Issues Along the Way

#### File Names

In past, I named my ebook files on device `{title:.1}/{title} - {authors:.100}` which worked well enough, except for when title or author changed.  Since I basically never looked for book files on device by name, I decided to switch to `{uid}` instead to avoid issues with title/author changes.

Initially, I was still splitting them into different sub dirs based on the first char of the file name for dir partitioning.  (Not sure why I needed that in past, Calibre Companion maybe?)  While first char when files are named by title gives a reasonable distribution, uid numbers up to 13000 put a very large proportion under '1'.  Split dirs like that is why I was looking at Connected Collections earlier.

Regardless, it seemed to make both Kobo native and KOReader slower than just lumping them all together.  Both Kobo and KOReader seem to be generally better with 6700+ books all in one directory.  Because KOReader creates <filename>.sdr dirs and because of FAT32 limitations, this might have problems around 16k books.

In retrospect, I wished I'd used `{uuid}` instead. `{uid}` is only unique to each library, `{uuid}` is unique globally.

#### KOReader Settings / Features

Manually starting an 'extract and cache book information' took a long time--hours worth.  Is it worth while?  Yes, because it speeds up title/author sorts on the directory or connected collections from tens of minutes to tens of seconds.  _Update:_ After adding `2-reader-filemanager-home.lua`, I basically never open the directory of books, so I only ever did this once.

**Koreader Profiles:** Useful for many, many things.  I used these to create my own menus and preferred 'Small' and 'Large' font presets for reading with and without glasses on.

**Warning:** There's a feature to create a New Profile with 'current book settings'.  That gets ~20 font and appearance settings.  I found it easier to make my own 'Base' appearance Profile that my 'Large' and 'Small' Profiles call first.  Then changes to 'Base' affect both 'Large' and 'Small'.

~~**Warning:** New KOReader 'Profiles' end up at the *bottom* of Action list until after KOReader is restarted, then they appear alphabetically.  I spent a long time baffled why my new Profiles didn't appear to be created.~~  _Update:_ Fixed in KOReader 2025.08.

**Wi-Fi:** Wi-Fi has to be abled in Kobo Native (aka Nickel) before you can turn it on in KOReader.

If you try a Wi-Fi feature such as Calibre connect with Wi-Fi off, KOReader offers to enable it.  *BUT*, if you don't have a network configured, KOReader will just crash and reboot.

You need to long press the Wi-fi connection menu item to choose a Wi-Fi network.

**SmartDevice / Calibre Connect**: SmartDevice directory metadata is not 100% same as what Calibre writes over USB because it's KOReader writing it.  I couldn't reliably use both USB and SmartDevice on the same directory.

SmartDevice is nice in that it runs in the background and can upload to the device while still reading.

I chose not to use SmartDevice because it requires a shared network between the device and Calibre on computer.  My cell phone hotspot and most public Wi-Fis do not allow that.

#### Returning to Kobo Native from KOReader

I don't expect to want to, but I did test it a little.  It looks like if I ever wanted to, I could:
1. Boot back to Kobo native, let it find and import all the books it hasn't seen before
1. Switch Calibre back to KoboTouch device driver and Kobo Utilities plugin and do the necessary ToC etc updates.

### KOReader Code Patches

KOReader offers a couple different levels of code customization, patches for small customizations and koplugins for major features.

I found / created a [few patches](../tree/main/KOReader/patches) to tweak KOReader behavior a bit:

- `2-ignore-bottommenu-tap.lua`
  - Don't open bottom menu on tap, only swipe up from bottom.  I was getting that menu *all the time* while trying to page turn.
  - I lost where I found this one, but I didn't write it.
- `2-booklist-updown-swipes.lua`
  - Make lists (History, Calibre tags lists, etc, etc) do next/prev page on swipe up/down.  Honestly no idea why it's not the default -- right/left swipes do.
- `2-bookstatus-chap-tags.lua`
  - Change Book status screen to show current chapter and tags instead of star ratings, review box and reading/finished 'status'.  More work than it was worth, honestly.  I just wanted title and current chapter at the same time.
- `2-calibre-caseinsens-lists.lua`
  - Order Calibre titles/tags/etc lists case-insensitively.  Otherwise authors starting with Dog vs dog are miles apart, for example.
- `2-reader-filemanager-home.lua`
  - When leaving Reader by tapping File Manager icon, always go to File Manager's Home instead of where current document lives.  I have FM's Home set to an empty directory which opens instantly vs the several-to-tens-of-seconds opening my Calibre directory takes.
- `2-statistics-with-uuid-key.lua`
  - Patch Statistics to key by calibre:uuid before title/authors/md5 and account for my idiosyncratic titles.
  - **Warning:** This patch is **not** a simple drop-in, it requires a change to the statistics DB.

`2-statistics-with-uuid-key.lua` merits a bit more explanation.

The Statistics koplugin is pretty cool, tracking my reading by time and book.  Mind you, I would turn this off immediately in Kindle; Amazon doesn't need any more data on me.  But limited to just my own device, it's neat to see.

But because KOReader users historically rename files and/or move them in directories, Statistics koplugin indexes by Title, Authors and 'Partial MD5'.

Because I put 000 'new' markers and word count in book titles, initially my statistics were a mess.  Every update was considered a new, different book.  And the Partial MD5 hash (which is a clever bit of work around to try and make an MD5 hash of a file that will not see changes caused by PDF notes and such), was also impacted by my books' updates... sometimes.

So my `2-statistics-with-uuid-key.lua` patch does two related, but somewhat separate things:
1. It uses a new table I added to the statistics DB to key Calibre's uuid identifier (example: `calibre:db2e5387-0ba6-49b8-8af7-8818a4922b56`) to stat's existing book table.  Now title/authors/md5 changes don't matter, except for display.
1. It removes my personal leading 000 new book markers and trailing word counts from the title before searching, updating or inserting in the stats DB.

### KOReader Style Tweaks

Lastly, I found a couple consistently 'wrong' HTML renderings that I fixed using KOReader's ability to add your own Style Tweaks.

Background color style on `<span>` tags was not being inherited by nested inline tags such as `<i>`, `<b>`, or even other `<span>` tags.  I was all ready to report it as a bug when I found that arguably by standard it's correct for inline tags not to automatically inherit everything.

But it also meant I could fix with CSS by explicitly telling all tags to inherit `background-color`.  I might need more some day, but that's all the only setting so far I need it for.
```
* {
    background-color:inherit;
}
```

Second, stories from SB/SV/etc with quoted text blocks were being indented way more than I saw with the same source HTML in other readers.  Rather than try to fix all my existing epubs, I again fixed it in style tweak CSS:
```
blockquote blockquote.bbCodeBlock-expandContent {
    margin-block-start: 0;
    margin-block-end: 0;
    margin-inline-start: 0em;
    margin-inline-end: 0em;
    margin: 0;
}
```

My [styletweaks](../tree/main/KOReader/styletweaks)
