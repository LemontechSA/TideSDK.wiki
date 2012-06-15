## Questions List

This page identifies questions for Marshall Cullpepper, one of the original developers of Titanium Desktop for our scheduled Q & A session scheduled Friday June 15 at 3PM EDT / 1PM PDT on #tidesdk on freenode. Join us as we consult on the architecture and potential for TideSDK.

### Preliminary Topics

* Vision on TideSDK. Why this project should continue as a community effort?
* Architecture
  * Slide's Diagram
  * Folder structure explanation
  * Some graphics of how the various pieces are connected would be nice.
* Current Issues
  * Drillbit
  * Dependency bundles (Amazon S3 hosted)
* Distribution & Release Processes
* Remote Packaging
* Library Upgrade Path
  * Language upgrades
    * Python2 -> Python2.7/3
  * Do you have some notes/walkthrough of upgrading webkit 
    * (go here, grab this, do this, change this, this is the type of stuff that fails, this is what i normally do to fix the issue)
* Chrome Embedded
  * Mozilla XULRunner
* TiStudio/Aptana integration
* NodeJS
* Build and Test Processes
  * Continuous Integration
* Strategy for New Developers
* Insights on Funding Challenges

## The Session
* This was the QA session with Marshall Culpepper that was on June 15, 2012.

