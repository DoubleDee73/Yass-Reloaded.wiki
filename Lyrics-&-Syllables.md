# Splitting Words into Syllables
Creating songs not only involves placing note heights and lengths. It also involves editing lyrics. Usually, when tapping a song (= the process of assigning words and syllables to a certain time within the song), whichever tool you are using has pre-split the words into syllables (or you may have even done that yourself). Sometimes, you may have missed to split a word, and therefore need to split it when finetuning.

## Splitting Notes
You can split notes, by hovering the mouse pointer over the note:

<img width="483" alt="image" src="https://github.com/user-attachments/assets/a6b157be-249a-41fe-baaf-2bd05cd8fd65" />

A preview where the splitting point will be is shown. Click to confirm the split.
Alternatively, you can simply hit the minus key <kbd>-</kbd> to split the note. The split point will depend on the estimated amount of syllables: If there are one or two syllables, the split point will be exactly in the middle. If there are three syllables, it will split at a third of the length of the note. If there are four syllables, it will split at a quarter of the length of the notec, and so on.

If a word consists of one syllable, or no syllables can be detected, the word will be put into the first note and a tilde in the second.

If a word consists of more syllables, the first syllable will be put in the first note, and the remaining syllables in the second.

<img width="478" alt="image" src="https://github.com/user-attachments/assets/77303e39-ca04-4847-8952-14a550e74439" />


# TeX-Hyphenator
Yass Reloaded comes with a built-in hyphenator, that can split words into syllables. Currently this works in English, Spanish, French, German, Italian, Portuguese, Polish and Swedish. If you're language is missing, you can request it via the GitHub issues

# Syllable Dictionary
As the TeX-Hyphenator splits words based on orthographic rules, rather than syllables that can be sung, it is recommended, that you install the syllable dictionaries, that come with [UltraStar-Creator](https://github.com/UltraStar-Deluxe/UltraStar-Creator).
If installed, Yass Reloaded will try to find the dictionaries in the common install directories. Currently supported languages are English, Spanish, French, German, Italian, Portuguese, Polish and Swedish.

The Syllable Dictionary can be opened by selecting "Extras" → "Syllable Dictionary".

<img width="590" alt="image" src="https://github.com/user-attachments/assets/27cebb8e-7ec5-4bdd-9678-a3eb7d0f2fe4" />

- Language: Select the language of the syllable dictionary
- Search Term: Enter a search term. All existing words that start with the search term will then be filtered. If the search term is preceded by an asterisk wildcard, all words that include the search term will be filtered
- Word list: Words that are included in the dictionary are listed here. When clicking on an entry, a copy of the word will be displayed in the "Edit Word" text field, where it can be modified
- Edit Word: Enter a word to be added or edited
- Separator: Toggle insertion/removal of a separator character. Clicking this button will add a separator at the current cursor position, if there is already a separator character at the current position, the separator will be removed. Alternatively, you can type in the Pipe character <kbd> | </kbd> in the "Edit Word" text field to add a separator
- Delete Word: Select a word from the list and click this button, to remove the entry from the dictionary
- Save: Clicking this button will save the changes in the dictionary
- Close: Closes this dialog

## Adding words from the Editor to the Syllable Dictionary
While editing or creating a song, you may come across a word, that is not yet included in the syllable dictionary. 
1. Split the word into the desired syllables.
2. Highlighting the syllables in the editor 
<img width="276" alt="image" src="https://github.com/user-attachments/assets/c3d7716c-9fc3-426f-b4e7-e0f0a73719c0" />


3. Select "Lyrics" → "Add to Syllables Dictionary" (or alternatively using the keyboard shortcut <kbd>CTRL</kbd><kbd>SHIFT</kbd><kbd>H</kbd>) will add the dictionary.
<img width="254" alt="image" src="https://github.com/user-attachments/assets/1bb4464d-ec8b-4ac2-835a-41eb3c02f83f" />

4. The syllable dictionary will then open and highlight the word you just added.

## Custom Language Dictionaries
If your song is in a language, that is currently not supported by Yass Reloaded or Ultrastar Creator, you can still build your own dictionary. Make sure, that the #LANGUAGE tag is set for your song, and simply add a word to the dictionary as described above. A dictionary file will be saved in your user directory /users/<username>/.yass/<newLanguage>.txt

## Notes
- If you highlight more than one word, that only the first word will be highlighted
- Notes, that start with a tilde (~) will be concatenated with the previous syllable part. 
  Example: When highlighting the notes "high", "ligh" and "~t", the second and the third note will be concatenated. The word will then be added as "high•light". Notes, that only consist of tildes will be ignored.
