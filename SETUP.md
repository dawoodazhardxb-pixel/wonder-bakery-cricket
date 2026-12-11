# Wonder Bakery Cricket 2026: website setup

This folder is the whole website. It runs on any phone or laptop browser and has no link to Claude.
Scores are stored in a free Google Firebase database. Viewers see every ball live, and only the scorer login can change scores.

## 1. Create the free database (about 10 minutes)
1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project**, name it `wonder-bakery-cricket`, and turn Google Analytics off.
3. Left menu: **Build > Realtime Database > Create database**. Pick a location (Singapore is closest to Dubai), choose **Start in locked mode**.
4. Open the **Rules** tab, delete what is there, paste the text of `database.rules.json`, check the scorer and master emails in it are yours (all lower case), then **Publish**.
5. Left menu: **Build > Authentication > Get started > Email/Password**, switch it on, **Save**.
6. **Users** tab > **Add user**: type the scorer email and a strong password (letters, numbers and symbols all work). This is the scorer password.
7. Click the gear > **Project settings**. Under **Your apps**, click the `</>` (Web) button, name it `scoreboard`, and register it. Copy the `apiKey` value it shows.
8. Back in **Realtime Database > Data**, copy the database address at the top (it starts with `https://` and ends in `firebasedatabase.app` or `firebaseio.com`).

## 2. Fill in config.js
Open `config.js` in Notepad (or TextEdit) and paste the database address, the apiKey and the scorer email between the quotes. Save.
(The apiKey and address are not secret; they are visible in every Firebase website. Keep only the password private.)

## 3. Put the website online (free)
1. Go to https://app.netlify.com/drop and sign up free.
2. Drag this whole folder onto the page. In a few seconds you get a link like `https://something.netlify.app`.
3. Optional: **Site configuration > Change site name** to get `https://wonderbakery-cricket.netlify.app`.
4. To update the site later, open the site in Netlify, go to **Deploys**, and drag the folder again.

## 4. Use it
- **Viewers:** send the plain link on WhatsApp. It works on any phone or laptop.
- **Scorer:** open the link with `#scorer` at the end (for example `https://wonderbakery-cricket.netlify.app/#scorer`) and log in with the scorer email and password. The device stays logged in until you press **Lock**.
- **Master (hidden):** open the link with `#master` at the end and log in with `master@wonder-bakery-cricket.firebaseapp.com`. Master is not shown to viewers or the scorer. Only master can change the scorer password (Master tab), change its own password, edit teams and players, change a started match's Playing XI (Scorer > Fix mistakes) and reset all data.
- Each match starts with each team's Playing XI (11 of 13) picked on the Scorer tab.
- Passwords can also be reset in Firebase > Authentication > Users.
- If the internet drops, scoring keeps working on the scorer's phone and the balls are sent when it reconnects.
