# Placeholders (Variables)

If your server uses **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)**, you can take advantage of several variables that **HidePlayer** integrates by default. Using them allows seamless integration between external plugins and the ecosystem, providing native support.

You can use these placeholders in Scoreboards, Tablist tabs, Chat Plugins (like VentureChat or ChatControl Red), DeluxeMenus, or generic expansions.

---

## Variable List

Below we detail the available `placeholders` and the approximate output they return.

| Placeholder | Description | Possible Output |
| :--- | :--- | :--- |
| `%hideplayer_is_hidden%` | Indicates via a text value if the player is currently hidden. | `true` (hidden) or `false` (not hidden) |
| `%hideplayer_original_name%` | Always returns the player's true underlying identity and name. | Example: `Notch` |
| `%hideplayer_nick%` | Returns the fake nickname if hidden, otherwise the real name. | Example: `Dream_Fake` |
| `%hideplayer_skin%` | Returns the false skin name the user requested from the SkinsRestorer plugin. | Example: `Technoblade` |

---

## Usage Examples

**1. Custom TabList or ScoreBoard:**
If you use a Scoreboard plugin (e.g., TAB), you can set up conditionals.
The most basic way is to notify Staff by connecting a variable to your moderation plugin:
`"Hidden: %hideplayer_is_hidden% | Original: %hideplayer_original_name%"`

**2. Chat Plugins:**
Across many servers, having roles or prefixes is essential. You could pass the chat format to use the *nick* variable:
General server format:
`"[%vault_prefix%] %hideplayer_nick%: {message}"`
This ensures that if the player uses `/hp hide` their fake name will automatically appear in chat while still respecting prefixes.

**Important:** PlaceholderAPI integrations are registered internally by **HidePlayer**. You do **NOT** need to run the `/papi ecloud download ...` command, and there is no need to search for expansions hosted on external sites! Just make sure to restart or reload PAPI with `/papi reload` on the server after installation.