### Preliminary chat
```
[13:21:30] <marshall_law> fairwinds: looks good for me now
[13:21:41] <marshall_law> ahh the link was missing an R somehow
[13:21:44] <marshall_law> Mashall
[13:21:45] <marshall_law> :)
[13:22:01] <blackorzar> jajajajaja 
[13:22:07] <blackorzar> sorry by that 
[13:22:15] <fairwinds> marshall_law:  had been updated but thing it threw link off
[13:22:23] <fairwinds> s/ think
[13:22:33] <fairwinds> heh
[13:22:46] <fairwinds> apologies in any case, has been fixed
[13:22:47] <marshall_law> fairwinds: hrm I'm not sure if I'll be able to provide the graphics..
[13:22:55] <marshall_law> I can definitely talk about architecture a bit though
[13:23:13] <wass3r> ascii graphics are acceptable :)
[13:23:22] <marshall_law> hehe :)
[13:23:26] <fairwinds> heh
[13:23:58] <blackorzar> jaja
[13:25:41] <fairwinds> marshall_law: np, we happy to have you here
[13:25:47] <marshall_law> fairwinds: I notice the 'kroll' submodule still points to Appcelerator (rather than the TideSDK fork)
[13:26:15] <marshall_law> fairwinds: you guys are going to need / want to fork https://github.com/appcelerator/webkit_titanium as well
[13:26:27] <marshall_law> maybe others
[13:26:28] <marshall_law> one sec
[13:26:59] <marshall_law> I *think* that should be all
[13:27:08] <fairwinds> k, I get this corrected
[13:27:12] <fairwinds> thx
[13:27:15] <marshall_law> np
[13:27:44] <fairwinds> blackorzar: you there?
[13:27:48] <blackorzar> sure
[13:28:01] <blackorzar> taking notes jaja
[13:28:50] <fairwinds> wonder if possible to get that graphic extracted from the slideshare on architecture then. Can you do that and put in wiki in 30mins?
[13:29:00] <blackorzar> sure
[13:29:13] <fairwinds> k, great, would be good for discussion for folks
[13:29:35] <fairwinds> boydlee: hi ya. welcome
[13:29:39] <boydlee> hey
[13:30:30] <fairwinds> many thanks for the things your company offering to help, this v awesome
[13:31:07] <fairwinds> am super excited about this kind of kickstart to bounties
[13:31:18] <marshall_law> oh man
[13:31:23] <marshall_law> you guys need to fix the build system :)
[13:31:35] <fairwinds> hahaha, you think
[13:31:40] <boydlee> I have a list of things in particular that all revolve around the Windows webkit implementation. It's currently the biggest problem and worst part.
[13:31:52] <boydlee> And a list of things to do with the build system particularly in Windows.
[13:32:08] <fairwinds> sure. I also have issues also too around this
[13:32:10] <marshall_law> sure
[13:32:10] <boydlee> But yeah the offer is considerable ... it's a considerable problem.
[13:32:18] <fairwinds> it is indeed
[13:32:28] <marshall_law> I can't guarantee I remember all the details, but I will definitely try my hardest :)
[13:33:31] <boydlee> What are you considering for the packaging process? Frankly I'd ditch any server-based packaging such as Appc used to run. I don't think it's necessary... getting a system setup for packaging is easy enough to be honest. It's just the scripts themselves and a few other things that need updating and fixing.
[13:33:46] <fairwinds> marshall_law: heh, I think the flow of discussion should be good. I think mostly we here to benefit from your insights and I think there will be a good number of quesitons.
[13:34:49] <fairwinds> boydlee: my complex apps in 50 - 150Mb range so understand where you coming from but for lighter apps I believe service has a place
[13:35:22] <fairwinds> I have embedded in there nodejs + an erlang key value store
[13:35:26] <boydlee> Maybe long term, but if the localized scripts are much improved first that would be a better place to begin
[13:36:35] <boydlee> but anyway.. webkit is the main thing I think. It really is terrible on Windows.
[13:36:43] <fairwinds> I think these don't have to be exclusive, if we have the ci for devs for our automated builds, we can take on packaging for light apps
[13:36:56] <fairwinds> for network packaging
[13:38:47] <fairwinds> I am a bit for status quo in short term so existing user not harmed in process
[13:39:06] <fairwinds> even though there has been a break
[13:39:15] <fairwinds> from discontinue
[13:39:32] <fairwinds> we see where it goes
[13:39:37] <fairwinds> collectively
[13:41:25] <fairwinds> well I guess we 20 mins away
[13:43:58] <blackorzar> Done: https://github.com/TideSDK/TideSDK/wiki/Architecture-Diagrams
[13:44:15] <marshall_law> have you guys been able to get webkit building in windows at all? it is definitely a difficult thing to do
[13:44:34] <marshall_law> I remember spending hours / days on it
[13:44:36] <boydlee> marshall_law: I have tried. Without succes.
[13:44:37] <blackorzar> some people have tried, but still othing
[13:44:50] <marshall_law> wish I had a windows VM around to test it, it might help jog my memory
[13:45:05] <blackorzar> cool :D
[13:45:06] <boydlee> Surely there's some leftover documentation around Appc somewhere on the basic process?
[13:45:10] <marshall_law> I may have one on my old external hard drive
[13:45:17] <marshall_law> boydlee: possibly, let me do some digging
[13:45:21] <boydlee> ta
[13:45:40] <fairwinds> blackorzar: nice
[13:45:45] <fairwinds> v good
[13:47:56] <fairwinds> marshall_law: graphics up on that link are pretty good
[13:48:09] <marshall_law> fairwinds: cool :)
[13:48:16] <marshall_law> forgot about those
[13:48:44] <fairwinds> it was a nice thing we found some days ago really
[13:48:53] <fairwinds> have been gathering things up
[13:49:11] <fairwinds> for orientation for devs and such
[13:50:03] <fairwinds> marshall_law: so this q&a also a part of what we wish to pass on
[13:50:21] <fairwinds> to aquaint folks
[13:53:10] <marshall_law> neat :)
```
### Official Session
```
[14:00:28] <fairwinds> Great. so we 3:00 EDT
[14:00:48] <fairwinds> For those on channel wecome
[14:00:56] <marshall_law> hey guys :)
[14:01:19] <blackorzar> Cool :D
[14:01:21] <fairwinds> Am happy we have marshall culpepper for  a q& a on TiDesk
[14:01:58] <fairwinds> marshall was on of original developers and we are happy to have the benefit of his insights
[14:02:15] <fairwinds> We have put together a couple of aids for today
[14:02:28] <fairwinds> first the architectural diagrams:
[14:02:36] <fairwinds> https://github.com/TideSDK/TideSDK/wiki/Architecture-Diagrams
[14:02:56] <fairwinds> We also have the tree structure of the project
[14:03:48] <fairwinds> https://github.com/TideSDK/TideSDK/wiki/TideSDK-Project-Structure
[14:04:00] <wass3r> hi marshall and thanks for doing this :)
[14:04:12] <marshall_law> hi wass3r :)
[14:04:16] <fairwinds> We have assemble a bit of an outline to guide or Q &A
[14:04:36] <fairwinds> https://github.com/TideSDK/TideSDK/wiki/Q-&-A-with-Marshall-Culpepper
[14:05:07] <fairwinds> with that I think we can begin
[14:06:13] <fairwinds> can you tell us marshal a bit a bout how the project started and you vision at the time. and how you see this continuing in future
[14:06:25] <marshall_law> fairwinds: sure thing..
[14:07:52] <marshall_law> in the early days, Appcelerator was actually a Javascript framework for web application development. Jeff and Nolan (CEO/CTO respectfully) liked HTML5, but wanted to try and bring the native functionality of the desktop further to the web. We saw AIR and Gears at the time, and thought they were good first steps
[14:08:05] <marshall_law> but we wanted to go further, and do something open source that everyone could benefit from
[14:08:36] <marshall_law> so, they asked me to prototype and develop the first version of Titanium Desktop
[14:08:42] <fairwinds> awesome, so it was always your intent for project to remain fully open
[14:08:48] <marshall_law> yes :)
[14:09:13] <fairwinds> great, I let you contine
[14:09:16] <marshall_law> even the original "Appcelerator" project was open source, though not many people remember it now days (the project was renamed to Entourage, and I think might still be on github)
[14:09:41] <marshall_law> that's actually how kwhinnery got hired, he was a contributor / evangelist for the original Appcelerator project
[14:09:51] <marshall_law> anyway, enough of the history ;)
[14:09:56] <fairwinds> heh
[14:10:29] <fairwinds> On the basis of what you see currenlty, in what space do you see the future of tidesk
[14:10:33] <marshall_law> so the vision was always pretty straight forward: enable native functionality with web technolgoies
[14:10:36] <marshall_law> technologies *
[14:12:07] <fairwinds> we will have competition from other emerging technologies, do you see a foreseeable threat or opportunities to the project?
[14:12:08] <marshall_law> I still think there is a role for tide to play in the desktop app framework / platform space. AIR exists and is used by some, but there are still a lot of upstart open source wrappers around things like nodejs that try to accomplish the same thing, but burn out after realizing the complexity / enormity of the job :)
[14:13:17] <marshall_law> yeah, as HTML5 functionality closes the gaps, I think people will want to write those kind of apps instead
[14:13:38] <marshall_law> that isn't necessarily a problem, it just all depends on how you position the SDK moving forward I guess :)
[14:13:44] <fairwinds> we make much of kroll because it is something a bit special. There has been debate about the continuation of some of this language support , what is your opinion there
[14:14:32] <marshall_law> that's a great question
[14:14:35] <marshall_law> Kroll is kind of my baby
[14:14:59] <marshall_law> maybe the best architecture I ever was a part of
[14:15:05] <marshall_law> but..
[14:15:15] <marshall_law> that being said, I think there are a few problems with the approach.
[14:16:05] <marshall_law> one problem we ran into with a limited size team on TiDesktop was the complexity of maintaining the various language layers. each one adds an exponential amount of new things that need to be tested
[14:16:26] <marshall_law> if I had to do it over again, I would probably pare down the language layers
[14:16:42] <marshall_law> not to say tide shouldn't support multiple languages
[14:16:53] <marshall_law> but, you should probably choose the ones you want carefully, and sparingly
[14:16:53] <fairwinds> yes, actually on leadership meetings suggested that only python remain
[14:17:02] <marshall_law> yeah, I don't disagree with that
[14:17:05] <fairwinds> is what I recommended
[14:17:14] <wass3r> +1
[14:17:33] <marshall_law> ruby is also a strong community / contender, but I don't want to start a language holy war :)
[14:17:42] <fairwinds> hehe I understand
[14:17:54] <fairwinds> python is super glue almost everywhre
[14:18:13] <fairwinds> and with rich and stable libs
[14:18:20] <marshall_law> yup, agreed
[14:19:02] <wass3r> that might be good especially to start with.. i can see the issues with maintaining the multitude of languages with a small group
[14:19:43] <marshall_law> Kroll was really designed for cross-language binding in mind. it is essentially "dynamic" in nature -- querying and exposing objects at runtime rather than having static / generated bindings like other binding layers do (i.e. SWIG)
[14:20:12] <marshall_law> there are trade offs to each approach
[14:20:26] <fairwinds> yes, that is what I like about it myself
[14:20:32] <marshall_law> a dynamic binding layer has the advantage of smaller binary size, and more flexibility
[14:20:49] <marshall_law> a static binding layer gives you better runtime speed
[14:21:32] <marshall_law> since tide is a desktop SDK, I consciously made the decision for the former rather than the latter
[14:22:00] <marshall_law> for comparison, Titanium Mobile (for Android at least) uses a static binding model
[14:22:24] <marshall_law> it costs more in binary size, but offers an improved runtime footprint, which is much more important on mobile devices
[14:22:46] <fairwinds> marshall what do you think about incorporating kroll directly into ti desk as opposed to maintaining separate project for kroll. I tend to want to keep them so kroll may have other opportunities on its own in future but I really don't like submodules that much in git
[14:23:27] <marshall_law> fairwinds: that was always our intention as well -- Kroll could theoretically be the binding layer / microkernel for other projects :) It never worked out that way in practice, but is something I'd always hoped for it
[14:23:47] <fairwinds> I am not sure what sort of uptake there has been on kroll but I have my own ideas :-)
[14:23:58] <marshall_law> fairwinds: submodules are a pain, have you tried google's "repo" ? a nice alternative (we use it in boot2gecko actually)
[14:24:26] <fairwinds> yeah, have tried repo with couchbase.
[14:24:52] <fairwinds> for builds off mobile couchbase, it was alright
[14:25:02] <marshall_law> :)
[14:25:14] <fairwinds> s/ of
[14:25:18] <marshall_law> it makes branch / submodule management much more intuitive IMO, but I digress
[14:25:27] <fairwinds> sure
[14:25:36] <fairwinds> I think we should move on to architecture
[14:25:40] <marshall_law> sure
[14:25:48] <fairwinds> since we have some topics to get through
[14:26:25] <fairwinds> I think a general description of the project sturcture and key folders is helpful for new devs
[14:26:56] <fairwinds> can you describe this for folks based on the structure I have provided
[14:27:10] <fairwinds> https://github.com/TideSDK/TideSDK/wiki/TideSDK-Project-Structure
[14:27:26] <marshall_law> sure thing
[14:28:45] <marshall_law> so "kroll" obviously is the reference to the kroll project -- many of the core components of tide live here, such as the stub "network" installer, the Kroll binding layer, the Kroll module loader system, and a host of utility classes/functions that are used by Titanium and the installers
[14:29:19] <marshall_law> the majority of the kroll specific code is in kroll/libkroll
[14:29:47] <marshall_law> "kroll" also contains the command line scripts for Titanium
[14:30:02] <marshall_law> at least, the majority of the code
[14:30:03] <marshall_law> :)
[14:30:06] <marshall_law> see kroll/tools
[14:30:25] <marshall_law> the SCons build system and Titanium command line scripts both depend on those scripts
[14:31:18] <marshall_law> and finally, the language-specific support implementations also live under kroll/modules/$language
[14:31:38] <marshall_law> back up to the top level tide..
[14:32:11] <marshall_law> each subfolder under "modules" describes a kroll module that is part of the tide API
[14:32:58] <fairwinds> marshall, while in the kroll module, can you speak of the nature of the third party libs, what you were doing to build/bundle dependencies and host on amazon s3.
[14:33:22] <wass3r> thanks for joining sh3bby, marshall is walking us through https://github.com/TideSDK/TideSDK/wiki/TideSDK-Project-Structure at the moment.. agenda is here for the Q&A: https://github.com/TideSDK/TideSDK/wiki/Q-&-A-with-Marshall-Culpepper
[14:33:24] <marshall_law> generally, modules in kroll/tide live on the top level object ("Titanium.Module"), and have an extension of kroll::Module, with an Initialize() entry point function
[14:33:57] <marshall_law> fairwinds: sure thing
[14:34:11] <sh3bby> wass3r: Cheers!
[14:34:26] <fairwinds> please continue did not want to interrupt  your flow
[14:34:41] <marshall_law> :) no worries just refreshing my memory a bit as I go :)
[14:35:10] <fairwinds> :-)
[14:35:22] <marshall_law> so the structure of the thirdparty directory is pretty straight forward..
[14:35:47] <marshall_law> the thirdparty tarball is there to provide pre-built dependencies for titanium
[14:36:15] <marshall_law> the majority of the dependencies are vanilla (growl, php, poco)
[14:36:48] <marshall_law> in other words, you can grab a recent release source tarball of those projects, build them, and package the necessary files in include/lib
[14:37:06] <marshall_law> each dependency has it's own folder under the thirdparty folder/tarball
[14:37:33] <marshall_law> and under each of those thirdparty folders, generally lives an "include" that gets automatically put in -I for compilation, and a "lib" that gets distributed with tide sdk
[14:38:03] <marshall_law> for OS X, dylib live under lib, for Linux, .so, for win32, .dll
[14:38:33] <marshall_law> webkit also bundles frameworks instead of lib or include for OS X
[14:38:55] <marshall_law> if you browse through our build script code, you can see that we just build against those frameworks
[14:39:01] <marshall_law> (for OS X)
[14:39:26] <marshall_law> in terms of how the thirdparty bundles are managed
[14:40:19] <marshall_law> our usual workflow was to cp -r thirdparty-$OS-$ARCH-$REVISION thirdparty-$OS-$ARCH-$REVISION+1
[14:40:39] <marshall_law> then copy the newly built binaries / headers into the $REVISION+1 folder to override the old binaries/headers
[14:40:53] <marshall_law> (for whichever specific thirdparty bundle we're updating)
[14:41:01] <marshall_law> then tar up the directory
[14:41:12] <marshall_law> cd thirdparty-$OS-$ARCH-$REVISION+1
[14:42:12] <fairwinds> super this is very helpful insight
[14:42:57] <marshall_law> tar cf ../thirdparty-$OS-$ARCH-$REVISION+1.tar .
[14:43:03] <marshall_law> cd ..
[14:43:10] <marshall_law> gzip thirdparty-$OS-$ARCH-$REVISION+1.tar
[14:43:13] <marshall_law> :)
[14:43:40] <marshall_law> there is also a revision number tracked in kroll/SConscript.thirdparty for each platform/arch combo
[14:43:51] <marshall_law> so you simply need to bump that version
[14:44:00] <fairwinds> yup
[14:44:08] <marshall_law> and upload your tarball to S3
[14:44:27] <fairwinds> sure
[14:44:52] <marshall_law> the naming / URL schemes for all that are pretty straight forwardly coded in the SConscript.thirdparty near the top :)
[14:45:50] <marshall_law> any more questions about thirdparty distribution?
[14:46:03] <blackorzar> pure gold :D
[14:46:06] <marshall_law> :)
[14:46:16] <fairwinds> blackorzar: you are a happy man
[14:46:18] <marshall_law> we tried to keep it as simple as possible :)
[14:46:23] <cb1kenobi> sup all
[14:46:44] <marshall_law> cb1kenobi: hey stranger :)
[14:46:48] <blackorzar> fairwinds: you don't have an idea! 
[14:46:56] <fairwinds> heh
[14:47:10] <blackorzar> hi cb1kenobi
[14:47:23] <marshall_law> so back to the project structure
[14:47:28] <fairwinds> cb1kenobi: sure
[14:47:45] <fairwinds> marshall_law: super
[14:47:59] <marshall_law> under tide, the sdk directory contains the main packaging script (tibuild.py) and it's dependencies
[14:48:23] <marshall_law> those other scripts (app.py, etc) are actually really nice python APIs for packaging a titanium app
[14:48:30] <fairwinds> cb1kenobi: marshall is walking us through https://github.com/TideSDK/TideSDK/wiki/TideSDK-Project-Structure at the moment.. agenda is here for the Q&A: https://github.com/TideSDK/TideSDK/wiki/Q-&-A-with-Marshall-Culpepper
[14:48:48] <marshall_law> tibuild.py is fairly baron / a wrapper around those others :)
[14:49:01] <cb1kenobi> fairwinds: sweet, thanks for the info
[14:49:53] <marshall_law> the "installer" directory contains the graphical installer implementation for each platform. this is the application specific installer (for end users)
[14:50:27] <marshall_law> much of this code is templated to work against a specific titanium application, but some of it is pre-built during the SDK compilation as well
[14:51:04] <fairwinds> marshal_law: I have been doing windows builds for my erlang projects, do you have a favorite installer there?
[14:51:37] <fairwinds> for windows and would you reommend any change
[14:51:57] <marshall_law> I will apologize up front for whoever has to maintain the windows installer :)
[14:52:02] <wass3r> lol
[14:52:03] <fairwinds> hehe
[14:52:22] <fairwinds> I have been using inno5 myself
[14:52:25] <fairwinds> for windows
[14:52:30] <marshall_law> fairwinds: there aren't any good ones, IMO
[14:52:36] <fairwinds> heh
[14:52:51] <marshall_law> some people like izpack, which isn't terrible I guess
[14:53:06] <fairwinds> but also nsis used in by ericsson on erlang so stuck with that there
[14:53:15] <marshall_law> our original implementation was based on WIX, but IIRC that got gutted
[14:53:23] <fairwinds> ic
[14:53:30] <fairwinds> I see
[14:53:33] <marshall_law> MSI is fairly problematic
[14:54:06] <marshall_law> NSIS isn't really maintained IIRC, but it is pretty stable
[14:54:24] <fairwinds> it is a very slow moving thing
[14:54:37] <fairwinds> 2.46u is where I am at on that one
[14:54:43] <marshall_law> fairwinds: I've never tried inno5 to be honest, if you find it useful and intuitive, I say go for it. the windows installer was a constant pain in our side :)
[14:55:00] <fairwinds> k, sure
[14:55:13] <fairwinds> is not so bad from my view
[14:55:32] <marshall_law> the non-WIX MSI based installer is definitely easier to understand
[14:56:32] <marshall_law> "site_scons" is a special SCons folder -- any script inside that directory gets preloaded by SCons and can be used for dependencies or other misc build necessities
[14:57:49] <marshall_law> finally, the "tools" folder is where tide based apps that are a part of the SDK live
[14:58:21] <marshall_law> drillbit is the custom unit test suite written for tide  (on top of tide)
[14:59:04] <marshall_law> you can see a full list of the unit tests under drillbit/Resources/tests
[14:59:28] <marshall_law> drillbit actually has it's own unit test API
[14:59:41] <marshall_law> just take a look at any one of the many unit tests there and you can get a feel for it
[15:00:48] <marshall_law> "sandbox" is a simple boilerplate app that lets you put any test code you want in the sandbox/Resources/index.html
[15:01:01] <marshall_law> oh btw all of these apps can be built / run directly with "scons <app>"
[15:01:14] <marshall_law> or maybe scons <app>=1 :) now i need to remember
[15:01:28] <fairwinds> heh
[15:01:37] <marshall_law> it's one of the two :)
[15:01:40] <fairwinds> this are very good explantions
[15:02:03] <fairwinds> explanations even :-)
[15:02:12] <marshall_law> hehe
[15:02:41] <marshall_law> "sdkinstaller" is the installer for the SDK itself -- this is also basically an empty app that has the sole purpose of declaring a dependency on the SDK, which makes kroll invoke it's netinstaller
[15:03:18] <marshall_law> it takes advantage of the fact that kroll has a built in netinstaller to resolve dependencies
[15:03:59] <marshall_law> so the installer for the SDK... is an app built on the SDK :)
[15:04:15] <fairwinds> cool
[15:04:38] <fairwinds> btw, how were you using the sandbox app specifically?
[15:04:38] <Matt__> Hello again
[15:04:44] <marshall_law> I missed "apidocs" -- this is the user facing API documentation in YAML format
[15:05:09] <marshall_law> there is a script that collects and formats the docs called apidoc/docgen.py
[15:05:18] <marshall_law> which uses the apidoc/templates
[15:05:30] <marshall_law> "apidocs" -> "apidoc"
[15:05:54] <marshall_law> fairwinds: sandbox is useful for debugging specific problems during development of the SDK itself
[15:06:01] <fairwinds> yes. I am currently doing some things here to script in py to generate markdown that gets dumped to a sphinx
[15:06:05] <marshall_law> you can copy paste in problematic code and debug it
[15:06:22] <marshall_law> neat
[15:06:57] <fairwinds> we then build our multi-lang docs then throough read-the-docs
[15:07:10] <marshall_law> IIRC, scons will build the SDK in debug mode by default, so you can go directly to the web inspector (or attach a native debugger like gdb)
[15:07:17] <Matt__>  fairwinds: got a video card. rebuilding now
[15:07:55] <marshall_law> the only other relevant project that needs to be explained is webkit_titanium
[15:07:57] <fairwinds> Matt__:  cool. marshall is walking us through https://github.com/TideSDK/TideSDK/wiki/TideSDK-Project-Structure at the moment.. agenda is here for the Q&A: https://github.com/TideSDK/TideSDK/wiki/Q-&-A-with-Marshall-Culpepper
[15:07:59] <marshall_law> AFAIK
[15:08:18] <marshall_law> fairwinds: have you forked webkit_titanium yet?
[15:08:31] <marshall_law> not a big deal if not, I can just link the appcelerator repo
[15:08:37] <fairwinds> no not yet,
[15:08:57] <fairwinds> I can do, give me sec
[15:09:04] <marshall_law> http://github.com/appcelerator/webkit_titanium
[15:09:06] <marshall_law> n/p
[15:09:22] <marshall_law> so this is essentially the tide sdk fork of webkit
[15:09:46] <marshall_law> as far as I know, we didn't add any new folders or anything.. it is a pretty standard source distribution of webkit
[15:09:57] <marshall_law> the only major differences are our source patches
[15:10:07] <fairwinds> https://github.com/TideSDK/webkit_titanium
[15:10:13] <marshall_law> fairwinds: sweet!
[15:10:35] <marshall_law> one thing you might notice off the bat is the age of the repo.. no commits in a year :) someone will probably want to update to the latest
[15:10:44] <fairwinds> sure
[15:10:52] <marshall_law> webkit has their own git repo that this was forked from, IIRC
[15:11:10] <marshall_law> yeah https://github.com/webkit/webkit
[15:11:24] <marshall_law> might be better to fork that, and re-apply our patches :)
[15:11:29] <fairwinds> k, this good to keep in mind
[15:11:45] <fairwinds> sure
[15:12:16] <Matt__> marshall_law: Was the webkit update and apply-patch process automated?
[15:12:20] <wass3r> marshall_law: and that was always an issue too right? keeping webkit updated?
[15:12:33] <marshall_law> Matt__: nope, we did it by hand
[15:12:46] <marshall_law> wass3r: yeah, it can be problematic. Webkit moves fast
[15:12:53] <fairwinds> https://github.com/TideSDK/webkit
[15:13:03] <Matt__> marshall_law: Were there often issues?
[15:13:11] <marshall_law> one thing we did was to try and use stable tags if at all possible
[15:13:44] <blackorzar> BigMacAttack: marshall is walking us through https://github.com/TideSDK/TideSDK/wiki/TideSDK-Project-Structure at the moment.. agenda is here for the Q&A: https://github.com/TideSDK/TideSDK/wiki/Q-&-A-with-Marshall-Culpepper
[15:13:49] <marshall_law> Matt__: sometimes yes, sometimes no. it looks like the majority of our patches have been collected into one or two commits from Josh now, so hopefully the changeset is small and relatively easy to correct
[15:15:12] <marshall_law> hrm maybe not
[15:15:42] <marshall_law> Matt__: fairwinds: you guys should probably go through the git log on webkit_titanium and find commits by Josh, it will give you an idea of what's been changed (you can skip the "merge upstream" commits)
[15:15:59] <Matt__> Ok, thanks
[15:16:03] <fairwinds> super
[15:16:11] <marshall_law> IIRC the changeset wasn't huge though
[15:16:26] <fairwinds> that make a bit of relief actually
[15:16:27] <marshall_law> mostly it was for adding support for non-Javascript languages in the <script> tag?
[15:16:35] <marshall_law> there may be others I'm forgetting
[15:16:36] <fairwinds> k
[15:17:20] <marshall_law> probably the biggest pain in webkit was building in windows, which you guys have alluded to :)
[15:17:45] <marshall_law> I searched all around for documentation but I couldn't find any unfortunately
[15:17:58] <fairwinds> I will give a go. I am tenacious
[15:18:07] <marshall_law> I'm assuming you guys have already tried http://trac.webkit.org/wiki/BuildingCairoOnWindows?
[15:18:14] <marshall_law> FWIW we use the windows cairo release
[15:18:19] <blackorzar> we identified it
[15:18:23] <blackorzar> :)
[15:18:27] <blackorzar> still not tried
[15:18:30] <marshall_law> kk
[15:19:05] <marshall_law> wow, I'm amazed they still only support Visual Studio 2005 :)
[15:19:11] <marshall_law> 7 year old software
[15:19:22] <fairwinds> yes I a building on 2010 as defacto
[15:19:28] <fairwinds> am
[15:19:47] <fairwinds> for projects
[15:19:48] <marshall_law> that was one major problem..
[15:19:57] <marshall_law> the Cairo port on windows wasn't really "owned"
[15:20:07] <marshall_law> by anyone other than us, and Brent Fulgham
[15:20:25] <marshall_law> I'm not sure if Brent is still actively trying to build in win32/cairo
[15:20:46] <marshall_law> he's bfulgham in #webkit
[15:20:48] <fairwinds> we should likely track him down
[15:20:53] <fairwinds> right
[15:21:01] <fairwinds> we on same waves
[15:21:35] <fairwinds> and likely pass some other details we may need on the build
[15:21:47] <marshall_law> yeah, I'm sure he will be able to help more with that
[15:22:03] <marshall_law> k, next? :)
[15:22:53] <fairwinds> I think we want some insight on distribution and release processes
[15:23:05] <fairwinds> next
[15:23:06] <marshall_law> sure
[15:23:53] <marshall_law> so Kroll has the concept of a "component"
[15:24:31] <marshall_law> components are essentially versioned artifacts that either live in the system's Titanium SDK folder, or can be downloaded and installed/extracted to the SDK folder
[15:25:25] <marshall_law> the types of components are basically:
[15:25:27] <marshall_law> SDK (the fully-bundled SDK with all modules, and dependencies)
[15:25:50] <marshall_law> "runtime" (the base titanium runtime+dependencies)
[15:26:31] <marshall_law> and each module in kroll/modules and tide/modules are a component
[15:27:23] <marshall_law> if you have Titanium desktop installed on a Mac, you might see /Library/Titanium/sdk /Library/Titanium/modules .. etc
[15:27:35] <marshall_law> there are subfolders pertaining to each component, and it's version
[15:28:14] <marshall_law> there is an "sdk" target of scons that will build and package up all the necessary zips for each of these components
[15:28:52] <marshall_law> right now, when Kroll tries to run a tide application on a machine, it looks at the "manifest" file to find out the components that the app depends on
[15:29:08] <marshall_law> Kroll will then try to resolve those dependencies in the system Titanium folder
[15:29:36] <marshall_law> if a dependency can't be resolved, the netinstaller will be opened to automatically fetch that component
[15:29:54] <marshall_law> right now Kroll has the appcelerator URLs for components built in
[15:30:01] <marshall_law> but that can be pretty easily changed
[15:31:02] <marshall_law> at Appcelerator, we actually had a proprietary web service that we developed that allowed us to upload these SDK zips, and would automatically give JSON indexes etc for them
[15:31:40] <marshall_law> right now I think the Kroll layer depends on the JSON responses from the appcelerator web services, and should probably be changed to whatever backend you guys decide to use
[15:32:02] <marshall_law> the main challenge for TideSDK will be how to replace the appcelerator web services...
[15:32:12] <fairwinds> yes, for sure
[15:32:22] <fairwinds> this is on our minds
[15:32:36] <fairwinds> have you any recommendations here
[15:32:55] <marshall_law> honestly, the web service that we have there was pretty crude. a dedicated person or 2 could probably write an alternative in a week or so :)
[15:33:10] <wass3r> use nodejs
[15:33:15] <wass3r> :D
[15:33:16] <fairwinds> exactly
[15:33:45] <marshall_law> the main purpose is to take zip files, put them in S3, and give a web api for querying them
[15:33:59] <fairwinds> is more a matter at this point of knowing what it did
[15:34:00] <marshall_law> a lot of that is provided by s3 directly, to be honest
[15:34:13] <fairwinds> sure
[15:34:38] <marshall_law> the main utility the web API had was the packaging service
[15:35:06] <marshall_law> the packagers would bootstrap from the components that the web API managed
[15:35:13] <fairwinds> and those just use same packaging scripts we already know
[15:35:22] <fairwinds> from the sdk
[15:35:23] <marshall_law> yup
[15:35:30] <fairwinds> k
[15:35:40] <marshall_law> also there is an update service that titanium apps will ping periodically
[15:35:50] <marshall_law> basically "tell me the latest version of component X"
[15:36:10] <marshall_law> for apps, newer versions mean (possibly) prompt the user to install the latest version
[15:36:35] <marshall_law> when we used titanium developer, a newer version of the SDK meant the SDK got updated through titanium developer :)
[15:37:15] <fairwinds> I am not certain yet how we will coordinate with tiStudio yet but plan is to coordinate SDK update  if there is cooperation with Appc. tiStudio is not our product so need there coordination to continue
[15:37:30] <marshall_law> this whole system was pretty haphazardly put together though (I remember the late nights too well), honestly breaking free of appcelerator and engineering an open solution is probably in everybody's best interest
[15:37:56] <fairwinds> sure
[15:38:09] <marshall_law> fairwinds: I would say do whatever you guys have to do first, TiStudio integration would be nice but it is not a killer feature for you IMO
[15:38:23] <marshall_law> probably better to earn your own identity and community
[15:38:50] <fairwinds> sure
[15:39:05] <marshall_law> I would say SDK updates can be handled through the standard developer channels -- i.e package managers
[15:39:16] <marshall_law> (just thinking out loud)
[15:39:29] <fairwinds> yup, understand
```

## Copyright and Attribution

The following copyright and attribution applies to this document:

* Copyright © 2012 David Pratt (for TideSDK). All rights reserved.

CONTRIBUTORS:
* Paco Zarate (blackorzar)
* Matthew Hershberger