# Sublime Text Cheat Sheet

## Installation and Setup

### Installation
```bash
# Ubuntu/Debian
wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | sudo apt-key add -
echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
sudo apt update && sudo apt install sublime-text

# macOS
brew install --cask sublime-text

# Windows
winget install SublimeHQ.SublimeText.4
```

### Package Control Installation
1. Open Command Palette: `Ctrl+Shift+P`
2. Type "Install Package Control"
3. Restart Sublime Text

## Essential Shortcuts

### General Navigation
| Shortcut | Action |
|----------|---------|
| `Ctrl+Shift+P` | Command Palette |
| `Ctrl+P` | Go to Anything |
| `Ctrl+G` | Go to Line |
| `Ctrl+R` | Go to Symbol |
| `Ctrl+;` | Go to Word in Current File |
| `Ctrl+Shift+R` | Go to Symbol in Project |
| `F12` | Go to Definition |
| `Alt+-` | Go Back |
| `Alt+Shift+-` | Go Forward |
| `Ctrl+M` | Go to Matching Bracket |

### File Operations
| Shortcut | Action |
|----------|---------|
| `Ctrl+N` | New File |
| `Ctrl+O` | Open File |
| `Ctrl+S` | Save File |
| `Ctrl+Shift+S` | Save As |
| `Ctrl+Alt+S` | Save All |
| `Ctrl+W` | Close File |
| `Ctrl+Shift+T` | Reopen Closed File |
| `Ctrl+Shift+N` | New Window |
| `Alt+O` | Switch File in Window |

### Editing Shortcuts
| Shortcut | Action |
|----------|---------|
| `Ctrl+D` | Select Word |
| `Ctrl+K+D` | Skip Selection |
| `Ctrl+U` | Soft Undo |
| `Ctrl+Shift+U` | Soft Redo |
| `Ctrl+L` | Select Line |
| `Ctrl+Shift+K` | Delete Line |
| `Ctrl+Shift+D` | Duplicate Line |
| `Ctrl+J` | Join Lines |
| `Ctrl+Shift+V` | Paste and Indent |
| `Ctrl+/` | Toggle Comment |
| `Ctrl+Shift+/` | Toggle Block Comment |

### Multiple Selections
| Shortcut | Action |
|----------|---------|
| `Ctrl+Click` | Add Cursor |
| `Ctrl+D` | Select Next Occurrence |
| `Ctrl+K+D` | Skip Current Occurrence |
| `Ctrl+Shift+L` | Split Selection into Lines |
| `Alt+F3` | Find All |
| `Ctrl+Alt+Up/Down` | Add Line Above/Below |
| `Shift+Right Click` | Add Cursor |

### Search and Replace
| Shortcut | Action |
|----------|---------|
| `Ctrl+F` | Find |
| `F3` | Find Next |
| `Shift+F3` | Find Previous |
| `Ctrl+I` | Incremental Find |
| `Ctrl+H` | Replace |
| `Ctrl+Shift+H` | Replace Next |
| `Ctrl+Shift+F` | Find in Files |
| `F4` | Next Result |
| `Shift+F4` | Previous Result |

### Text Manipulation
| Shortcut | Action |
|----------|---------|
| `Ctrl+K+U` | Upper Case |
| `Ctrl+K+L` | Lower Case |
| `F9` | Sort Lines |
| `Ctrl+F9` | Sort Lines (Case Sensitive) |
| `Ctrl+Shift+J` | Select to Indentation |
| `Ctrl+]` | Increase Indent |
| `Ctrl+[` | Decrease Indent |

## Multiple Selections

### Advanced Multi-Selection
```text
1. Select word with Ctrl+D
2. Continue Ctrl+D to select more occurrences
3. Skip current with Ctrl+K+D
4. Edit all selections simultaneously
```

### Column Selection
```text
1. Hold Shift + Right Click drag
2. Or use Ctrl+Shift+Up/Down
3. Alt+Shift+Up/Down for block selection
```

### Selection Tips
- Use `Ctrl+L` to select entire lines
- Use `Ctrl+Shift+Space` to expand selection to scope
- Use `Ctrl+M` to select content between brackets

## Packages and Extensions

### Essential Packages
```text
# Install via Package Control (Ctrl+Shift+P → Package Control: Install Package)

Core Development:
- SideBarEnhancements
- BracketHighlighter
- SublimeLinter
- Emmet
- GitGutter
- Package Control

Language Support:
- TypeScript
- Python Improved
- JavaScript & NodeJS Snippets
- HTML-CSS-JS Prettify
- Sass
- SCSS

Productivity:
- AdvancedNewFile
- AutoFileName
- All Autocomplete
- DocBlockr
- Origami (pane management)
- Terminus (terminal integration)

Themes:
- Material Theme
- Dracula Color Scheme
- Monokai Pro
- Agila Theme
```

