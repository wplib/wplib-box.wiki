
# WPLib Box's Development Approach 
_(These principles apply to our process prior to when we reach version 1.0.)_
## Frequent Releases
Our development approach is to create frequent `0.x` releases as we work towards version `1.0`. Currently we plan a new release approximately once every three (3) weeks, although the distance between some releases may take longer as our client obligations override our ability to stay on deadline.

## The Smallest Next Thing
For each of these releases we ask ourselves what is the _smallest thing_ we can do that will have a meaningful positive impact on either our existing users or new prospective users. And then we [schedule it as a milestone](https://github.com/wplib/wplib-box/milestones) and start working.  

## Flexible Priorities
Currently it is hard for us to look past the next milestone in specifics, as we are very aware of and interested in feedback from users; we'd rather be able to react to feedback when possible than put it off until after a really long time later.

## Move Fast, Resolve Issues Quickly
Also, given WPLIb Box is `pre-1.0` and we are moving fast, we may break things and/or implement a new feature where we have not thought through all the use-cases, but we'll move quickly to resolve any issues our fast moving creates and hopefully offer workarounds [via Slack](https://slackpass.io/wplib) or GitHub issues in the mean time. For example, we recently implemented Nginx as a Docker container but did not provide user access to update the Nginx config files _(but we plan to correct that the next release.)_  

## Until Version 1.0
However, as we get closer and closer to `1.0` we'll be breaking things less and less and we'll be implemented fewer new features that are not fully baked upon release.  It's basically our agile process of working towards a `1.0` release.