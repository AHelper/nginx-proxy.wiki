Hey, this is a fork of nginx-proxy where I can fix things.

## Branch Policy
* `testing-<issue-number>(-<num>)`: Working branch for ideas/fixes for an issue
* `fix-<issue-number>(-<num>)`: Fixes for an issue, should be reliable
* `feature-<desc/issue-num>`: Improvement, possibly relating to an issue

## Goals
### fix-438
* [x] Match networks between CurrentContainer and a particular container in a single statement, able to check if no matches exist
* [x] Ignore network-based matching if not supported (pre-v1.9.x)
* [x] Fallback if can't find CurrentContainer (may issue a change to docker-gen to allow a way to always get the CurrentContainer struct)
* [x] Skip generating upstream/server blocks if unreachable
* [ ] Match by host port if accessible that way

I run my own CI tests against the fixes here, a job on Jenkins is [located here](http://jenkins.ahelper.me/view/nginx-proxy/job/nginx-proxy-test/)