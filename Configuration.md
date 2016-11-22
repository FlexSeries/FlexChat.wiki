# Channel Configuration

- `name` - The full name of the channel that will show to users.
- `tag` - A short name for the channel that can be used instead of the name when players switch channels. Also can appear in chat formats.
- `color` - The default color for the channel. Will color the tag in the channel list and will color chat messages (in the default chat format).

## Provider-specific Configuration

### vanilla

- `chat radius` - The maximum distance a player can be from the sender in order to receive their messages.
    - A value of 0 will make the chat global.
    - Setting this option will affect the players that show up in the channel information command.

