# 📌 Gemini / OpenRouter Image Workflow – Setup Guide

## 1. Requirements
- **n8n** (Cloud or Self-hosted)  
- A valid **Gemini or OpenRouter API Key** (the client will use their own key)  

---

## 2. Importing the Workflow
1. Log into your n8n dashboard.  
2. Open the workflow menu (three dots **…** in the top-right).  
3. Select **Import from File…**.  
4. Upload the provided file: `Gemini_Image_Workflow.json`.  
5. The workflow will appear in your n8n workspace.  

---

## 3. Adding Credentials
1. In the left sidebar, go to **Credentials**.  
2. Create a new credential (Gemini or OpenRouter API Key).  
3. Paste your API Key and save.  
4. Open the workflow, and inside the **HTTP Request node**, select this credential.  

⚠️ **Note:** The developer’s API Key is not included for security reasons. You must add your own.  

---

## 4. Running the Workflow
1. Open the workflow and click **Execute Workflow**.  
2. Enter your desired prompt (single-line, multi-line, with quotes, emojis, etc. – all are supported).  
3. The workflow will send the prompt to the Gemini / OpenRouter API and return a generated image.  

---

## 5. Viewing Execution Logs
- Go to the **Executions** tab to see detailed logs of past runs.  
- This is useful for troubleshooting errors or checking request/response history.  

---

## 6. Troubleshooting
- If no image is generated:  
  - Ensure your API Key (Gemini or OpenRouter) is valid and correctly added.  
  - Verify your internet connection.  
- If the issue persists, please contact the developer for support.  

---

## 📂 Package Contents
- `Gemini_Image_Workflow.json` → Workflow file  
- `README.md` → Setup instructions (this file)  
- `Walkthrough_Video.mp4` → Step-by-step video tutorial (import, credentials, run)  
- *(Optional)* `Sample_Prompts.txt` → Example prompts for quick testing  

---

✅ With this package, you will be able to import, configure, and run the Gemini / OpenRouter Image Workflow seamlessly in your own n8n environment.  
