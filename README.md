# OakLeaf

A personal finance tracker: put your money into bins, then log what comes in and goes out of each one. It is a single HTML file with no server, no account and no internet connection.

![OakLeaf showing a month of example transactions sorted into bins](media/screenshot-top.png)

*The screenshots use made-up example data.*

## Running it

Open `OakLeaf.html` in **Chrome or Edge**, on macOS or Windows. To open it quickly, drag it to the Dock (Mac) or pin a shortcut to the taskbar (Windows).

On first launch, enter how much is in your first account, then choose where your data goes:

- **Create data file…** saves everything to a `.json` file you pick, such as `oakleaf.json`, after every change. This needs Chrome or Edge.
- **Keep it in this browser** uses the browser's own storage. This works in any browser, including Safari and Firefox, but clearing browser data deletes it, so use **Export backup** regularly.

Each time the app starts, Chrome or Edge asks once for permission to open the data file.

### Giving the file the OakLeaf icon

An HTML file always shows your browser's icon, but you can set a custom one on your own computer. Git doesn't keep custom icons, so after a clone you have to set it again.

- **Mac:** open `icons/app-icon.png` in Preview, press ⌘A then ⌘C. In Finder, select `OakLeaf.html`, press ⌘I, click the small icon at the top left of the Info window and press ⌘V.
- **Windows:** right-click `OakLeaf.html` › Show more options › Create shortcut. Right-click the shortcut › Properties › Change Icon… › Browse, and pick `icons/app-icon.ico`. Keep the shortcut on your desktop or pin it to Start.

## Try it with example data

`docs/demo-data.json` holds a month of made-up transactions: six bins, a freelance payment split across three of them, and repeating payments for rent, bills and a gym membership. To look around without entering anything, open the app, choose **Import a backup** and pick that file. Importing replaces whatever the app has open, including a data file it's saving to, so try the example before you start, or **Export backup** first. When you're ready for your own data, use **Open another file** or **Save to a file** to start a fresh one.

| | |
|---|---|
| ![Adding money out, with the amount in a large box](media/screenshot-money-out.png) | ![Dark mode](media/screenshot-dark.png) |
| Adding money out | Dark mode |

## Where your data lives

- **File mode:** only in the file you chose. Keep it in a folder that isn't synced if you want it fully local. Putting it in iCloud Drive or OneDrive gives you a cloud backup.
- **Browser mode:** in that browser's storage, on that computer.

The app never connects to the internet.

## Using it on another computer

Copy or clone this folder, open the HTML file and choose **Open data file…** for your existing `oakleaf.json`, or **Import a backup**. Two computers don't sync with each other: if you use both, keep one data file in a synced folder and don't have it open in both at the same time.

## Keep your data out of git

`.gitignore` excludes `oakleaf*.json` and `finances*.json`, so your data file and backups stay out of the repository if they're in this folder. It's safest to keep the data file outside the project folder altogether, especially if the repository is public.

## Customizing

The top of the script in `OakLeaf.html` has a short "customize here" block:

- `APP_NAME`, `VERSION`, `RELEASE_YEAR`, `AUTHOR`: shown in the sidebar, the tab title and the footer.
- `LOGO_SRC`: the logo at the top and on the start screen, also used as the tab icon. It points to `icons/app-icon.png`, so keep the `icons` folder next to `OakLeaf.html`. To use another image, put it in the folder and change the path here. If the image can't be found, the app simply shows no logo.
- `ICON_FILE`: to use your own tab icon instead, put an image such as `icon.png` next to the HTML file and write its name here.
- `ACCENT`: the color of the buttons and links, deep teal by default. The comment next to it gives a matte gold. Pick a dark shade so the white text on the buttons stays readable.
- `CURRENCIES`: the list offered in the currency menu. "Other…" accepts any code or symbol.

The currency can also be changed in the app, under **Settings**. That only changes the label next to amounts and doesn't convert anything.

## How it works

The screen has these parts:

1. **Account tabs.** One tab per account; add one with **+ Account**.
2. **Tiles:** the **Total** of the account, then one tile per bin with its amount. **Unsorted** holds money that isn't in a bin yet, and only shows when it isn't zero. Click a tile to see only that bin's transactions; click it again to see everything.
3. **The month**, with arrows to go back and forward: what came in, what went out, transfers, and the change in the total, then a **By bin** table of what came in and went out of each bin. When a bin is selected, the totals are for that bin.
4. **Repeating payments** for that month, if you have any.
5. **That month's transactions**, newest first. Each shows its title, who it was from or to, the amount, and the bin. Click one to edit or delete it.

In every account, the bins plus Unsorted always add up to the Total.

- **Hide amounts:** for privacy, **Hide amounts** next to the account tabs replaces the amounts on the tiles and tabs with dots. Click **Show amounts** to bring them back. The setting is remembered in that browser.
- **Changing the order of bins:** drag a tile left or right, or pick its position in **Edit bin**.
- **New bin:** give it a name and, if you like, an amount to put in now, taken from Unsorted.
- **Saved names:** the From / To box suggests names from your saved list, such as your supermarket or gym. When you type a new name, tick **Save to your list** to keep it. Manage the list with **Edit list** next to the box, or **Saved names** at the bottom of the page.
- **Money in:** a title, who paid you, the amount, and the bin it goes into. You can also split it across several bins; whatever you don't assign stays Unsorted.
- **Money out:** a title, who you paid, the amount, and the bin it comes out of. A bin can go below zero, and its amount then shows in red.
- **Move:** shift money from one bin to another. Between two accounts with the same currency it's a transfer, and both totals change.
- **Repeating payments (optional):** in a bin's settings, add bills or memberships with an amount, a due day, a start month and an optional end month. In the months they run, they appear above the transactions with a tick box. Ticking one records the payment from that bin, and unticking removes it. A ticked payment stays in view for a few seconds, then folds into a collapsed **Paid** line; open that line to untick one. The payment itself appears in that month's transactions. Next month it shows again, unticked. To tick a payment for an earlier month, go back to that month first; it's then dated on its due day. If the real amount was different, click the payment in the list and change it.

## Opening older data

Data files and backups from earlier test builds open as they are, with the same balances. Envelopes and budgets become bins, and Unassigned becomes Unsorted. Monthly targets aren't shown any more but stay in the file. Bank adjustments from earlier versions show as "Correction". Export a backup first if you want to keep the old file as it was.
