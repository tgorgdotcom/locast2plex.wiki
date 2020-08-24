## Unable to login
Some users reported issues when logging in with special characters in the password.

## HTTPS error on obtaining GeoIP
- Fixed by upgrading to Python 2.7.9 in Windows (thanks mikeh143!)
- For Raspberry Pi users that also employ pihole, or anyone who employs ad-blocking at a router or passthrough server level, make sure you whitelist get.geojs.io (thanks borFSU!).  

## [Errno 99] Address not available


## [Errno 32] Broken pipe
This error occurs when you finished watching or recording a channel.  It's related to Pythons http serving module, and is only shown for logging purposes.  Should be safe to ignore.

## QNAP and Synology issues