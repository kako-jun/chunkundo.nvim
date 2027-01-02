# chunkundo.nvim

[日本語](README.ja.md)

[![Tests](https://github.com/kako-jun/chunkundo.nvim/actions/workflows/test.yml/badge.svg)](https://github.com/kako-jun/chunkundo.nvim/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/kako-jun/chunkundo.nvim)](https://github.com/kako-jun/chunkundo.nvim/releases/latest) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<p>
  <a href="https://nostalgic.llll-ll.com"><img src="https://api.nostalgic.llll-ll.com/visit?action=increment&id=github-b70c5132&format=image&theme=github" alt="Visitors" align="middle"></a>
  <a href="https://nostalgic.llll-ll.com/yokoso"><img src="https://api.nostalgic.llll-ll.com/yokoso?action=get&id=github-b70c5132&format=image" alt="Welcome" align="middle"></a>
</p>

<p>
  <a href="https://idle-agent-hub.llll-ll.com/"><img src="https://idle-agent-hub.llll-ll.com/badge/navy.webp" width="160" alt="Spare tokens? (idle-agent-hub)"></a>
</p>

Batch consecutive edits into single undo units for Neovim.

> *accidentally presses u* "Hey Chunk, calm down!" - The Goonies

<!-- TODO: Add demo gif to assets/ -->

## Features

- **Time-based chunking**: Automatically break undo after typing pause
- **Word-based chunking**: Break on space/enter (like word boundaries)
- **Auto-adjust**: Learn your typing pattern and adjust interval automatically
- **Statusline integration**: See chunking activity in your statusline
- **Full chillout.nvim integration**: Uses all three features (debounce, throttle, batch)

## Requirements

- Neovim >= 0.10
- [chillout.nvim](https://github.com/kako-jun/chillout.nvim)

Run `:checkhealth chunkundo` to verify your setup. See `:help chunkundo` for full documentation.

## Installation

### lazy.nvim

```lua
{
  "kako-jun/chunkundo.nvim",
  dependencies = { "kako-jun/chillout.nvim" },
  config = function()
    require("chunkundo").setup()
  end,
}
```

### packer.nvim

```lua
use {
  "kako-jun/chunkundo.nvim",
  requires = { "kako-jun/chillout.nvim" },
  config = function()
    require("chunkundo").setup()
  end,
}
```

## Usage

```lua
require("chunkundo").setup({
  enabled = true,           -- enable on startup (default: true)

  -- Time-based chunking
  interval = 300,           -- ms of pause before new undo block (default: 300)
  max_chunk_time = 10000,   -- ms before forced chunk break (default: 10000)
  auto_adjust = true,       -- learn interval from typing pattern (default: true)

  -- Character-based chunking
  break_on_space = true,    -- break on space, tab, enter, full-width space (default: true)
  break_on_punct = true,    -- break on punctuation .,?!;: and 。、，？！ (default: true)
})
```

That's it! Now your edits are automatically chunked.

## The Problem

By default, Neovim treats **an entire insert session as one undo unit**. Type 10 lines, press Esc, then undo - everything disappears at once:

```
Type: (many lines of code...)
Esc
u → ALL GONE! Your work... destroyed in one keystroke.
```

Just like Chunk from The Goonies who accidentally ruins everything, one careless `u` can wipe out your progress.

## The Solution

chunkundo.nvim **breaks your insert session into smaller chunks** by time and word boundaries. Even in a long editing session, you can undo incrementally:

```
Type: function hello()   (pause 300ms)   print("world")   (pause)   end
Undo: end → print("world") → function hello()
      ↑ Undo step by step, not all at once!
```

**No similar plugin exists for Neovim.** This is a unique solution powered by [chillout.nvim](https://github.com/kako-jun/chillout.nvim)'s debounce, throttle, and batch functions.

## Commands

> **Note**: The `:ChunkUndo` command is registered when `setup()` is called.

| Command | Description | Persistence |
|---------|-------------|-------------|
| `:ChunkUndo enable` | Enable chunking | Session only |
| `:ChunkUndo disable` | Disable chunking | Session only |
| `:ChunkUndo toggle` | Toggle on/off | Session only |
| `:ChunkUndo status` | Show current status | - |
| `:ChunkUndo show` | Show statusline | Session only |
| `:ChunkUndo hide` | Hide statusline | Session only |
| `:ChunkUndo interval` | Show current interval (incl. learned) | - |
| `:ChunkUndo interval 500` | Set interval to 500ms | Session only |
| `:ChunkUndo auto` | Show auto-adjust status | - |
| `:ChunkUndo auto on` | Enable auto-adjust | Session only |
| `:ChunkUndo auto off` | Disable auto-adjust | Session only |
| `:ChunkUndo space` | Show break on space status | - |
| `:ChunkUndo space on` | Enable break on space/enter | Session only |
| `:ChunkUndo space off` | Disable break on space/enter | Session only |
| `:ChunkUndo punct` | Show break on punctuation status | - |
| `:ChunkUndo punct on` | Enable break on punctuation | Session only |
| `:ChunkUndo punct off` | Disable break on punctuation | Session only |

For **permanent** changes, modify your setup:

```lua
require("chunkundo").setup({
  interval = 500,           -- permanent: change default interval
  enabled = false,          -- permanent: start disabled
  auto_adjust = false,      -- permanent: disable auto-learning
  break_on_space = false,   -- permanent: disable word-based chunking
})
```

## API

| Function | Description | Persistence |
|----------|-------------|-------------|
| `enable()` | Enable chunking | Session only |
| `disable()` | Disable chunking | Session only |
| `toggle()` | Toggle on/off | Session only |
| `is_enabled()` | Returns boolean | - |
| `get_interval()` | Get configured interval (ms) | - |
| `set_interval(ms)` | Set interval (clears learned) | Session only |
| `get_effective_interval()` | Get actual interval (learned or configured) | - |
| `enable_auto_adjust()` | Enable auto-learning | Session only |
| `disable_auto_adjust()` | Disable auto-learning | Session only |
| `is_auto_adjust_enabled()` | Returns boolean | - |
| `statusline()` | Returns status string | - |
| `statusline_component` | For lualine (respects show/hide) | - |
| `show_statusline()` | Show statusline | Session only |
| `hide_statusline()` | Hide statusline | Session only |

## Statusline Integration

Add `statusline_component` to your statusline to see chunking activity:

```
u+5    -- Growing: 5 edits in current chunk
u=12   -- Confirmed: last chunk had 12 edits
u-     -- Disabled
u      -- Enabled, no activity yet
(empty) -- Hidden via :ChunkUndo hide
```

### lualine example

```lua
require("lualine").setup({
  sections = {
    lualine_x = { require("chunkundo").statusline_component },
  }
})
```

### Native statusline example

```lua
vim.opt.statusline = "%f %m %= %{%luaeval(\"require('chunkundo').statusline()\")%} "
```

## Auto-adjust Feature

chunkundo.nvim learns your typing pattern using **exponential moving average (EMA)**:

1. Collects edit timestamps every 5 seconds (using chillout.batch)
2. Analyzes pause patterns (100ms-5000ms pauses = "thinking pauses")
3. Calculates median pause (robust against outliers)
4. Adjusts interval to 80% of median (break just before pause ends)
5. Blends with previous value (EMA alpha=0.3) to prevent sudden changes

This means the more you use it, the better it fits your typing style!

Check learned interval:
```vim
:ChunkUndo interval
" Output: chunkundo: interval 245ms (learned), base 300ms
```

## chillout.nvim Integration

This plugin is a showcase for [chillout.nvim](https://github.com/kako-jun/chillout.nvim), using all three features:

| Feature | Usage |
|---------|-------|
| **debounce** | Detect typing pause, with maxWait for forced breaks |
| **throttle** | Limit statusline updates to 100ms for performance |
| **batch** | Collect 3 pauses to learn your typing pattern |

## Why "Chunk"?

Named after Chunk from The Goonies - the lovable character who accidentally ruins everything. Just like Chunk breaking the statue, one careless `u` can wipe out all your hard work. This plugin chunks your edits so you can undo incrementally, not catastrophically.

## Try the Demo

```bash
git clone https://github.com/kako-jun/chunkundo.nvim
cd chunkundo.nvim
nvim -u demo/init.lua
```

The demo will find chillout.nvim automatically if installed via lazy.nvim or packer. Otherwise, clone it to the same parent directory.

## Documentation

- [Help file](doc/chunkundo.txt) (`:help chunkundo`)

## Contributing

Issues and pull requests are welcome. Contributions are under the MIT License.

## Author

kako-jun

- https://llll-ll.com
- https://github.com/kako-jun

## License

MIT License. See [LICENSE](LICENSE).

Third-party materials (code, fonts, images, data) remain under their own licenses.
