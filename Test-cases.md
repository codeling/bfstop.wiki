Scenarios to run through when testing a new version or a test release in a test environment (not on a production site!). Automated tests cover much of this (see [tests/README.md](https://github.com/codeling/bfstop/blob/main/tests/README.md)), but a run on a real site with a real browser and mail server still finds things they don't.

# All versions
## Test infinite block duration
## Test custom block message
## Test 5 minute block duration
## Test user block notification
### Test unblock via user block notification
## Test administrator block notification
## Test administrator failed login notification
## Test "Test email notification"
## Test failed login list
## Test blocked list
### Test unblock via block list

# BFStop 2.x
## Test the update from 1.5.x (settings moved to the component, notices shown, block and allow list still work)
## Test distributed attack on one account (addresses blocked sooner)
## Test risk score (known address gets more attempts; "admin" and missing User-Agent fewer)
## Test progressive block duration and "Permanent after"
## Test block modes "Reporting Only", "Login Only", "Full Site", "Full Site + .htaccess"
### Test password reset and unblock link reachable while blocked ("Full Site")
### Test "Check .htaccess" (working, ignored with AllowOverride None)
### Test nginx deny file
## Test logins through the Web Services API (HTTP Basic, API token) and "Active for"
## Test IPv6 client blocked by its network
## Test behind a proxy (address check on the proxy tab, forged header ignored)
## Test unblock link: confirmation needed, refused from another address, without $live_site not sent
## Test username statistics and "Delete Stale Usernames"
## Test "Delete Old Entries" of the failed logins
## Test log view: prune and clear
## Test maintenance task in the Task Scheduler (and fallback with the task disabled)
## Test User Actions Log entries
## Test on PostgreSQL

# BFStop 1.x
## Test delay
