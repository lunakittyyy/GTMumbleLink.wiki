# It never says it links in my Mumble chat log!
Check to make sure you have the Link plugin enabled in the Mumble plugin settings, and that "Link to Game and Transmit Position" is enabled.

If it still doesn't link when these are on, it's most likely that LinkHelper didn't load for whatever reason. Make sure that a ``LinkHelper`` file is in the same directory as your Gorilla Tag executable is in. If it is there, the options are toggled on, and it still doesn't link, please create a GitHub issue with logs explaining your problem as you may have discovered a bug.

# It links with Mumble, but I can't hear people positionally!
Make sure you have Positional Audio enabled in your Mumble "Audio Output" settings.

There is a currently known bug that sometimes causes players to not hear eachother with positional audio. If you have the option on, ask the player(s) to rejoin the room a few times.