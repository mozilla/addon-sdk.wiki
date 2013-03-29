Here's a proposal for how we manage version numbers now that we've landed and are shipping in Firefox.

# At the start of the six-week Firefox release cycle
* Tag master branch with "firefox-[NEWGECKOVERSION]-dev" (eg, "firefox-23-dev").
* (See open questions 1 and 2 for whether we need to do a merge every six weeks to track the code in Aurora/Beta.)

# For each weekly uplift
* Merge a green master branch cset to integration branch.
* Tag integration branch with "firefox-[CURRENTGECKOVERSION]-b[X]", where [X] starts at one and increments each week (eg, "firefox-23-b2").

# Open Questions
1. Do we still merge master down to stabilization every six weeks for managing the code that has been uplifted and merged into Aurora? 
2. Do we then also keep the release branch updated every six weeks to sync with what's in Beta?
3. Can we get cfx to use these tags to determine the xpi file's min/maxVersions for application support, instead of updating it manually each cycle?