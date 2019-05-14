Today's reading was about deploying React Native apps and some key differences between ios specific, android specific, and React code. Honestly there was not a lot of new content here.  These readings really just reiterated concepts I had already considered. But, since the reading req for the assignment require I put some effort into pretending I'm learning new stuff, I'll copy/paste some bullet points from the reading.

Concerning Updates:
### Over-the-Air (OTA)
An OTA update does pretty much what it says. You send an update out, the user downloads it, and the app updates — much like the web. 

### App Store
If you don’t want to send an update OTA or you’ve made a change that requires it (more on that later), you can update via the app store. Doing so means you use the regular tools (either iTunes Connect or Google Play Developer Console) to upload a new .ipa or .apk.

### When to use each?
I like to think about it in terms of SEMVER. If it’s a patch version (bug fix, minor improvement) it can go out OTA. If it’s a major or minor version change, I’m going to send it via the regular app store approval process.