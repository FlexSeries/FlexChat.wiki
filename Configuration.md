# Channel Configuration (channels/*.channel.yml)

The configuration for a single channel.

- `name` (String) - The full name of the channel that will show to users.
    - Should not contain color codes
    - Must only contain numbers, letters, dashes, and underscores
- `tag` (String) - A short name for the channel that can be used instead of the name when players switch channels. Also can appear in chat formats.
    - Should not contain color codes
    - Must only contain numbers, letters, dashes, and underscores
- `color` (ChatColor) - The default color for the channel. 
    - Will color the tag in the channel list and will color chat messages (in the default chat format).
- `prefix` (boolean) - Whether or not to prefix chat messages in this channel with the chat prefix format defined in the global chat configuration (config-chat.yml).

## Provider-specific Configuration

### *(general)*

- `display name` - The display name for the provider for the {PROVIDER} chat variable. By default, the name of the provider will be used directly.

### vanilla

- `chat radius` - The maximum distance a player can be from the sender in order to receive their messages.
    - A value of 0 will make the chat global.
    - Setting this option will affect the players that show up in the channel information command.

----

# Chat Configuration (config-chat.yml)

The configuration for chat providers and formats.
- `providers.<provider>` - The configuration for a chat provider.
- `channel prefix.format` (string) - The format to use for channel information prefixes.
- `channel prefix.enabled` (boolean) - Whether or not to show the channel prefix on channels by default.
    - Can be overridden on a per-channel basis
- `channel prefix.force state` (boolean) - If true, will prevent channels from overriding the visibility of the channel prefix.