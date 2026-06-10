# Settings, Vault & Personalization

Configure PhDFlow to match your workflow. Settings are organised into seven tabs.

---

## 👤 Profile

Your research identity and progress overview.

- **Research Identity** — full name, preferred name, research field, sub-discipline, institution, department, supervisor, co-supervisor
- **Dates & Academic IDs** — PhD start and expected submission dates, ORCID iD, Researcher ID / Scopus ID, email, personal website
- **PhD Progress** — shows how far through your PhD you are based on the dates above
- **Library stats** — quick counts of your papers, notes, and projects

---

## 🔧 App

General application settings.

### Appearance
Choose **☀️ Light** or **🌙 Dark** mode. Your choice is saved immediately.

### Dark Mode Schedule
Auto-switch between light and dark at set times each day.

1. Enable the checkbox
2. Set the times for switching to light and dark
3. Click **Save Schedule**

### Calendar Preferences
Toggle **ISO week numbers** on or off (shows W1–W53 in the month view).

### Literature Feed Topics
Add, edit, or remove the research topics used by [[Literature-Feed]] to search arXiv and OpenAlex. Changes here are reflected in the feed immediately after you click **Save Topics**.

### AI Engine (Odysseus)
Configure and control the built-in local AI engine. You can set the model path, toggle auto-start, start or stop the engine manually, and test the connection. The status dot in the bottom-left of the sidebar reflects the engine state.

### App Password
Change the password used to unlock PhDFlow at startup. Enter your current password and a new one (minimum 8 characters).

---

## 🎨 Personalize

### Accent Colour
Six built-in themes — **Indigo** (default), **Violet**, **Teal**, **Rose**, **Amber**, **Emerald** — plus a **Custom** swatch that opens a full colour picker. Pick any colour and PhDFlow generates a matching set of shades automatically. The UI updates instantly.

### Font Family
Four options:

| Style | Description |
|-------|-------------|
| System | Segoe UI — default Windows typeface |
| Serif | Georgia — traditional academic look |
| Monospace | Cascadia Code — technical / code-oriented |
| Rounded | Trebuchet MS — friendlier feel |

### Interface Density
Choose how tightly content is packed:

| Density | Best for |
|---------|---------|
| Compact | Fitting more on screen at once |
| Comfortable | Default — balanced spacing |
| Spacious | Roomier layout, larger touch targets |

### Page Style
Controls the writing area background in document-heavy views (plain, ruled, dot grid, etc.).

### Dashboard Background
Choose a preset background image (Mountains, Forest, Library, Study Desk, Space, Abstract), upload your own photo, or clear the background for a plain white header.

### Sidebar Tools & Favorites
Click **Customise →** to choose which tools appear in your sidebar. In that picker, click the ☆ star on any tool to pin it to a **⭐ Favorites** quick-access section at the top of the sidebar — handy for the tools you use every day.

### Specialty Tool Packs
Optional extra tools that only appear in your sidebar once enabled — e.g. **Lab Tools** ([[Lab-Tools]]), a set of wet-lab calculators. Toggle a pack on or off here at any time.

### Research Area
Tell PhDFlow what kind of research you do (Lab Sciences, Humanities, Social Sciences, CS & Engineering, or Other/General) and click **Apply suggested setup** to instantly configure a matching sidebar, dashboard widgets, unit converter category, and tool packs. This doesn't change your profile's research field — it's a one-time setup helper, and you can undo it immediately after applying or change anything individually afterwards.

### Dashboard Widgets
Toggle individual widgets on or off. Click **⠿ Rearrange widgets** on the Dashboard to enter drag-and-drop mode.

### Sidebar order
Click **⠿ Rearrange** at the bottom of the sidebar to enter rearrange mode. Drag items to reorder them within their section. Click **✓ Done rearranging** to exit.

---

## 🩺 Diagnostics

Test connectivity to external services PhDFlow uses.

### API Connections
Ping each service and measure latency:

| Service | Used for |
|---------|---------|
| arXiv | Paper preprint search (Literature Feed) |
| OpenAlex | Scholar graph & papers (Literature Feed) |
| Semantic Scholar | Author search (Discover) |
| CrossRef | Citation metadata & DOI lookup (Citations tool) |

Click **Test** on individual rows or **Test All** to run all checks at once.

### SMTP (Vault Email OTP)
Configure the email connection used by the Vault's third authentication factor. Supports any SMTP provider; Gmail requires an App Password.

### App Info
Shows current version, data folder location, and platform.

---

## 💾 Backup

### Scheduled Auto-Backup
Enable daily or weekly automatic backups. Backups are saved as `.json` files in the PhDFlow data folder. Click **Run Now** to force an immediate backup.

### Export Backup
Save a full `.phdflow` backup file to any location.

1. Go to **Settings → Backup**
2. Click **Export** and choose a save location

### Restore from Backup

1. Go to **Settings → Backup**
2. Click **Import** and select a `.phdflow` or `.json` file
3. Confirm — existing data is replaced with the backup

> Click **Open Data Folder** in Diagnostics to browse your local data files directly.

---

## 🤝 Share & Sync

Three options for sharing or syncing your workspace.

### Bundle
Package your entire workspace into a single `.phdflow` file and share it. On the receiving end, import the bundle — data is merged with the existing workspace (newer entries win).

### Folder Sync
Keep PhDFlow in sync with a shared folder (e.g. Dropbox, OneDrive, a network drive). Configure the sync folder path, then PhDFlow writes changes there automatically.

### Local Network
Discover other PhDFlow instances on your local Wi-Fi and send or receive workspace bundles directly — no internet or cloud service required.

---

## 🔐 Vault

Store sensitive data (API keys, passwords, tokens) encrypted on your device, protected by three authentication factors.

### Setting up the Vault

1. Go to **Settings → Vault**
2. Click **Set Up Vault**
3. Complete the three-factor setup:
   - **Factor 1** — Master password (minimum 12 characters; separate from your app password)
   - **Factor 2** — TOTP authenticator code (scan the QR code with Google Authenticator, Authy, etc.)
   - **Factor 3** — Email OTP (requires SMTP configured in Diagnostics)
4. Store your recovery codes somewhere safe

### Opening the Vault

Each session you must re-authenticate all three factors:

1. Go to **Settings → Vault**
2. Enter master password → Enter TOTP code → Enter email code
3. The Vault unlocks and shows your entries

### Adding a Vault entry

1. Unlock the Vault
2. Click **+ New Entry**
3. Fill in label, username, secret/password, and notes
4. Click **Save** — the entry is encrypted immediately

> The Vault auto-locks after 15 minutes of inactivity or when the app is closed.

---

← [[To-Do-List]] | Back to [[Home]] →
