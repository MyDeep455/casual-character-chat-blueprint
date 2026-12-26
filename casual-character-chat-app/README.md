# Casual Character Chat

Casual Character Chat is a free, private, fully local AI character chat app — no installation, no account, no cloud. Everything runs directly in your browser.

Create your own AI characters, start role-playing chats, and keep full control of your data. All conversations and settings are stored in your browser's local storage and never leave your device. API calls go straight from your browser to your chosen AI provider — no middleman, no server of its own.

---

### 🚀 Quick Start

1. **Download** — Click the green **<> Code** button above and select **Download ZIP**, then extract it.
2. **Open the app** — On **desktop**: double-click `index.html`. On **mobile**: open the **standalone HTML file** instead (or use a live server app), as smartphones block linked CSS/scripts when opening HTML files directly.
3. **Add your API key** — In the app, click **Settings** and paste your API key from a provider - e.g., [OpenRouter](https://openrouter.ai). Done!

---

### A Note on Your Data & Privacy

Your privacy is paramount. All of your data (including every character you create, all your chat histories, images, and your personal settings) is stored directly on your computer inside your browser's secure **IndexedDB** database. This means your data remains entirely on your device, is preserved even after you close the browser tab, and can never be accessed by anyone else.

All API calls go directly from your browser to your chosen AI provider — no intermediary server is involved in this version of the app.

---

## Bug Reports & Suggestions

If you find a bug or have an idea for a new feature, please open a ticket in the [Issues tab of the original repository](https://github.com/MyDeep455/casual-character-chat/issues).

---

## 1. The Main Screen: Character Selection

This is the first screen you see when you open the app. From here, you can access all of your characters and core features.

### The Top Bar (Header)

The header provides access to the app's main functions. It stays in place while you scroll through your characters:

* **Create Character:** Click this to open the Character Editor and start building a new AI character from scratch.
* **Browse:** Opens the Character Card Browser on the web, where you can search free character cards from chub.ai, Character Tavern and JanitorAI and import them into your collection.
* **Personas:** This opens a panel where you can create and manage your different user profiles, or "Personas." A Persona defines who *you* are in a chat.
* **Settings:** This is where you enter your API key and manage your list of available AI models and providers.
* **Import / Export:** These buttons allow you to save your entire collection (characters, personas, and app settings) into a single `.json` file for backup or migration.
* **Bright or dark design:** The button with the sun (or the moon) switches the whole app between the dark design, which is the default, and a bright one. The chat colours are kept separately for each.

At the bottom of the screen, **Help & FAQ** opens the detailed help document, and **Privacy & Terms** the Privacy Policy and Terms of Use.

### ⭐ The Favorites Bar

This bar gives you quick access to your most-used characters. To add a character, simply hover over their card in the main list and click the star icon (★).

### 🔎 The Search Field

The search field in the header filters the character list in real-time as you type. It looks for your text both in the names of your characters and in the tags you've assigned to them in the character editor.

### The Character List & Cards

All of your non-archived characters are displayed here as individual cards, automatically sorted in alphabetical order. Clicking a card takes you to that character's chat dashboard. When you hover over a card, two buttons appear:

* **Favorite Button (★):** Adds or removes the character from your Favorites Bar.
* **Archive Button (↓/↑):** Moves a character to the archive or restores them to the main list.

### 🗂️ Categories
* The **🗂️ Categories** button (left of 🎲 Random Chat) sorts your characters into separate, headed grids on the main menu.
* Create, rename and delete categories there, and use **Characters** to tick which characters belong to a category. A character can only be in one category at a time; deleting a category never deletes its characters.

### 🗑️ Bulk Delete & 🗃️ Archive

* **Bulk Delete Button:** Opens a modal where you can select and delete multiple characters at once.
* **The Archive:** This collapsible section at the bottom holds all archived characters to keep your main screen clean. It only appears if you have at least one character in the archive.

---

## 2. The Chat Dashboard

After clicking on a character card, you land on their personal dashboard, the hub for all conversations with that character.

### Header & Management

* **← Back to Main Menu:** Returns to the character selection screen.
* **Delete Character:** Permanently deletes the character and all their chats (with confirmation).
* **Edit Character:** Opens the Character Editor for the current character.
* **Copy Character:** Creates an exact duplicate of the character (without chat history), perfect for creating variations.

### Saved Chats

This section lists all separate chat sessions with this character.

* **+ Start new Chat:** Begins a new conversation. A window with two tabs opens: **📜 Scenarios** lists the scenarios of this character, **🎲 Games** holds ready-made games that work with every character (Dice Quest, Whodunit, Forbidden Words, 20 Questions, Truth or Dare, Trivia Quiz, Riddle Challenge and more). You can also simply start an empty chat.
* **Chat Entries:** The **⋯** button at the end of an entry opens its menu: **Move** it into a chat group, **Copy** the whole chat to your clipboard, **Rename** or **Delete** it.

---


## 3. The Character Editor

This is where you bring your characters to life. All changes you make here take effect immediately, even in ongoing chats.

### Key Input Fields

* **Card Name & In-Chat Name:** The full name displayed on the character card (e.g., "Natsuki Subaru - Re:Zero") and the shorter name used in dialogue and by the AI (e.g., "Subaru"). The In-Chat Name field only appears for Character cards — World cards have no in-chat name, since the World itself narrates anonymously as an omniscient narrator rather than as a named character.
* **Avatar & Background URL:** Direct links or local file uploads (via the 📁 icon) for the character's profile picture and chat background.
* **Character Description:** The most crucial field. Describe identity, personality, appearance, abilities, speech style, and provide dialogue examples. A good length is between 500-1000 words.
* **Lorebook:** For deeper background information, world-building details, relationships, or any facts the AI should know that don't fit into the core personality description.
* **Tags:** Add comma-separated keywords to help you organize and find your characters (e.g., "anime, fantasy, villain").
* **AI Instructions:** General, system-level commands for the AI's behavior (e.g., "Write short and creative sentences."). If possible, keep your instructions concise. It will be easier then for the AI to follow your prompts. Less is more!
* **Character & Narrator Reminders:** Short, critical instructions attached to every message to prevent the AI from forgetting key details. Use the dynamic placeholder `{{char}}` to automatically insert the character's name for the AI. If the AI ignores some of your AI Instructions, you can put them here. Reminders have very high priority for the AI. But here too: keep it concise.

### Model Parameters in App Settings

Each model entry in the **App Settings** (the **Settings** button in the main menu) has two optional numeric fields for advanced control:

* **Context Length (`num_ctx`):** Sets the maximum token window for the conversation. Only relevant for **local Ollama models** — cloud providers handle context size on their end. Leave blank to use the app's default of 131 072 tokens. Lower values (e.g., `8192`) reduce RAM/VRAM usage.

* **Top-P:** A secondary randomness parameter (nucleus sampling). **Recommended: leave blank.** When empty, the field is not sent to the API at all and the model uses its own built-in default. Only set a value (e.g., `0.9`) if a specific model produces incoherent output despite correct Temperature settings. Avoid adjusting both Temperature and Top-P at the same time.

### Card Type: Character vs. World

At the top of the editor you can choose between two card types:

* A **Character** card is the default — a single AI persona with a profile picture, personality description, and all the standard fields.
* A **World** card acts as a shared stage for multiple characters. It uses a background image instead of a profile picture, and shows a character picker where you can assign existing characters to the world. Starting a chat from a World card automatically adds all assigned characters as participants, with the World itself acting as the narrator/story manager. World cards display a "World" badge and a character count on the main screen.

### Music URL

A field in the character/world editor where you can paste a direct link to an audio file (e.g., an `.mp3`) that plays automatically as looping background music whenever you open a chat with that character. Can be overridden per session from the chat settings panel.

### AI-Assisted Generation

* **✨ AI Generate Character:** A button at the top of the editor. A large text box opens where you can describe the character concept in as much detail as you like (e.g., "a stern samurai from feudal Japan" or "Rem from Re:Zero — include personality, appearance, speech style…"), then choose an AI model to do the generation. The AI will research known characters from series, games, or manga if applicable and fill in all fields — name, description, lore, tags, and instructions — automatically. If the AI provider is unavailable or returns an error, a clear message will tell you what went wrong. *Note: If you are editing an existing character, their current data will be overwritten — a warning is shown before the AI runs.*
* **✨ AI Generate World:** When the card type is set to **World**, the generate button becomes "AI Generate World." Describe the world concept (genre, setting, tone, lore), and the AI fills in the name, description, and background lore for a complete world card.

### Dynamic Scenario Management

Scenarios are pre-written starting points for a chat. Each scenario consists of a **Title** and a **Description** (the opening message). You can add, edit, and delete as many scenarios as you like for each character.

* **✨ AI Generate Scenario:** Click this button to have an AI write an opening scenario for you. You can optionally enter hints (genre, setting, relationship, etc.) or leave the field empty for a random scenario. The AI will always address you as "you" in second person for an immersive experience. Informative error messages are shown if the AI provider fails.

---

## 4. The Chat: Interacting with the AI

This is where the magic happens. The chat screen is designed to be immersive and give you full control over the conversation.

### The Chat Header

The top bar provides context and quick access to important features. On phones, Chat Memories, Persona, Group Chat, Music and Ambient Effects are in the **⋯** menu:

* **← Back Arrow:** Returns you to the character's chat dashboard.
* **Participant Icons:** In a group chat, icons of all participants appear here. To change who takes part, use the 👥 button.
* **Token Info (ℹ️):** Hover to see an estimate of the tokens your next message will send, how many the last reply really used, and (with OpenRouter) what this chat has cost so far, including suggestions, summaries, pictures and stopped replies.
* **Chat Memories (🧠):** Opens a text field for persistent, high-priority notes for this chat session. Notes are sent with every AI request — ideal for facts or constraints the AI tends to forget. Inside this panel, the **✨ Auto-summarize Chat** button generates a summary of the current conversation using an AI model of your choice, and appends it to your notes automatically.
* **Group Chat (👥):** Opens a list of your characters with a tick box each. Tick the ones that should take part, untick the ones that should leave.
* **Select Persona (🎭):** Allows you to choose one of your user profiles for the chat. You can unselect it at any time by clicking the button again.
* **Settings (⚙️):** Toggles the settings panel for live customization.
* **Mood (😊):** Set a mood for the character in the current chat session: *Happy, Sad, Angry, Excited, Nervous, Flirty, Tired, Curious, Scared* or *Bored*. *No Mood* removes it. The AI is told the mood with every message, and the character shows it in how they talk, move and react. In a World chat it is the mood of the scene. The button icon shows the currently active mood.
* **Ambient Effects (✨):** Opens the particle effects picker. Choose from *Snow, Rain, Sparks, Fireflies, Sakura, Fog, Steam, Aurora, Leaves,* or *Darkness*. Three sliders set how many particles appear, how strongly they show and how fast they move. The effect is saved on the character card and activates automatically on every chat open. Select "None" to disable.
* **Quick Swap Character (↔️):** Opens a searchable list of your other characters and worlds. Clicking one instantly moves the entire current chat session (including all message history) to that character or world and opens it. Useful for re-assigning an ongoing story to a different character without returning to the main screen. Character chats can be moved into a World and World chats to a character.

### The Settings Panel

This panel lets you customize the chat's appearance and the AI's behavior on the fly:

* **Appearance:** Switch between the dark and the bright design, and adjust chat width, message spacing, font size, chat bubble colors & opacity, a "frosted glass" blur effect, and the character's avatar size.
* **AI Behavior:**
    * **AI Model:** Select the AI model for the responses from the list you configured in the global App Settings.
    * **Temperature:** The most important slider for creativity. Range is 0.1–1.0. Lower values (e.g., 0.7) are more focused; higher values (e.g., 1.0) lead to more creative and varied responses.
* **Sound Effects:** Soft sounds for replies, sending, a natural 20, milestones, bookmarks, saved memories, branches, character swaps, errors and deleted messages. One switch for all of them; *Choose sounds* turns single ones off.
* **Image Generation:** A toggle that shows or hides the 🎨 button on AI messages. Turning it off hides the button immediately, including on messages already on screen, and never deletes pictures you have already generated.
* **Image Source:** Chooses who draws the picture. **Free (no API key)** costs nothing, has no limit and needs no account at all, but it queues when busy — a picture takes anywhere from about a second to a minute — and the quality is basic; only a short link is stored with the chat. **OpenRouter (uses your key)** reuses the API key from App Settings and is much faster and far better looking, at roughly $0.002 per image (about 500 pictures per dollar); those are stored inside your browser and capped at 6 per chat.
* **Image Model:** Only shown when Image Source is OpenRouter. The model ID used for pictures, e.g. `google/gemini-3.1-flash-lite-image`. Paid image models apply strict content filters and will refuse sensitive or adult prompts — when that happens the app says so plainly and quotes the provider's own reason rather than showing a raw error. The free source applies different content rules.
* **Reasoning Effort:** Controls how much supported OpenRouter models reason before replying. Use **Minimal** or **Low** for faster roleplay. **Off** only works on models that permit reasoning to be disabled; **Auto** uses the model/provider default. Any reasoning trace returned by the model is displayed automatically.
* **Reply Suggestions:** A toggle for AI-generated reply suggestions. When active, two short dialogue options appear above the input field after each AI response. Loading indicators are shown while they generate; error messages appear directly in the suggestion fields if something goes wrong. A click elsewhere puts them away, a click into the message box brings them back. Suggestions are automatically regenerated after deleting messages.
* **Suggestions Model:** A dropdown to choose a dedicated AI model just for reply suggestions (independent of your main chat model). **Tip:** use a free or cheap model here to avoid unnecessary API costs.
* **Text-to-Speech (TTS):** A toggle that enables the browser's built-in text-to-speech for AI responses. When active, each new message is automatically read aloud once it finishes generating. A **Voice** dropdown lets you pick from all voices installed on your device. Uses the Web Speech API — no external service or API key needed.
* **Background Music:** A text field to paste a direct link to an audio file (e.g., an `.mp3`) for looping background music. This is a per-session override of the Music URL set in the character editor, stored in local storage. Clear the field to stop the music.

### Message Interaction

* **Editing:** **Double-click** any message bubble to open the message editor. Press `ENTER` or double-click outside the editor to save.
* **Deleting:** Hover over a message to reveal a trashcan icon (🗑️). Clicking it deletes that message **and all subsequent messages**, allowing you to rewind the story. An **↩ Undo Delete** button appears directly in the chat window at the deletion point — click it to restore all deleted messages instantly. If Reply Suggestions are enabled, new suggestions are automatically regenerated based on the latest remaining AI message.
* **Generating Images (🎨):** Hover over an AI message and click the palette icon to turn the scene into a picture. A text model first condenses the message into a short visual prompt, which is shown in an editable box before anything is generated — useful when the detail you want sits at the end of a long reply. While it works, a placeholder appears in the message with a spinner, the image source, a running seconds counter and a **Cancel** button. Finished images attach to the response variation they illustrate, so `<` and `>` swap the pictures along with the text; hover an image and click `×` to remove it.
* **Response Variations:**
    * **Browse:** Use the `<` and `>` buttons (or Left/Right Arrow keys) to cycle through different AI-generated responses for the same prompt.
    * **Regenerate (⟳):** Generates a new response variation.
    * **Continue (»):** Prompts the AI to intelligently continue its last message, perfect for extending a good response.
* **AI Thoughts:** If the AI model provides them, its reasoning will appear in a collapsible think block above the main message. Click "Show Thoughts" to read the AI's internal reasoning.

### The Input Area

* **💬 Character vs. 📖 Narrator:** Use the `Character` button for standard dialogue and the `Narrator` button for third-person, omniscient narration.
* **Rolling Dice (🎲):** The dice in the message box (on phones: **Roll Dice** in the ⋯ menu) rolls a 20-sided dice and sends the result to the chat. Type what you try first, e.g. `I climb over the wall`, and the dice decides how that turns out. `/roll I climb over the wall` does the same.
* **Stopping a Response (🟥):** A red stop button appears while the AI is generating a response. Click it to cancel the request immediately. On a computer, `Esc` does the same.
* **Empty Submission:** Clicking either send button with an empty input field prompts the AI to continue the story based on the last message.

---

## 5. Persona Management

While characters are the AI entities you talk to, a **Persona** is a reusable profile for **you**, the user. It defines your name, appearance, and role, giving the AI crucial context about who it's talking to.

### Managing Your Personas

* Click the **Personas** button on the main screen to open the management window.
* From here, you can **Create**, **Edit**, and **Delete** your personas.
* The Persona Editor includes fields for a name, description, avatar URL, and a live token counter.

### Using a Persona

* Click the **🎭 Select Persona** button in the chat header to choose a profile. You can unselect it at any time by clicking the button again.
* Once selected, your persona's avatar will appear next to your messages (if you linked/uploaded an avatar image), and its description will be included in the context sent to the AI.

---

## 6. Group Chats

You can turn any conversation into a group chat with multiple AI characters.

* **Adding and Removing Participants:** Click the **Group Chat (👥)** button in the chat header, tick the characters that should take part, untick the ones that should leave, and confirm.
* **Addressing Specific Characters:** Click the input field to see tag suggestions for all participants appear above it. Click a tag to select that character — all your messages will go to them until you deselect. You can also type `/` followed by the character's name manually (e.g., `/Alice "What do you think?"`).

---

## 7. Import, Export & Backups

Your data is stored locally in your browser, which is great for privacy but can be at risk if your browser data is cleared. This feature is the best way to safeguard your creations. Ideal for:

* **Backups:** Create a safe copy of all your characters, personas, and app settings.
* **Migration:** Easily move your entire collection to a different computer or browser.

### How to Export

Exporting creates a single `.json` file containing all your data, including uploaded images.

1.  Click the **Export** button in the main screen header.
2.  Your browser will open a "Save File" dialog.
3.  Choose a safe location on your computer and click "Save". That's it!

### How to Import

1.  Click the **Import** button in the header.
2.  Select the `.json` backup file from your computer — or import any character card (PNG/V2 or `.json`) from another character chat platform.
3.  Confirm the import. The app will merge the data, adding new characters and personas without overwriting your existing ones.

---

## 8. Frequently Asked Questions (FAQ)

**Q: My AI's responses are weird/short/repetitive. What can I do?**
A: This depends on your prompts and settings. Try these steps:
* **Improve Prompts:** A detailed `Character Description` is the most important factor. Also, tell the AI in the Character Reminder to drive the plot forward to the next scene.
* **Adjust Temperature:** In the chat settings, a lower value is more focused, a higher value is more creative.
* **Regenerate:** Use the `⟳` button. The AI's second or third try is often better.
* **Change the Topic:** Introduce a new situation to give the AI fresh input.

**Q: The app is slow, or the AI isn't responding. What's wrong?**
A: Since the app communicates directly with your AI provider, slowdowns are caused by the provider's servers (e.g., OpenRouter) being under high load or a free model being temporarily unavailable. The app will retry automatically. Try switching to a different AI model in the settings or wait a few minutes and try again.

**Q: What's the difference between `Character Description` and `Lorebook`?**
A: The `Character Description` is the active personality—*who the character is*. The `Lorebook` is background knowledge—*what the character knows*. This separation helps the AI focus on role-playing while still having access to deeper context. However, the Lorebook can also be regarded as an all-knowing encyclopedia about the world and various individuals besides your character. Also, the lorebook can be much longer, with up to 5,000 words or even more, and the AI only picks out what is relevant for a particular scene.

**Q: Why are my Characters and Personas suddenly gone?**
A: This happens if your browser's site data was deleted. This can be caused by browser settings that clear data on close or by manually clearing your cache. Use the **Export** feature regularly to create backups!


---

## 9. Setup Guide

### Step 1: Download and Open the App

1.  On this repository page, click the green **<> Code** button and select **Download ZIP**.
2.  Extract the ZIP. You'll have a folder with all the app files.
3.  **On desktop:** Just double-click `index.html` to open it in your browser — everything works.
    * To also load the starter character pack on first launch, open the folder in VS Code and use the **Live Server** extension to serve `index.html`.
4.  **On mobile:** Smartphones block linked CSS and scripts when opening an HTML file directly, so the app won't look or work right that way. Use one of these options instead:
    * Open the **standalone HTML file** (included in the folder) in your mobile browser — it bundles everything into one file and works out of the box.
    * Or open `index.html` via a **live server app** on your device (e.g. the "Live Server" app).

### Step 2: Get Your API Key from OpenRouter

1.  **Create an Account:** Go to [OpenRouter.ai](https://openrouter.ai) and create a free account.
2.  **Add Credits (recommended):** You get 50 free messages per day. For regular use, add $10 in credits once — this unlocks 1,000 free messages per day, forever, even after spending those credits. Go to **Settings → Credits & Usage**.
3.  **Create a New Key:** Go to your **Keys** page, click "Create Key", and give it a name.
4.  **Copy Your Key:** Copy the key starting with `sk-or-v1-...`. **Save it somewhere safe — you won't see the full key again after leaving this page.**

### Step 3: Connect Your API Key

1.  In Casual Character Chat, click **Settings** on the main screen.
2.  Paste your key into the **"Default API Key (OpenRouter)"** field.
3.  Click **Save Settings**. You're done — start chatting!

