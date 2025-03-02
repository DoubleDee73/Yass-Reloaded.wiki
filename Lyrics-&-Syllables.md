# Splitting Words into Syllables
Creating songs not only involves placing note heights and lengths. It also involves editing lyrics. Usually, when tapping a song (= the process of assigning words and syllables to a certain time within the song), whichever tool you are using has pre-split the words into syllables (or you may have even done that yourself). Sometimes, you may have missed to split a word, and therefore need to split it when finetuning.

## Splitting Notes
You can split notes, by hovering the mouse pointer over the note:
<img width="501" alt="image" src="https://github.com/user-attachments/assets/405db105-2eab-4956-b9f2-7e3d0180c15b" />


## TeX-Hyphenator
Yass Reloaded comes with a built-in hyphenator, that can split words into syllables. Currently this works in English, Spanish, French, German, Italian, Portuguese, Polish and Swedish. If you're language is missing, you can request it via the GitHub issues

## Syllable Dictionary
As the TeX-Hyphenator splits words based on orthographic rules, rather than syllables that can be sung, it is recommended, that you install the syllable dictionaries, that come with [UltraStar-Creator](https://github.com/UltraStar-Deluxe/UltraStar-Creator).
If installed, Yass Reloaded will try to find the dictionaries in the common install directories. Currently supported languages are English, Spanish, French, German, Italian, Portuguese, Polish and Swedish.

- Language: Select the language of the syllable dictionary
- Search Term: Enter a search term. All existing words that start with the search term will then be filtered. If the search term is preceded by an asterisk wildcard, all words that include the search term will be filtered
- Word list: Words that are included in the dictionary are listed here. When clicking on an entry, a copy of the word will be displayed in the "Edit Word" text field, where it can be modified
- Edit Word: Enter a word to be added or edited
- Separator: Toggle insertion/removal of a separator character. Clicking this button will add a separator at the current cursor position, if there is already a separator character at the current position, the separator will be removed
- Delete Word: Select a word from the list and click this button, to remove the entry from the dictionary
- Save: Clicking this button will save the changes in the dictionary
- Close: Closes this dialog

# Adding words from the Editor to the Syllable Dictionary
While editing or creating a song, you may come across a word, that is not yet included in the syllable dictionary. 
1. Split the word into the desired syllables.
2. Highlighting the syllables in the editor 
<img width="276" alt="image" src="https://github.com/user-attachments/assets/c3d7716c-9fc3-426f-b4e7-e0f0a73719c0" />


3. Select "Lyrics" → "Add to Syllables Dictionary" (or alternatively using the keyboard shortcut <kbd>CTRL</kbd><kbd>SHIFT</kbd><kbd>H</kbd>) will add the dictionary.
<img width="254" alt="image" src="https://github.com/user-attachments/assets/1bb4464d-ec8b-4ac2-835a-41eb3c02f83f" />

4. The syllable dictionary will then open and highlight the word you just added.

## Notes
- If you highlight more than one word, that only the first word will be highlighted
- Notes, that start with a tilde (~) will be concatenated with the previous syllable part. 
  Example: When highlighting the notes "high", "ligh" and "~t", the second and the third note will be concatenated. The word will then be added as "high•light". Notes, that only consist of tildes will be ignored.
