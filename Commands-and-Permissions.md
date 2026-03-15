# Commands and Permissions

In this section, you will find all the commands provided by **HidePlayer** and the permissions required to use them.

The base command for the plugin is `/hideplayer`. For convenience, you can directly use its alias `/hp`.

---

## Command List

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/hp hide <name> <skin>` | Hides your identity, changing your name, prefix, and skin on the server. | `hideplayer.hide` |
| `/hp show` | Restores your original identity, name, and skin. | `hideplayer.show` |
| `/hp panel` (or `/hp admin`) | Opens a graphical user interface (GUI) to view the players who are currently using fake identities. | `hideplayer.admin` |
| `/hp reload` | Reloads the plugin configuration and languages in real time. | `hideplayer.admin` |

---

## Permission Details

Below is an explanation of who should have each permission:

### `hideplayer.hide`
* **Description:** Allows the player to transform and hide their identity on the server by assuming a different nickname and appearance.
* **Recommended for:** Undercover Administrators, Content Creators (YouTubers, Streamers) wishing to avoid stream-sniping, or high-tier ranks (VIP/Sponsors).

### `hideplayer.show`
* **Description:** Allows the user to revert the changes of `/hp hide` and return to their original identity.
* **Recommended for:** The same group that is assigned the ability to hide their identity (`hideplayer.hide`).

### `hideplayer.admin`
* **Description:** Grants global administrative capabilities for the plugin. Allows configuration reloading (`reload`) and gives access to the Admin Panel.
* **Recommended for:** Administrators, Moderators, or highly trusted Staff on your server only.

---

**Tip:** If a report is made and a moderator is unsure of who a hidden player is, executing `/hp panel` is the ideal solution. From the panel, you can quickly see which fake users correspond to which real names.
