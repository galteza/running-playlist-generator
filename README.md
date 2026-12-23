# Running Playlist Generator

## Project Goal

Got into running for my fitness quite recently, but it was quite difficult pushing myself to build the habit without music at first. Why not synchronize my favorite music's beats to my running steps, and use music as my coach!

## Project Workflow

Script refreshes DAILY a set of running playlists for different BPM ranges (e.g., +-150BPM, +-160BPM) initilized on my Spotify account.
1. Invoke Spotify API to retrieve user's Liked songs
2. For every new song in the list, find its BPM via Tunebat.com
3. Sort into whichever playlist target songs are suited

## Thoughts

A bit of a shame Spotify took away the feature to source the song BPM directly via its API! Process could be much faster and easier. Might look into other databases for song BPMs!
