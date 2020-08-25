## Issues when setting up more than two instances of locast2plex
If you have trouble accessing either instance, check to see if the UUID that is reporting in the logs are different in both instances.  If they are the same, you can delete the `service_uuid` file in the locast2plex folder in one of the instances to regenerate a different UUID.


## Unable to login
Some users reported issues when logging in with special characters in the password.

## HTTPS error on obtaining GeoIP
- Fixed by upgrading to Python 2.7.9 in Windows (thanks mikeh143!)
- For Raspberry Pi users that also employ pihole, or anyone who employs ad-blocking at a router or passthrough server level, make sure you whitelist get.geojs.io (thanks borFSU!).  

## [Errno 99] Address not available

## [Errno 32] Broken pipe
This error occurs when you finished watching or recording a channel.  It's related to Pythons http serving module, and is only shown for logging purposes.  Should be safe to ignore.

## Other potential issues
- We've seen instances where locast2plex could conflict with actual HDHomerun devices, and disconnecting them temporarily fixed the issue.