`stop:	Disconnects all publishers and subscribers, closes all channels and stops the service.

chn:	Controls the existing channels.
	If no option is specified, this command lists the existing channels.
	Usage: chn [option]
	Options:
	   -c:	Closes the channel with the provided id
		Usage: chn -c<channel_id>
		Example: chn -cmyChannelId
	   -s:	Shows the current permission status for publishers to create new channels.
		Usage: chn -s
	   -p:	Changes the current permission status for publishers to create new channels.
		Usage: chn -p

pub:	Controls publishers.
	If no option is specified, this command lists all registered publishers.
	Usage: pub [option]
	Options:
	   -f:	Filters the list of publishers by channel.
		Usage: pub -f<channel_id>
		Example: pub -fmyChannelId

sub:	Controls subscribers.
	If no option is specified, this command lists all registered subscribers.
	Usage: sub [option]
	Options:
	   -f:	Filters the list of subscribers by channel.
		Usage: sub -f<channel_id>
		Example: sub -fmyChannelId`