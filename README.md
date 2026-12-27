# CF Friends

CF Friends is a Chrome extension that helps you follow your Codeforces friends.

## What it does

- Shows your friends, avatars, ranks, ratings, and last-seen status.
- Shows which friends are currently online.
- Search for a friend.
- Sort friends by:
  - Last seen
  - Rating
  - Online only
- Mark favorite friends with a star.
- Open a friend's Codeforces profile.
- Show the number of online friends on the extension icon.
- Friend groups:
  - Create custom groups of friends.
  - Add or remove friends from one or more groups.
  - Filter friends using the group selector.
  - Edit the selected group or delete it directly from the groups bar.
  - After deletion, undo the action or dismiss the confirmation with **Skip**.
  - Deletion confirmations automatically disappear after a 5-second countdown.

## Download and install

1. Download this repository from GitHub as ZIP.
2. Extract the downloaded ZIP.
3. Open Chrome and go to `chrome://extensions`.
4. Turn on **Developer mode**.
5. Click **Load unpacked**.
6. Select the extracted [Chrome](./Chrome) folder.

Pin CF Friends from the Extensions menu if you want to find it quickly.

## Add your Codeforces API credentials

1. Sign in to [Codeforces](https://codeforces.com).
2. Open [API settings](https://codeforces.com/settings/api).
3. Copy your **API Key** and **API Secret**.
4. Open CF Friends.
5. Enter both values and click **Save and Run**.

Keep your API Secret private. Do not share it or upload it to GitHub.

## Use the extension

- Use **Refresh** to update friends.
- Use **Settings** to change API credentials.
- Click a star to add or remove a favorite.
- Click a friend card to open their Codeforces profile.

## Keyboard shortcut

The default shortcut is `Alt+Shift+L`.

If it does not work:

1. Open `chrome://extensions/shortcuts`.
2. Find CF Friends.
3. Assign or change the shortcut.

## If friends do not load

- Check your API Key and API Secret.
- Check your internet connection.
- Open the extension and try Refresh again.
- Make sure Codeforces API is working.

## Privacy

The extension stores your API credentials and favorites locally in Chrome. API requests are sent to Codeforces. The developer does not receive or collect these credentials through the extension.
