# Opening Dimple for the first time

Dimple is an early build, sent to a few people. Apple hasn't reviewed it yet, so your Mac will stop it the first time and ask you to approve it. You do this once.

## Steps

1. Double-click the `Dimple` disk image you were sent. Drag **Dimple** onto **Applications**.
2. Open **Dimple** from your Applications folder. A message appears saying it **can't be opened** because Apple can't check it. Press **Done** (not "Move to Trash").
3. Open **System Settings → Privacy & Security**. Scroll down to **Security**. You'll see "Dimple was blocked to protect your Mac."
4. Press **Open Anyway**. Enter your Mac password or use Touch ID, then press **Open Anyway** again.
5. Dimple opens. From now on it opens normally.

If **Open Anyway** doesn't appear, open **Terminal** and paste this, then try step 2 again:

```
xattr -cr /Applications/Dimple.app
```

## Good to know

- **Why the warning:** it's because the build isn't from the App Store and hasn't been checked by Apple, not because something is wrong with your Mac. Only install it if you got it directly from the person who made it.
- **Updates:** there is no automatic update yet. You'll be sent a new file when there's a fix.
- **After installing a newer file,** your Mac may ask for your Mac password once, saying Dimple wants to use something stored in your keychain. It is Dimple reading the AI key you saved. Type your Mac password and press **Always Allow**.
- **Your data:** Dimple asks once whether you want to share anonymous counts (how often it's used, whether runs worked). The answer is your choice and can be changed in Settings → Privacy. It never sends the pages you visit, what you type, or your results.
- **Problems:** press **Settings → Help** and use **Send report**, or write to the address in that screen.
- **To remove it:** drag Dimple from Applications to the Bin.
