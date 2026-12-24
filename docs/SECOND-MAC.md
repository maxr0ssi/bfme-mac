# Setting up a second Mac from yours

This is how I set up my brother's Mac so we can play LAN together. You both need to own the games.
They're Windows games, but this repo runs them on a Mac, so neither of you needs a PC.

The games themselves are not on GitHub. The easiest way is to copy your installed games to the other
Mac. Then it has exactly what you have: the same game version, the new buildings, heroes and
Create-a-Hero parts. LAN games need that.

## Check the second Mac first

Apple menu → About This Mac:

- **Chip** must say Apple M1 or newer. An Intel Mac won't work.
- **macOS** must be 14.6 or newer. Update it if it isn't.
- It needs about 20 GB free.

## On your Mac

1. Play a skirmish first, so you know it all works.
2. Copy these to a USB drive, or AirDrop them (about 15 GB). They're all inside your `bfme-mac` folder:

   ```
   prefixes/w10/drive_c/Program Files (x86)/Electronic Arts/BFME2
   prefixes/w10/drive_c/Program Files (x86)/Electronic Arts/RotWK
   downloads/Template-1.0.18.tar.xz
   ```

   The last one is part of Wine. Its download page has taken it down, so the installer can't fetch it.

## On the second Mac

Make a folder called `Games` in your home folder and put the three things in it. Then open Terminal
and run these one at a time.

1. Apple's Rosetta, which runs Intel programs:

   ```sh
   softwareupdate --install-rosetta --agree-to-license
   ```

2. The command line tools. A window pops up: click Install and wait until it finishes.

   ```sh
   xcode-select --install
   ```

3. This repo:

   ```sh
   cd ~ && git clone https://github.com/maxr0ssi/bfme-mac.git && cd bfme-mac
   ```

4. The Wine file from your Mac:

   ```sh
   mkdir -p downloads && cp ~/Games/Template-1.0.18.tar.xz downloads/
   ```

5. Install. It takes a few minutes.

   ```sh
   scripts/install.sh --bfme2 ~/Games/BFME2 --rotwk ~/Games/RotWK
   ```

   When it asks for CD keys, press Enter and it makes one. Each Mac needs its own key. If it asks about
   new buildings, press Enter for no. They're already in the folders you copied.

When it says Done, the `Games` folder can go.

## Playing

Open **Rise of the Witch-king** from Applications. If macOS asks for permission, allow it. `Esc` skips
the intro. Start with a skirmish against the computer before trying LAN.

- **Same Wi-Fi:** Multiplayer → LAN on both Macs. One hosts, the other joins.
- **Over the internet:** set up ZeroTier first, as in
  [MULTIPLAYER.md](../MULTIPLAYER.md#virtual-lan-over-the-internet-zerotier).
- **Mouse stuck after switching apps:** press Ctrl+Option+R.
- **Nothing happens when you open it:** run `scripts/play-rotwk.sh` in Terminal from the `bfme-mac`
  folder, then send the newest file in `logs/`.

More keys and settings: [PLAYING.md](PLAYING.md).

## Check that both Macs match

Run this in the `bfme-mac` folder on both Macs. The lists must be the same, or you get a "mismatch"
error when joining, or the game drifts out of sync:

```sh
cd "prefixes/w10/drive_c/Program Files (x86)/Electronic Arts/RotWK" && shasum *sagekit-*.big lang/*sagekit*.big asset.dat ../BFME2/asset.dat '!!!!!!!!!!group-pack.big' dinput8.dll gamepatch.ini
```

## After you change anything

Whenever you install new art or a new game patch on your Mac, the other Mac needs the same files
again. Copy these from your RotWK folder to the same place in theirs, then run the check above:

- every file with `sagekit` in its name, including the one in `lang`
- `asset.dat` and `!!!!!!!!!!group-pack.big`
- `dinput8.dll` and `gamepatch.ini`
- `asset.dat` from your BFME2 folder too, into their BFME2 folder

## On a smaller Mac

A 13" M1 MacBook runs it fine. To keep it smooth:

- Leave Retina off. The installer does this by default.
- Plug it in and turn Low Power Mode off.
- With 8 GB of memory, close the browser before playing.
- If big battles stutter, lower Detail in the game's Options. It only changes your own screen, so
  the other player can stay on UltraHigh.
