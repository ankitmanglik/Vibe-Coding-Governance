# Glossary (plain English)

| Word | What it means |
|---|---|
| **Agent** | An AI that doesn't just answer but *does* things: runs commands, edits files, calls services. |
| **API** | A way for one program to talk to another (for example, your app asking an email service to send a message). |
| **Secret key / access token** | A private credential. Never display the value or paste it into chat. |
| **Public key used by an app** | A key explicitly meant for public use. Check which data the service will release or change. |
| **Authentication** | Checking *who* someone is (logging in). |
| **Authorization** | Checking *what* someone is allowed to see or do. |
| **Backup** | A separate copy you can restore from if the original is lost. |
| **BOLA** | A bug where changing an ID (for example in a web address) lets you see someone else's data. |
| **Browser / client / front end** | The part of an app that runs on the user's device. Anything here is visible to anyone. |
| **Cache** | A saved copy of a page kept to make things faster. If set up wrongly, it can show one person's page to someone else. |
| **Checkpoint / commit** | A saved version of the files included. Keep separate backups of records and uploads. |
| **CLAUDE.md** | A file in your project that Claude Code reads at the start of every session: a good place for your rules. |
| **CSRF** | A trick where another website makes your logged-in browser do something without you knowing. |
| **Database** | Where an app stores its information (users, orders, messages). |
| **Deploy** | Put your app online so others can use it. |
| **Dev / development** | An isolated practice copy. Confirm its database, files and external services are separate. |
| **Diff** | A view showing exactly what changed between two versions. |
| **Environment variable / .env** | Settings kept outside code. Keep secret files private and out of version history. Ignoring an already saved file does not remove it from earlier copies. |
| **Git / GitHub** | Git is the undo history for your project; GitHub is a website that stores a copy of it online. |
| **`.gitignore`** | A list of files Git should never save (like your `.env` secrets file). |
| **Hook** | A small safety program that runs automatically before the AI does something, and can stop it. |
| **Load test** | Pretending lots of people use the app at once, to see if it copes. Run it on a practice copy, never the live app. |
| **Loop** | Code that repeats. A broken loop can repeat forever. |
| **Migration** | A change to how the database is laid out (adding a column, renaming a table). Try it on a practice copy first. |
| **Package / library** | Ready-made code your project borrows. Some AI-suggested packages are fake. |
| **Production / prod** | The real, live version that real people use. |
| **Rate limit** | A cap on how often something can happen (for example, 5 login attempts per minute). |
| **Release** | The version you let people use. Give it a name or number so you can tell which version was checked. |
| **Repository / repo** | The folder holding all your project's files and history. |
| **Retention** | How long you keep data before deleting it. |
| **RLS (Row Level Security)** | A database setting that shows each person only their own rows of data. |
| **Rollback** | Returning to a working version of the app. Records may need a separate restore. On a [first launch](first-launch.md), practise how you will carry on without the app. |
| **Security headers** | Settings your web server sends that tell browsers to apply extra protections. A reviewer sets these. |
| **Server / back end** | The part of an app that runs on a computer you control, out of sight of users. Security checks belong here. |
| **Sign-off** | A dated decision naming the person who checked a particular version, the evidence and the result. A signed review can still say “Hold”. |
| **Skill (Claude)** | A packaged set of instructions that teaches Claude how to do a specific job. |
| **Staging** | A copy of the live app, with practice data, used for a final check before changes go live. |
| **Storage bucket** | An online folder where an app keeps uploaded files. It should be private unless the files are meant for everyone. |
| **Terraform** | A tool that creates and destroys cloud infrastructure from files. Powerful and dangerous. |
| **Test inbox** | A tray that catches practice messages. Real delivery is switched off. You can see the message without sending it to a customer. |
| **Timeout** | How long the app waits for another service before giving up. |
| **Vibe coding** | Building software by describing what you want to an AI, often without reading the code it writes. |
| **Webhook** | A message another service sends to your app automatically, such as "this customer just paid". |
