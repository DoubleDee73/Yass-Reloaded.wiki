The song wizard helps you create new songs. This wiki page will explain the steps of the wizard.
Select File → New or hit <kbd>CTRL</kbd><kbd>N</kbd> to open the Song Wizard
# Defaults
Go to Extras → Preferences → Wizard → Song Creation Defaults to configure default behaviour of the wizard
- Default Creator: Put in your nickname. This way, the #CREATOR tag will always be set to this value
- Song Creation with MIDI: Select how you want to use MIDI files to create your songs
   - Suggest usage of MIDI file: When this is selected, you will always be shown the "Import Melody" page in the wizard
   - Suggest manual input: When this option is selected, you will always be shown the "Import Melody" page, however the "Set tones manually" checkbox is always checked per default
   - Skip MIDI step: When this is selected, the "Import Melody" page will be skipped
# YouTube URL
Simply enter the URL of the YouTube video from which you want to create a song.
Note: This page will be skipped, if yt-dlp is not installed.
# Import Melody
Here you can enter the path to the MIDI file which contains the melody of the song. If you don't have a MIDI file, simply check the "Set tones manually" checkbox to skip this step
Note: This page will be skipped, if you have set "Skip MIDI step" in your Wizard defaults
## Choose Vocals
- Select the MIDI track that contains the vocal melody. You can use the "Play" button to pre-listen the track.
- If the vocal track is divided into mulitple tracks, select each of them and click the "Add" button
# Enter Lyrics
- Type in the lyrics or paste them from another source
- If you downloaded the audio from YouTube, the subtitles will be shown here
Note: If no subtitles had been uploaded to the YouTube video, it is possible, that auto-generated subtitles will have been downloaded. The quality of these lyrics usually leaves a lot to be desired and should be replaced by actual lyrics
# New Song
- You can now find the audio file for which you want to create a song
- If yt-dlp is configured, this will already be pre-filled with the path to the audio file that was downloaded from YouTube
- If you do not have any audio file just yet, check the "Audio will be added manually" checkbox
# Header Information
- At this point, you can enter basic song information, like title, artist, genre, language, BPM (if aubio is installed, aubio will try to detect the actual BPM), creator and year (Yass Reloaded will try to determine this by querying MusicBrainz)
# Choose Folder/Edition
- Depending on how you organize your songs, you can change the target folder as well as the edition here
# Finetuning
- This is the last step, before the song editor will be opened, here you can verify your header tags
- Open in Editor: If checked, the song will be opened in the editor
- Generally, Yass Reloaded will now move the files to the target song directory
