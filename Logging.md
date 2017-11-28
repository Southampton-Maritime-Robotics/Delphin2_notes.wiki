What happens on Delphin2 is logged in several ways:
 * The actual ros relevant data is logged with rosbag
 * The cpu load and memory usage is logged with a small script that logs the output of linux system analysis tools
 * The shell output where ros is launched is logged via screen on delphin2
 * The shell output where ros is launched is also logged on the laptop of the operator, so in case of the vehicle not re-surfacing, a log is available for analysis

## rosbag logging
### how to start it
Currently, rosbag is started separately from the main launch file, in a bash script that controls the timing of recordings, however launching it in a launch script will work similarly, needing the same set of options.
`rosbag record --split --size=2000 -a -x "/octomap_full(.*)" -o ${logpath}${fileprefix}`

###### `--split --size=2000`
 * at the moment this is just in as a precaution, since the actual rosbag file size is currently around 500 Mb (originally this was added because whole maps were recorded by accident, see below)
 * the current version of rosbag crashes after recording 2gb of data
 * generally it is good to not record too large file, so starting a new file after 2gb is a good idea, however, it seems that in the current version of rosbag some data is lost

###### `-a -x "/octomap_full(.*)" `
 * record all messages, except those starting with `/octomap_full`
 * the regex for removing the octomap topics was added since it lead to recording full octomap maps every time they were published over a topic, which inflated the recorded rosbags with several gigabites of maps

###### `-o ${logpath}${fileprefix}`
 * save to the location given by the variables logpath and fileprefix
 * since the option is `-o` (not `-O`), rosbag will automatically add the current date/time in the filename