### Package Installation via Command Line
```bash
# Install Package Control from command line
import urllib.request,os,hashlib; h = '6f4c264a24d933ce70df5dedcf1dcaee' + 'ebe013ee18cced0ef93d5f746d80ef60'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); urllib.request.install_opener( urllib.request.build_opener( urllib.request.ProxyHandler()) ); by = urllib.request.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); print('Error validating download (got %s instead of %s), please try manual install' % (dh, h)) if dh != h else open(os.path.join( ipp, pf), 'wb' ).write(by)
```

## Build Systems

### Creating Custom Build System
```json
{
    "name": "Node.js",
    "shell_cmd": "node \"$file\"",
    "file_regex": "^[ ]*File \"(...*?)\", line ([0-9]*)",
    "working_dir": "$file_path",
    "selector": "source.js",
    
    "variants": [
        {
            "name": "Run with Arguments",
            "shell_cmd": "node \"$file\" --arg1 --arg2"
        }
    ]
}
```

### Common Build Systems
```json
// Python Build System
{
    "shell_cmd": "python3 -u \"$file\"",
    "file_regex": "^[ ]*File \"(...*?)\", line ([0-9]*)",
    "selector": "source.python"
}

// C++ Build System
{
    "shell_cmd": "g++ \"${file}\" -o \"${file_path}/${file_base_name}\" && \"${file_path}/${file_base_name}\"",
    "file_regex": "^(..[^:]*):([0-9]+):?([0-9]+)?:? (.*)$",
    "working_dir": "${file_path}",
    "selector": "source.c++"
}

// Java Build System
{
    "shell_cmd": "javac \"$file\" && java \"${file_base_name}\"",
    "file_regex": "^(...*?):([0-9]*):?([0-9]*)",
    "working_dir": "${file_path}",
    "selector": "source.java"
}
```

### Build System Shortcuts
| Shortcut | Action |
|----------|---------|
| `Ctrl+B` | Build |
| `Ctrl+Shift+B` | Build With |
| `Ctrl+Break` | Cancel Build |
| `F7` | Build (alternative) |

## Configuration and Customization

### Preferences Settings
```json
{
    "color_scheme": "Packages/Color Scheme - Default/Monokai.tmTheme",
    "font_face": "Consolas",
    "font_size": 12,
    "font_options": ["subpixel_antialias"],
    "tab_size": 4,
    "translate_tabs_to_spaces": true,
    "detect_indentation": true,
    "auto_indent": true,
    "smart_indent": true,
    "indent_to_bracket": true,
    "trim_trailing_white_space_on_save": true,
    "ensure_newline_at_eof_on_save": true,
    "line_numbers": true,
    "gutter": true,
    "margin": 0,
    "fold_buttons": true,
    "fade_fold_buttons": true,
    "rulers": [80, 120],
    "spell_check": false,
    "word_wrap": "auto",
    "wrap_width": 0,
    "word_separators": "./\\()\"'-:,.;<>~!@#$%^&*|+=[]{}`~?",
    "line_padding_top": 1,
    "line_padding_bottom": 1,
    "scroll_past_end": true,
    "move_to_limit_on_up_down": false,
    "draw_minimap_border": true,
    "always_show_minimap_viewport": false,
    "highlight_line": true,
    "caret_style": "smooth",
    "caret_extra_width": 1,
    "caret_extra_top": 0,
    "caret_extra_bottom": 0,
    "match_brackets": true,
    "match_brackets_content": true,
    "match_brackets_square": true,
    "match_brackets_braces": true,
    "match_brackets_angle": false,
    "match_tags": true,
    "match_selection": true,
    "line_numbers": true,
    "word_wrap": true,
    "auto_complete": true,
    "auto_complete_size_limit": 4194304,
    "auto_complete_delay": 50,
    "auto_complete_selector": "source - comment, meta.tag - punctuation.definition.tag.begin",
    "auto_complete_triggers": [ {"selector": "text.html", "characters": "<"} ],
    "auto_complete_commit_on_tab": true,
    "auto_complete_with_fields": false,
    "auto_complete_cycle": false,
    "draw_white_space": "selection",
    "draw_indent_guides": true,
    "indent_guide_options": ["draw_normal"],
    "default_encoding": "UTF-8",
    "fallback_encoding": "Western (Windows 1252)"
}
```

### Key Bindings Customization
```json
[
    { "keys": ["ctrl+shift+r"], "command": "reveal_in_side_bar" },
    { "keys": ["ctrl+alt+up"], "command": "select_lines", "args": {"forward": false} },
    { "keys": ["ctrl+alt+down"], "command": "select_lines", "args": {"forward": true} },
    { "keys": ["ctrl+shift+alt+p"], "command": "show_scope_name" },
    { "keys": ["f12"], "command": "goto_definition" },
    { "keys": ["ctrl+f12"], "command": "goto_reference" }
]
```

## Snippets

### Creating Custom Snippets
```xml
<snippet>
    <content><![CDATA[
console.log('${1:message}');$0
]]></content>
    <tabTrigger>cl</tabTrigger>
    <scope>source.js</scope>
    <description>Console Log</description>
