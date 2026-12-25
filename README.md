# Ortholinear Code EN/DE for FUTO Keyboard

A custom QWERTY layout for [FUTO Keyboard](https://keyboard.futo.tech/) on Android.
The keys sit in a straight 10-column grid, like on an ortholinear or column-staggered keyboard.
Programming symbols are on long-press under the letters, and so are the German letters.

<img src="keyboard.png" alt="The layout on a phone: number row, three straight letter rows with a symbol in the corner of each key, and a bottom row with Esc, emoji, shift, space, backspace and enter" width="400">

```
 1     2     3     4     5     6     7     8     9     0
 q ?   w =   e {   r }   t '   y #   u &   i !   o %   p +
 a @   s *   d (   f "   g )   h <   j $   k |   l >   -
 z \   x ^   c [   v ]   b `   n ~   m _   , ;   . :   /
 Esc   Emoji   Shift   Space   Backspace   Enter
```

The second character on each key is what you get when you hold it.
Slide to the side while holding for the others:

| Key | Also on long-press |
|---|---|
| `a` `o` `u` | `ä` `ö` `ü` |
| `s` | `ß` |
| `e` | `€` |
| `p` | `§` |
| `m` | `µ` |
| `o` | `ø` |

Shift on `-` `,` `.` `/` gives `_` `<` `>` `?`.
Shift does nothing on the number row.

## Install

1. In the FUTO Keyboard settings, open **Help & Feedback** and tap the version code about eight times.
   **Developer Settings** appears in the settings menu.
2. Open **Developer Settings > Custom layouts > Create new layout**.
3. Set the language, for example `en_US` or `de`.
4. Replace the example under **Layout YAML** with the contents of [`ortholinear_code_en_de.yaml`](ortholinear_code_en_de.yaml).
5. Try it in **Test the layout**, then tap **Save**.
6. Long-press the space bar in any text field and pick the layout.

## English and German suggestions together

1. Open **Languages & Models** and add German.
2. German has no built-in dictionary: tap **Dictionary** under German, choose **Explore**, download the file and import it.
3. Tick **Multilingual Typing** for both English and German.

## Notes

- Esc is sent as a text character, because FUTO Keyboard has no Esc key code.
  It is meant for terminal apps and does nothing useful elsewhere.
- There is no symbols page, since every symbol is on a letter.
- The emoji key follows FUTO's action key setting, so it can also be voice input, the clipboard or another action.
- The layout was written against FUTO Keyboard 0.1.30.

## License

Apache 2.0, the same as [FUTO's own layouts](https://github.com/futo-org/futo-keyboard-layouts).
