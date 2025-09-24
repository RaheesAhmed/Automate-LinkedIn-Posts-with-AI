# 🤖 Automate LinkedIn Posts with AI  
> An n8n workflow that pulls today’s draft from a Notion database, lets OpenAI polish the copy, grabs the attached image, and publishes everything to LinkedIn—then marks the post “Done”.

---

## 📌 What it does (TL;DR)
1. Runs every day at 15:00 (3 PM) via the built-in **Schedule Trigger**.  
2. Queries a Notion database for rows whose **Date** column equals today.  
3. Extracts the full post text + image URL from the Notion page.  
4. Sends the raw text to an **OpenAI Assistant** that rewrites it for maximum LinkedIn engagement (paragraph breaks, emojis, lists, etc.).  
5. Downloads the featured image.  
6. Combines the polished text + image into a single payload.  
7. Publishes the post to LinkedIn under the authenticated account.  
8. Updates the Notion row **Status** to “Done” so it never gets posted twice.

---

## 🧰 Prerequisites
| Tool | Required scopes / notes |
|------|-------------------------|
| **n8n** | ≥ 1.0 (Docker, desktop, or cloud) |
| **Notion integration** | Share your database with the internal integration and give it “Read content” & “Update content” capabilities. |
| **OpenAI** | An API key + a custom Assistant (ID: `asst_J1KuOx5wTLrjEHuy5q94jEgh` in the template). |
| **LinkedIn** | Create a “Community Management” app and authenticate the node inside n8n. |

---

## 🗂️ Notion table layout
| Column | Type | Purpose |
|--------|------|---------|
| **Name** | Title | Whatever you want—used as the page title. |
| **Date** | Date | Controls when the post goes live. Format: `YYYY-MM-DD`. |
| **Status** | Select | `Ready` ➜ workflow picks it up. `Done` ✄ workflow skips it. |
| **Image** | Files & media | Paste or upload the image you want in the LinkedIn post. |

> ⚠️ The workflow expects **exactly one row per day**.  
> If multiple rows match today’s date, only the first one will be processed.

---

## 🚀 Quick start
1. Fork / clone this repo.  
2. Import `Automate_LinkedIn_Posts_with_AI.json` into your n8n canvas (Settings → Import).  
3. Fill in the credentials:  
   - Notion OAuth2 or internal token  
   - OpenAI API key  
   - LinkedIn “Community Management” OAuth2  
4. Update the **Assistant ID** in the “Reformat Post Text” node if you created your own.  
5. Toggle the workflow **Active**.  
6. Create a Notion row with today’s date and Status = `Ready`.  
7. Wait for 15:00… or hit “Execute Workflow” to test immediately.

---

## 🏗️ Node-by-node map
```mermaid
graph LR
    A[Schedule Trigger<br>15:00 daily] --> B[query entries from<br>Notion table for today]
    B --> C[get all content<br>from post page]
    C --> D[Pull together all<br>text blocks + image]
    D --> E[Reformat Post Text<br>OpenAI Assistant]
    D --> F[Fetch image<br>from post]
    E & F --> G[Combine text+image]
    G --> H[Post on LinkedIn]
    H --> I[Set post status to "Done"]
```

---

## 🎛️ Customization ideas
| Goal | How |
|------|-----|
| **Change posting time** | Edit the **Schedule Trigger** → Rule → Interval → triggerAtHour. |
| **Add hashtag suggestions** | Modify the OpenAI prompt to append 3-5 relevant hashtags. |
| **Cross-post to Twitter** | Duplicate the LinkedIn node and swap in the X (Twitter) node. |
| **Queue multiple posts/day** | Remove the “equals today” filter and add a second condition: `Status = Ready`. Then schedule the workflow to run hourly. |

---

## 🐛 Troubleshooting
| Symptom | Fix |
|---------|-----|
| “No data found in Notion” | Check the **Date** format (must match `yyyy/mM/dd` as in the node). |
| LinkedIn post lacks image | Ensure the Notion **Image** column is populated and publicly accessible (S3, Imgur, etc.). |
| OpenAI returns empty string | Increase max_tokens or tweak the prompt in the “Reformat Post Text” node. |
| Notion 403 error | Re-share the database with your integration and make sure URL & token are correct. |

---

## 📄 License
MIT — do whatever you want, just don’t blame me if your post goes viral.

---

## 🤝 Contributing
PR’s welcome!  
- Add more social platforms.  
- Build a “preview” mode that DM’s you the final post before it goes live.  
- Convert the workflow to a reusable n8n template with variables.

---

Made with ☕ & n8n