</snippet>
```

### Snippet Variables
```text
$TM_FILENAME - The filename of the file being edited
$TM_FILEPATH - The full path to the file being edited
$TM_DIRECTORY - The directory of the file being edited
$TM_LINE_INDEX - The zero-based line number
$TM_LINE_NUMBER - The one-based line number
$TM_CURRENT_LINE - The contents of the current line
$TM_SELECTED_TEXT - The currently selected text
$TM_CURRENT_WORD - The current word under the cursor
$TM_SOFT_TABS - YES if translate_tabs_to_spaces is true
$TM_TAB_SIZE - The number of spaces per-tab
```

## Project Management

### Project Settings
```json
{
    "folders":
    [
        {
            "path": "/path/to/project",
            "folder_exclude_patterns": ["node_modules", ".git"],
            "file_exclude_patterns": ["*.log", "*.tmp"]
        }
    ],
    "settings":
    {
        "tab_size": 2,
        "translate_tabs_to_spaces": true
    },
    "build_systems":
    [
        {
            "name": "Project Build",
            "shell_cmd": "make"
        }
    ]
}
```

### Workspace Management
- Save projects with `Project → Save Project As`
- Switch projects with `Ctrl+Alt+P`
- Recent projects in `Project → Recent Projects`

## Best Practices and Tips

### Performance Optimization
```json
// Settings for large files
{
    "index_files": true,
    "index_workers": 0,
    "preview_on_click": false,
    "atomic_save": false,
    "tree_animation_enabled": false
}
```

### Code Organization
- Use projects to organize related files
- Create build systems for common tasks
- Use snippets for repetitive code patterns
- Organize packages by functionality

### Productivity Tips
1. **Master Goto Anything**: `Ctrl+P` for files, `@` for symbols, `:` for lines
2. **Use multiple selections**: Transform multiple instances simultaneously
3. **Learn regex search**: Use `Alt+R` in find dialog
4. **Customize key bindings**: Create shortcuts for frequently used commands
5. **Use command palette**: `Ctrl+Shift+P` to access all features
6. **Split editing**: `Alt+Shift+2` for two columns
7. **Distraction-free mode**: `Shift+F11`

### Code Quality
- Install SublimeLinter for real-time error detection
- Use Emmet for HTML/CSS shortcuts
- Configure auto-formatting on save
- Use GitGutter for version control visualization

## Troubleshooting Common Issues

### Package Control Issues
```text
1. Reinstall Package Control
2. Check console for errors: Ctrl+`
3. Clear package cache: Preferences → Browse Packages → User → Remove Package Control.cache
```

### Performance Issues
```text
1. Disable unused packages
2. Exclude large directories from indexing
3. Reduce auto_complete_size_limit
4. Disable file indexing for large projects
```

### Encoding Issues
```text
1. Set default encoding in preferences
2. Use File → Save with Encoding
3. Check file → Reopen with Encoding
```

### Theme/Color Issues
```text
1. Verify theme installation
2. Check color scheme path
3. Restart after theme changes
4. Use default theme to troubleshoot
```

## Advanced Features

### Regex Search and Replace
```regex
# Find all function declarations
function\s+(\w+)\s*\(

# Replace with arrow function
const $1 = (
```

### Vintage Mode (Vim Emulation)
```json
{
    "ignored_packages": [], // Remove "Vintage" to enable
    "vintage_start_in_command_mode": true,
    "vintage_ctrl_keys": true
}
```

### Macro Recording
1. `Ctrl+Q` to start recording
2. Perform actions
3. `Ctrl+Q` to stop
4. `Ctrl+Shift+Q` to play back

### Plugin Development
```python
# Example plugin structure
import sublime
import sublime_plugin

class ExampleCommand(sublime_plugin.TextCommand):
    def run(self, edit):
        self.view.insert(edit, 0, "Hello, World!")
```

## Official Documentation Links

- [Sublime Text Documentation](https://www.sublimetext.com/docs/)
- [Package Control](https://packagecontrol.io/)
- [Unofficial Documentation](https://sublime-text-unofficial-documentation.readthedocs.io/)
- [API Reference](https://www.sublimetext.com/docs/api_reference.html)
- [Community Forum](https://forum.sublimetext.com/)
- [Packages Repository](https://github.com/SublimeText)
- [Color Schemes](https://packagecontrol.io/browse/labels/color%20scheme)
- [Themes](https://packagecontrol.io/browse/labels/theme)