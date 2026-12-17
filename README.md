# Minimal Firefox

A clean, distraction-free dark setup for Firefox.

| Before (Default Firefox) | After (Minimal Firefox) |
| :---: | :---: |
| ![Before](./before.png) | ![After](./preview.png) |

## What This Does
- **Removes clutter:** Hides the sidebar button, bookmarks bar, VPN icon, and extra toolbar buttons[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span).
- **Cleaner address bar:** Expands the search/URL bar across the top without extra borders[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).
- **Distraction-free New Tab:** Removes news articles, sponsored links, and widgets[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

## Step 1: Download the File
1. Click on **`userChrome.css`** in the file list above.
2. Click the **Download raw file** button (the downward arrow icon in the top-right corner of the file viewer) to save `userChrome.css` to your computer.

## Step 2: Install the Theme (Optional)
- Install **[Theme Name](https://addons.mozilla.org/en-US/firefox/addon/...)** for the matching dark color palette[span_6](start_span)[span_6](end_span).

## Step 3: Enable Custom Styles in Firefox
1. Open a new tab in Firefox, type `about:config` into the address bar, and press **Enter**.
2. Click **Accept the Risk and Continue** if a warning appears.
3. Paste `toolkit.legacyUserProfileCustomizations.stylesheets` into the search bar.
4. Double-click the result (or click the toggle button on the right) so its value changes from `false` to **`true`**.

## Step 4: Add the File to Your Profile Folder
1. Open a new tab, type `about:support`, and press **Enter**.
2. Look for **Profile Folder** in the table and click **Open Folder** (Windows/Linux) or **Show in Finder** (Mac).
3. Inside the folder that opens, create a new folder named **`chrome`** (all lowercase).
4. Move the downloaded `userChrome.css` file into that `chrome` folder.
5. Completely quit and reopen Firefox.
