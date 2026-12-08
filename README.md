# AI-Job-Hunter-n8n
# 🚀 AI Job Hunter - Automated Job Search & Alert System

## 📌 About the Project
Finding entry-level developer jobs (especially in the MERN stack and AI space) can be incredibly time-consuming. You end up scrolling through hundreds of irrelevant listings every day. 

I built this **AI Job Hunter** using **n8n** to automate the entire discovery process. It runs on a schedule, fetches fresh job listings from the Adzuna API, filters them using custom JavaScript logic, and sends the best matches directly to my Telegram. 

## ⚙️ How It Works
The workflow is designed to be fully automated and runs on a daily schedule:

1. **Schedule Trigger:** Kicks off the workflow automatically at 6:00 AM IST.
2. **Data Collection:** Makes an HTTP GET request to the Adzuna API, searching for MERN/Full Stack roles in India.
3. **Data Parsing:** Uses the `Split Out` node to break down the JSON array into individual job objects.
4. **Smart Filtering (The Brains):** A custom JavaScript Code node processes every job. It:
   - Checks the job title and description for relevant keywords (MERN, React, Node, AI, Python, etc.).
   - Excludes senior-level roles (filters out keywords like "Senior", "Lead", "Manager").
   - Formats the data into a clean Markdown message.
5. **Telegram Notification:** Sends the formatted job alert directly to my phone, including a direct "Apply Here" link.

## 🛠️ Tech Stack & Skills Used
- **Automation:** n8n
- **Scripting:** JavaScript (Node.js environment within n8n)
- **APIs:** Adzuna Job Search API, Telegram Bot API
- **Data Handling:** JSON parsing, array manipulation, and filtering logic.

## 🚀 How to Use This Workflow
If you want to use this workflow, follow these steps:

1. **Download the Workflow:** Download the `.json` file from this repository.
2. **Import to n8n:** Open your n8n instance, create a new workflow, and click the top-right menu to "Import from File". Select the downloaded JSON.
3. **Set Up Adzuna API:**
   - Go to [developer.adzuna.com](https://developer.adzuna.com/) and register for a free account.
   - Get your `app_id` and `app_key`.
   - Open the **HTTP Request** node in the workflow and replace `YOUR_ADZUNA_ID` and `YOUR_ADZUNA_KEY` with your actual credentials.
4. **Set Up Telegram:**
   - Create a Telegram bot via [BotFather](https://t.me/botfather) and get the Bot Token.
   - Get your personal Chat ID.
   - Open the **Telegram** node, create a new credential using your Bot Token, and paste your Chat ID into the Chat ID field.
5. **Execute:** Click "Execute Workflow" to test it, and activate the Schedule Trigger when you're ready to automate it!

*Note: All API keys and personal Chat IDs in this repository have been removed for security. You must use your own.*

## 🔒 Security Note
No sensitive API keys or Telegram tokens are stored in this repository. All credentials are securely managed by the n8n credential manager.

## 📬 Contact
If you have any questions about this workflow or want to connect, feel free to reach out!
- **LinkedIn:** https://www.linkedin.com/in/jayasankarbollam/
- **Email:** jayasankarbollam08@gmail.com
