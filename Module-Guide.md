Hero in a Box helps you create and place NPCs quickly in Foundry VTT by combining:
- image selection (token + portrait),
- tag-based filtering,
- name generation,
- and reusable data sources.

---

## 1) Overview

### What this module does
- Generates actors using tags (race, subrace, gender, age, role, other) or explicitly selected images.
- Supports two token modes:
  - **Random (Unlinked):** token appearance and name are rolled each time the token is placed on a scene.
  - **Fixed (Linked):** creates a stable actor with fixed appearance/name.
- Lets you edit previously generated actors through the same Hero in a Box configuration UI.
- Includes a Data Manager for images, names, and tags.

### What this module does not do
- It does **not** ship with

https://github.com/user-attachments/assets/34e28d1d-28d3-43fa-9727-7424b2d7147c

<img width="2549" height="1163" alt="1-overview" src="https://github.com/user-attachments/assets/2f77546a-f230-4521-a898-3ce827140fa5" />
<img width="1853" height="921" alt="2-settings" src="https://github.com/user-attachments/assets/940b5d59-09aa-438b-a98f-3ad55d07dd21" />
 built-in portrait/token libraries for every setting.
- It does **not** include complete ready-made tag and name datasets by default.

Use companion packs for ready content:
- **Content Packs list:** [Hero in a Box - Content Packs](https://github.com/cosmosaurs/hero-box/wiki/Content-Packs)

You can also build your own data packs/journals and use them as data sources.

<!-- TODO: IMAGE PLACEHOLDER - Overview screenshot (module concept + generated actor example) -->
<!-- TODO: VIDEO PLACEHOLDER - 20-30s overview demo (open module, generate one actor, place token) -->

---

## 2) Before You Start (Quick Setup)

1. Install and enable Hero in a Box.
2. Press **P** key or open **Configure Settings -> Hero in a Box -> Open Data Manager**.
3. Configure **Data Sources** (compendiums and/or journals) by clicking on gear icon in top right corner of Data Manager.
4. Optionally install one or more content pack modules from the Content Packs page.

If no sources are configured, generation and Data Manager content will be empty.

<!-- TODO: IMAGE PLACEHOLDER - Module settings with Data Sources configured -->

---

## 3) Character Generation During Actor Creation

Hero in a Box adds a dice button to the standard **Create Actor** dialog.

### Opening the generator
1. Create a new actor as usual.
2. Click **Hero in a Box** (dice button) in the actor creation dialog.
3. The Hero in a Box configuration window opens.

<!-- TODO: IMAGE PLACEHOLDER - Create Actor dialog with Hero in a Box button highlighted -->

### Generation window: main sections
The window includes:
- **Selection Mode tabs** at the top:
  - **By Tags**
  - **Pick Image**
- **Token Mode**:
  - **Random (Unlinked)**
  - **Fixed (Linked)**
- **Source Actor** drop zone (optional actor template for stats/items)

<!-- TODO: IMAGE PLACEHOLDER - Actor generation window full view -->

### Selection Mode: By Tags
Use this mode when you want filtered random results.

Available groups:
- Race + Subrace
- Gender
- Age
- Role
- Other
- Name settings:
  - Nickname Chance
  - Nickname Only Chance
  - No Last Name Chance

💡 Tips:
- You can leave many filters open/broad for variety.
- Narrow filters to control consistency in generated NPC groups.

### Selection Mode: Pick Image
Use this mode when you want exact visual control.

1. Click **Pick Images**.
2. Select one or multiple images.
3. If multiple are selected, one is chosen randomly on generation.
4. You can remove individual entries or clear all.

<!-- TODO: IMAGE PLACEHOLDER - Pick Image mode with selected image list -->

### Token Mode behavior
- **Random (Unlinked):**
  - Actor uses random token behavior on placement.
  - Each token drop can roll a different image/name from matching criteria.
- **Fixed (Linked):**
  - Actor is created with a fixed portrait/token/name.
  - Repeated placement keeps the same look.

---

## 4) Random Image & Name on Token Placement

When an actor is generated in **Random (Unlinked)** mode, token placement triggers a new roll:
- a token image is selected from matching data,
- a name is generated from available name sets,
- and token display data is updated for that placement.

This is ideal for quickly filling scenes with varied NPCs while reusing one generated actor template.

<!-- TODO: VIDEO PLACEHOLDER - 15-30s demo: drag same actor to scene 3-4 times and show variation -->

---

## 5) Editing an Already Generated Actor

You can reopen Hero in a Box config for an existing actor.

### How
1. Open an actor sheet.
2. Click **Hero in a Box Config** (dice icon in sheet header controls).
3. Adjust filters/images/mode/settings.
4. Click **Update Actor**.

Use this when you want to:
- convert from broad random setup to a fixed final NPC,
- change tags/images without rebuilding from scratch,
- tune naming behavior for future placements.

<!-- TODO: IMAGE PLACEHOLDER - Actor sheet header button for Hero in a Box Config -->
<!-- TODO: IMAGE PLACEHOLDER - Edit mode window showing Update Actor -->

---

## 6) Saving a Randomly Generated Token as an Actor (Freeze)

If you placed a random token and like the exact result, you can save that instance as a regular actor.

### How
1. Open the token configuration for the placed token.
2. In identity tab, find Hero in a Box section.
3. Click **Freeze to Actor**.
4. A new linked actor is created with the token's current name and appearance.

This is useful for promoting a random encounter NPC into a recurring character.

<!-- TODO: IMAGE PLACEHOLDER - Token config with Freeze to Actor button -->

---

## 7) Data Manager Overview

Data Manager is the main workspace for content operations (images, names, tags).

### Opening Data Manager
- **Module Settings button:** "Open Data Manager"
- **Keybinding:** default **P** (GM-restricted; can be changed in Foundry keybindings)

### Main tabs
- **Images**
- **Names**
- **Tags**

<!-- TODO: IMAGE PLACEHOLDER - Data Manager opened on Images tab -->

### Images tab
Use it to manage visual assets and batch operations.

Core actions:
- Select a target journal/source.
- **Add Image** (single item).
- **Import Folder** (bulk scan/import).
- Search and filter by tags.
- Multi-select cards and run actions:
  - Create Actor from selected
  - Edit Tags
  - Refresh Tags from Filenames
  - Delete

Tag editing includes predefined groups plus custom tags.

<!-- TODO: IMAGE PLACEHOLDER - Images tab controls and toolbar actions -->
<!-- TODO: VIDEO PLACEHOLDER - 30-60s demo importing folder and editing tags -->

### Names tab
Use it to define and test name generation datasets.

Core actions:
- Add/edit/delete name sets.
- Set name type (first/last/nickname).
- Add language/localization entries.
- Test generation directly from tags.

<!-- TODO: IMAGE PLACEHOLDER - Names tab with name set entries -->

### Tags tab
Use it to manage tag dictionary entries.

Core actions:
- Add/edit/delete tags.
- Set tag ID, label, category.
- Configure race/subrace relationships.

Important:
- Some built-in/system tags are not editable.

<!-- TODO: IMAGE PLACEHOLDER - Tags tab with categories and edit buttons -->

---

## 8) Data Sources (Where Data Comes From)

Data Sources determine where Hero in a Box loads images, names, and tags.

In **Data Sources** window you can:
- Add a source (world journal or journal compendium).
- Enable/disable individual sources.
- Reorder source priority (up/down).
- Remove sources.
- Create a new world journal marked for Hero in a Box data.
- Scan journals/compendiums to auto-detect compatible data.

Recommended workflow:
1. Keep a clean world journal for custom data.
2. Add companion content packs as separate sources.
3. Put your world journal higher in priority if you want overrides.

<!-- TODO: IMAGE PLACEHOLDER - Data Sources window with ordered list -->

---

## 9) Module Settings

Foundry -> **Configure Settings -> Module Settings -> Hero in a Box**

Visible settings:
- **Developer Mode**
  - Enables debug logs.
  - Shows hidden compendiums for advanced workflows.
- **Data Sources**
  - Opens source configuration.
- **Data Manager**
  - Opens Data Manager window.

There are also internal saved values (like collapsed UI sections and name slider defaults) managed automatically.

<!-- TODO: IMAGE PLACEHOLDER - Module settings entries for Hero in a Box -->

---

## 11) Troubleshooting

### "No images found" during generation
- Confirm at least one source is enabled.
- Check that source journals/compendiums actually contain Hero in a Box image data.
- Relax your selected tags (filters may be too strict).

### Data Manager opens but lists are empty
- Verify Data Sources are configured and enabled.
- Use "Scan for Journals" to auto-detect.
- Confirm content pack module is enabled in current world.

### Keybinding doesn't open Data Manager
- Check keybinding conflicts in Foundry controls.
- Rebind "Open Data Manager" if needed.
- Ensure you are using a role allowed to use restricted controls (GM by default).

---

## 12) FAQ

**Can players generate actors?**  
Depends on your Foundry permissions and control exposure. Core management actions are usually GM-oriented.

**Can I use only my own images and names without companion packs?**  
Yes. Create your own journal-based data and add it as a source.

**Do I need to rebuild actors after changing Data Manager content?**  
Not always. Existing actors keep their saved state, but new generation rolls will use updated data.