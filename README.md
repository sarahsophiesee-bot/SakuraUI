[JNKIE-CONFIGURATION.md](https://github.com/user-attachments/files/28723890/JNKIE-CONFIGURATION.md)
# Sakura UI + Jnkie Configuration

Last updated: June 8, 2026

This document covers:

- the complete Sakura UI configuration for Jnkie,
- the required `Service`, `Identifier`, and `Provider` values,
- key, keyless, and automatic keyless modes,
- callbacks, storage, themes, changelogs, and the shop panel,
- relevant Jnkie dashboard settings for services, providers, and keys,
- SDK responses, error codes, and runtime variables.

## 1. Quick Start

```lua
local Sakura = loadstring(game:HttpGet("YOUR_SAKURA_UI_URL"))()

Sakura.Callbacks.OnSuccess = function()
    -- Load the protected script after successful validation.
    loadstring(game:HttpGet("YOUR_SCRIPT_URL"))()
end

Sakura:LaunchJunkie({
    Service = "Hello",
    Identifier = 1,
    Provider = "cz",
})
```

`LaunchJunkie` automatically loads:

```text
https://jnkie.com/sdk/library.lua
```

It then configures the service, identifier, and provider, requests the Get Key
URL, and validates entered or stored keys through `Junkie.check_key`.

## 2. Required Jnkie Configuration

```lua
Sakura:LaunchJunkie({
    Service = "Hello",
    Identifier = 1,
    Provider = "cz",
})
```

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `Service` | string | Yes | Exact service value expected by your Jnkie dashboard and loader. |
| `Identifier` | string or number | Yes | Unique loader or script identifier. The SDK sends it as a string. |
| `Provider` | string | Yes | Provider used to generate the Get Key URL, such as `cz` or another configured provider name. |

All three values must belong to the same Jnkie configuration. Incorrect values
can result in `SERVICE_MISMATCH`, `SERVICE_NOT_FOUND`, or another invalid-key
response.

The current Sakura implementation only reads `Service`, `Identifier`, and
`Provider` from the `LaunchJunkie` table. All UI settings belong in
`Sakura.Options`, `Sakura.Storage`, `Sakura.Links`, `Sakura.Appearance`, or the
other tables documented below.

## 3. Complete Loader Configuration

```lua
local Sakura = loadstring(game:HttpGet("YOUR_SAKURA_UI_URL"))()

Sakura.Appearance = {
    Title = "Sakura",
    Subtitle = "Enter your key to bloom",
    Tagline = "where petals fall, magic follows",
    Icon = "rbxassetid://116255434488074",
    IconSize = UDim2.fromOffset(30, 30),
}

Sakura.Links = {
    GetKey = "",
    Discord = "https://discord.gg/example",
}

Sakura.Storage = {
    FileName = "SakuraKey_Hello",
    Remember = true,
    AutoLoad = true,
}

Sakura.Options = {
    Keyless = nil,
    KeylessUI = true,
    Blur = true,
    Draggable = true,
    Petals = true,
    LoadingScreen = true,
    TouchFriendly = true,
    CompactMode = false,
    ReducedMotion = false,
    LargeText = false,
    HighContrast = false,
    Theme = "Sakura",
    IconStyle = "Auto",
}

Sakura.Callbacks.OnSuccess = function()
    loadstring(game:HttpGet("YOUR_SCRIPT_URL"))()
end

Sakura.Callbacks.OnFail = function(message)
    warn("Key rejected:", message)
end

Sakura.Callbacks.OnClose = function()
    print("UI closed")
end

Sakura:LaunchJunkie({
    Service = "Hello",
    Identifier = 1,
    Provider = "cz",
})
```

## 4. Keyless Modes

### Automatic Jnkie Detection

Recommended when keyless access is controlled from the Jnkie dashboard:

```lua
Sakura.Options.Keyless = nil
Sakura.Options.KeylessUI = true
```

Sakura checks keyless availability using:

```lua
Junkie.check_key("KEYLESS")
```

- Valid response: shows the keyless UI or launches directly.
- Invalid response: shows the normal key UI.
- Network error: does not grant unsafe keyless access.

### Force Keyless

```lua
Sakura.Options.Keyless = true
Sakura.Options.KeylessUI = true
```

This bypasses automatic Jnkie keyless detection. Only use it when the loader is
intentionally always keyless.

### Disable Keyless

```lua
Sakura.Options.Keyless = false
```

This always uses the normal key-validation path.

### Keyless Without a Confirmation Window

```lua
Sakura.Options.Keyless = nil
Sakura.Options.KeylessUI = false
```

After successful Jnkie keyless detection, Sakura sets:

```lua
getgenv().SCRIPT_KEY = "KEYLESS"
```

It then invokes `Sakura.Callbacks.OnSuccess`.

## 5. Ready-to-Use Configurations

### Standard Key Service

```lua
local Sakura = getgenv().SakuraUI

Sakura.Options.Keyless = false
Sakura.Options.KeylessUI = true
Sakura.Storage.FileName = "SakuraKey_Hello"

Sakura:LaunchJunkie({
    Service = "Hello",
    Identifier = 1,
    Provider = "cz",
})
```

### Automatically Detected Keyless Service

```lua
local Sakura = getgenv().SakuraUI

Sakura.Options.Keyless = nil
Sakura.Options.KeylessUI = true
Sakura.Storage.FileName = "SakuraKey_HelloCopy"

Sakura:LaunchJunkie({
    Service = "Hello-copy",
    Identifier = 1,
    Provider = "cz",
})
```

### Keyless Without UI

```lua
local Sakura = getgenv().SakuraUI

Sakura.Options.Keyless = nil
Sakura.Options.KeylessUI = false

Sakura.Callbacks.OnSuccess = function()
    loadstring(game:HttpGet("YOUR_SCRIPT_URL"))()
end

Sakura:LaunchJunkie({
    Service = "Hello-copy",
    Identifier = 1,
    Provider = "cz",
})
```

### Custom Get Key URL

Sakura normally generates the URL through `Junkie.get_key_link()`. Setting a
custom URL overrides automatic generation:

```lua
Sakura.Links.GetKey = "https://your-domain.example/get-key"
```

## 6. Sakura.Appearance

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `Title` | string | `"Sakura"` | Main UI title. |
| `Subtitle` | string | Theme-dependent | Key-window status subtitle. |
| `Tagline` | string | Theme-dependent | Text displayed near the bottom of the main card. |
| `Icon` | string | Roblox asset ID | Use `rbxassetid://...`, or `"flower"` for the vector flower. |
| `IconSize` | UDim2 | `30 x 30` | Stored preferred size. Current main layouts calculate visible logo sizes responsively. |

Changing the theme preset updates `Subtitle`, `Tagline`, and, when
`IconStyle = "Auto"`, the active icon.

## 7. Sakura.Links

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `GetKey` | string | `""` | Manual key URL. An empty string enables automatic Jnkie generation. |
| `Discord` | string | `""` | Discord URL copied by the footer button. |

## 8. Sakura.Storage

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `FileName` | string | `"SakuraKey"` | File name without extension inside the `SakuraUI` folder. |
| `Remember` | boolean | `true` | Saves a successfully validated key. |
| `AutoLoad` | boolean | `true` | Automatically validates the saved key on the next launch. |

Example path:

```text
SakuraUI/SakuraKey_Hello.txt
```

A temporary network failure does not delete the saved key. Sakura only removes
it after a definite invalid response.

## 9. Sakura.Options

| Field | Values | Default | Description |
| --- | --- | --- | --- |
| `Keyless` | `nil`, `true`, `false` | `nil` | Automatic detection, forced keyless, or keyless disabled. |
| `KeylessUI` | boolean | `true` | Shows the keyless confirmation window before launching. |
| `Blur` | boolean | `true` | Enables background blur. |
| `Draggable` | boolean | `true` | Allows dragging the main window, profile, and settings. |
| `Petals` | boolean | `true` | Enables theme-specific ambient particles. |
| `LoadingScreen` | boolean | `true` | Enables the animated loading screen. |
| `TouchFriendly` | boolean | `true` | Uses larger touch targets and mobile spacing. |
| `CompactMode` | boolean | `false` | Reduces spacing and control sizes. |
| `ReducedMotion` | boolean | `false` | Shortens transitions and disables decorative particles. |
| `LargeText` | boolean | `false` | Increases text and relevant container sizes. |
| `HighContrast` | boolean | `false` | Strengthens borders and secondary text contrast. |
| `Theme` | `"Sakura"`, `"Midnight"`, `"SoftMint"` | `"Sakura"` | Active color palette and particle design. |
| `IconStyle` | `"Auto"`, `"Sakura"`, `"Midnight"`, `"SoftMint"` | `"Auto"` | Fixed icon or automatic theme matching. |

When filesystem APIs are available, these options are saved in:

```text
SakuraUI/settings.json
```

## 10. Callbacks

### OnSuccess

Called after successful key or keyless validation:

```lua
Sakura.Callbacks.OnSuccess = function()
    local key = getgenv().SCRIPT_KEY
    print("Validated:", key)
    loadstring(game:HttpGet("YOUR_SCRIPT_URL"))()
end
```

### OnFail

Receives the user-facing failure message:

```lua
Sakura.Callbacks.OnFail = function(message)
    warn(message)
end
```

Network and SDK failures may also invoke `OnFail`. They do not count as
brute-force attempts.

### OnClose

```lua
Sakura.Callbacks.OnClose = function()
    print("The key UI was closed")
end
```

### OnVerify

Only used by `Sakura:Launch()` without Jnkie. `LaunchJunkie()` configures its
validator automatically.

```lua
Sakura.Callbacks.OnVerify = function(key)
    return key == "demo"
end

Sakura:Launch()
```

## 11. Changelog

```lua
Sakura.Changelog = {
    {
        Version = "v2.3.0",
        Date = "June 8, 2026",
        Changes = {
            "Added Jnkie integration.",
            "Improved mobile layout.",
        },
    },
}
```

| Field | Type | Description |
| --- | --- | --- |
| `Version` | string | Displayed version name. |
| `Date` | string | Displayed date. |
| `Changes` | string[] | List of changes. |

The changelog button appears when at least one entry exists.

## 12. Shop Panel

```lua
Sakura.Shop = {
    Enabled = true,
    Title = "Get Premium Access",
    Subtitle = "Instant delivery",
    ButtonText = "Buy",
    Link = "https://shop.example/product",
    Icon = "rbxassetid://123456789",
}
```

| Field | Type | Description |
| --- | --- | --- |
| `Enabled` | boolean | Shows or hides the shop panel. |
| `Title` | string | Primary text. |
| `Subtitle` | string | Secondary text. |
| `ButtonText` | string | Purchase button label. |
| `Link` | string | URL copied when the button is clicked. |
| `Icon` | string | Optional Roblox image. Empty uses the Sakura logo. |

## 13. Public Sakura Functions

```lua
Sakura:GetSavedKey()
Sakura:ClearSavedKey()
Sakura:Destroy()
Sakura:Notify("Title", "Message", 3, "info")
```

| Function | Description |
| --- | --- |
| `GetSavedKey()` | Reads the locally stored key. |
| `ClearSavedKey()` | Deletes the locally stored key. |
| `Destroy()` | Stops the UI, animations, sessions, particles, and blur. |
| `Notify(...)` | Displays a deduplicated notification. |

## 14. Direct Jnkie SDK Usage

The currently delivered library defines:

```lua
Junkie.service = nil
Junkie.identifier = nil
Junkie.base_url = "https://api.jnkie.com/api/v1/whitelist"
Junkie.script_id = nil
Junkie.provider = nil
```

### check_key

```lua
local result = Junkie.check_key("YOUR_KEY")

if result.valid then
    print("Valid")
else
    warn(result.error or result.message)
end
```

The request contains:

```lua
{
    key = tostring(key),
    service = Junkie.service,
    identifier = tostring(Junkie.identifier),
}
```

### get_key_link

```lua
local link, err = Junkie.get_key_link()
```

You may override the provider for a single call:

```lua
local link, err = Junkie.get_key_link("AnotherProvider")
```

Possible library-level errors:

| Value | Meaning |
| --- | --- |
| `ERROR` | No HTTP response or the request failed. |
| `RATE_LIMITTED` | The Get Key request returned HTTP 429. This spelling matches the current library. |
| `http <code>` | `check_key` received a status other than HTTP 200. |

### load_script

```lua
Junkie.script_id = 123
Junkie.load_script()
```

The function loads:

```text
https://api.jnkie.com/api/v1/luascripts/public/<script_id>/download
```

Sakura does not call `load_script()` automatically. Load your protected script
from `OnSuccess`.

## 15. Validation Errors Handled by Sakura

| Backend code | Displayed behavior |
| --- | --- |
| `KEY_INVALID` | Key not found. |
| `KEY_EXPIRED` | Key expired. |
| `HWID_BANNED` | Hardware banned; the player is kicked after a short delay. |
| `KEY_INVALIDATED` | Key revoked. |
| `HWID_MISMATCH` | HWID limit reached. |
| `ALREADY_USED` | Key already redeemed. |
| `REVOKED` | Key revoked. |
| `SERVICE_NOT_FOUND` | Service not found. |
| `SERVICE_MISMATCH` | Key belongs to another service. |
| `PREMIUM_REQUIRED` | A premium key is required. |
| `NETWORK` | Temporary network failure; not counted as a failed attempt. |
| `ERROR` | Temporary SDK or network failure; not counted as a failed attempt. |

Unknown backend codes are displayed through the returned `message` or raw code.

## 16. Jnkie Dashboard: Services

These values are configured in the Jnkie dashboard or through its REST API:

| Field | Type or limit | Description |
| --- | --- | --- |
| `name` | string, 1-100 | Service name. |
| `description` | string, max. 500 | Optional description. |
| `is_premium` | boolean | Marks the service as premium. |
| `slug` | string, 3-50 | URL identifier using letters, numbers, `-`, or `_`. |
| `keyless_mode` | boolean | Enables keyless access for the service. |
| `keyless_weekdays` | integer[] | Keyless weekdays, Monday `0` through Sunday `6`. |

Example:

```json
{
  "name": "Hello-copy",
  "description": "Keyless test service",
  "is_premium": false,
  "slug": "hello-copy",
  "keyless_mode": true,
  "keyless_weekdays": []
}
```

## 17. Jnkie Dashboard: Providers

| Field | Type or limit | Description |
| --- | --- | --- |
| `name` | string, 2-100 | Provider name. |
| `service_id` | integer or null | Optional fixed service assignment. |
| `key_valid_minutes` | 5-525960 | Default generated-key lifetime. |
| `user_select_mode` | boolean | Allows users to select provider or checkpoint options. |
| `user_select_required` | 1-50 | Number of required selections. |
| `user_select_allow_duplicates` | boolean | Allows duplicate selections. |
| `user_time_selection_enabled` | boolean | Allows users to select a key lifetime. |
| `user_time_selection_options` | object[] or null | Lifetime choices configured in the dashboard. |
| `one_time_use` | boolean | Makes generated keys single-use. |
| `expiry_on_first_use` | boolean | Starts expiration on first use. |
| `hwid_limit` | 1-100 | Maximum number of bound HWIDs. |
| `streak_enabled` | boolean | Enables streak bonuses. |
| `streak_bonus_minutes_per_day` | 1-1440 | Bonus minutes per streak day. |
| `streak_max_bonus_hours` | 1-168 | Maximum streak bonus. |
| `is_active` | boolean | Enables or disables the provider when updating it. |

According to Jnkie, `one_time_use` and `expiry_on_first_use` must not both be
enabled.

## 18. Jnkie Dashboard/API: Key Properties

| Field | Type or limit | Description |
| --- | --- | --- |
| `provider_id` | integer | Required provider used for generation. |
| `service_id` | integer or null | Optional service assignment. |
| `key_name` | string or null, max. 255 | Internal key name. |
| `validity_minutes` | integer or null | Lifetime; `0` or `null` means unlimited. |
| `expires_at` | ISO-8601 or null | Explicit expiration date when updating a key. |
| `hwid` | string or null | Pre-binds one HWID. |
| `hwids` | string[] | Pre-binds or replaces multiple HWIDs. |
| `discord_id` | 17-19 digits or null | Associates a Discord user. |
| `is_premium` | boolean | Creates or marks a premium key. |
| `one_time_use` | boolean | Allows one successful use. |
| `expiry_on_first_use` | boolean | Starts expiration after first use. |
| `no_hwid` | boolean | Disables HWID enforcement. |
| `hwid_limit` | integer or null, max. 100 | `0` or `null` means unlimited. |
| `is_invalidated` | boolean | Revokes the key when updating it. |

Batch generation additionally supports:

```text
amount: 1 to 100
```

## 19. Jnkie Runtime Variables

After the official Jnkie script runs successfully, these global values may be
available:

| Variable | Type | Description |
| --- | --- | --- |
| `JD_IS_PREMIUM` | boolean | Whether the validated key is premium. |
| `JD_EXPIRES_AT` | number | Expiration time as a Unix timestamp. |
| `JD_DISCORD_ID` | string | Associated Discord ID. |
| `JD_DISCORD_USERNAME` | string | Associated Discord username. |
| `JD_CREATED_AT` | number | Creation time as a Unix timestamp. |
| `JD_REASON` | string | Usually `"Key validation"` or `"Keyless"`. |

Example:

```lua
if getgenv().JD_IS_PREMIUM then
    print("Premium features enabled")
end

local expiresAt = getgenv().JD_EXPIRES_AT
if type(expiresAt) == "number" then
    print("Remaining seconds:", math.max(0, expiresAt - os.time()))
end
```

## 20. Runtime State Used by Sakura

| Variable | Description |
| --- | --- |
| `getgenv().SCRIPT_KEY` | Contains the validated key or `"KEYLESS"` after success. |
| `getgenv().SakuraUI` | References the loaded Sakura API table. |
| `getgenv().SakuraUILoaded` | Indicates whether the Sakura UI is considered loaded. |
| `getgenv().SakuraClosed` | Becomes `true` when the UI is explicitly closed. |

Do not prefill `SCRIPT_KEY` with an unvalidated key. `LaunchJunkie` validates an
existing value against the configured service before trusting it.

## 21. Security

- Never include a Jnkie REST API bearer token in a Roblox loader.
- REST API credentials belong only on a protected server.
- A public Roblox loader should only use `library.lua`, the service,
  identifier, provider, and user-entered key.
- Only set `getgenv().SCRIPT_KEY` after successful validation.
- Prefer the official Jnkie download flow or another protected loader for the
  actual script payload.
- Use a different `Sakura.Storage.FileName` for each service.
- Do not force `Keyless = true` unless bypassing dashboard detection is
  intentional.

## 22. Troubleshooting

### The Get Key button does not return a URL

Check:

1. `Service` is spelled exactly as expected.
2. `Identifier` is set.
3. `Provider` matches the Jnkie provider.
4. The provider is active.
5. The request is not rate-limited.
6. The executor supports `request`, `http_request`, or `syn.request`.

### A valid key is rejected

Check:

1. The key belongs to the configured service.
2. The identifier matches the loader.
3. The HWID limit has not been reached.
4. The key is not expired or invalidated.
5. A premium service is using a premium key.
6. Different services use different storage file names.

### Keyless access is not detected

Check:

1. `Sakura.Options.Keyless = nil`.
2. `keyless_mode` is enabled for the service.
3. The current weekday is allowed by `keyless_weekdays`.
4. Service and identifier values match.
5. Jnkie is reachable.

## 23. Official Sources

- Jnkie External Loader:
  https://docs.jnkie.com/roblox-sdk/external-loader
- Jnkie Runtime Variables:
  https://docs.jnkie.com/roblox-sdk/runtime-variables
- Jnkie Services:
  https://docs.jnkie.com/rest-api/services
- Jnkie Providers:
  https://docs.jnkie.com/rest-api/providers
- Jnkie Keys:
  https://docs.jnkie.com/rest-api/keys
- Current Roblox library:
  https://jnkie.com/sdk/library.lua
