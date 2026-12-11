# Privacy Policy for transcribe

**Last Updated:** December 11, 2026

This Privacy Policy explains how the **transcribe** Discord bot ("the Bot", Application ID: `1455788559104737280`) collects, processes, and protects data when used on Discord.

## 1. Data We Access and Process
To perform its core functionality, the Bot accesses the following data **only when triggered** in a text channel:
* **Message Content & References:** The Bot reads message content solely to detect the command prefix (`*transcribe`), respond to keyword mentions, and locate replied-to messages containing audio attachments.
* **Audio Attachments:** When a user executes `*transcribe` or `/transcribe`, the Bot temporarily downloads the referenced audio file (`.mp3`, `.wav`, `.ogg`, `.m4a`, `.webm`) to process it.
* **Server Configuration:** Basic server permissions (such as verifying Administrator status for `/setprefix`).

## 2. How Data Is Processed (Third-Party Services)
* Audio files are sent securely via HTTPS to **Groq's Audio Transcription API** (`whisper-large-v3` model) strictly for the purpose of generating the text transcription.
* Transcribed text is posted back into the originating Discord channel and is **not** logged or saved in any external database by the Bot.

## 3. Data Storage and Retention
* **Zero Persistent Storage:** The Bot does not use a database to store user messages, user IDs, server IDs, or transcription history.
* **Immediate Deletion:** Temporary audio files downloaded to the host server during processing are permanently deleted immediately after the transcription is completed or if an error occurs.

## 4. Data Sharing and Selling
We do not sell, rent, trade, or share user data or message contents with any third parties for advertising, analytics, or AI model training purposes. Data is only transmitted to Groq's API as strictly necessary to fulfill the user's transcription request.

## 5. User Rights and Data Removal
Because the Bot does not store persistent personal data, no user records are retained. Server administrators can revoke the Bot's access at any time by kicking the Bot from their server.

## 6. Contact
If you have any questions regarding privacy or data handling, please contact the developer through Discord or via this GitHub repository.