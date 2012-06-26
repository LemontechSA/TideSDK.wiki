Ubuntu 11 Drillbit process timeout issue
========================================

```
[12:46pm] dubcanada_: I suspect I'll probably get it tonight
[12:46pm] dubcanada_: I have a bunch of ideas to try.
[12:47pm] fairwinds: dubcanada_: I think I will contact marshal today also. I see him on titanium_app. He is very helpful and knows more
[12:47pm] dubcanada_: I just need someone to bounce things off
[12:48pm] fairwinds: dubcanada_: are you here for a bit. I will see if marshall can join us here
[12:49pm] fairwinds: k super, also we have  gists somewhere on this  issue can you point me to these right now
[12:49pm] fairwinds: dubcanada_:
[12:49pm] dubcanada_: Ummm gists for Ubuntu 11?
[12:50pm] fairwinds: for the process issue on drill bit
[12:50pm] dubcanada_: ah okay
[12:50pm] dubcanada_: I rewrote the drill bits set interval function with https://gist.github.com/b706bab5870eb6a51157
[12:50pm] dubcanada_: drillbitsmodule.js file
[12:51pm] dubcanada_: The rest why we we're having problems is when we started Drillbits it worked fine
[12:51pm] dubcanada_: When we ran a test it always died with the undefined string:555 error
[12:51pm] fairwinds: sure, that around line 550
[12:51pm] dubcanada_: test.current_test.failed
[12:51pm] dubcanada_: Yes
[12:51pm] fairwinds: k
[12:52pm] dubcanada_: After investigating I determined that function was not updated
[12:52pm] dubcanada_: (This function does not happen on other OS's)
[12:52pm] dubcanada_: because the other OS's don't time out
[12:52pm] fairwinds: right
[12:52pm] dubcanada_: The real issue is the tests are timing out for Ubuntu 11
[12:52pm] dubcanada_: And I wasn't sure if that was a VM issue or not.
[12:52pm] dubcanada_: They really stupidly slow
[12:52pm] dubcanada_: Like it took 5 minutes to run the Ajax test
[12:52pm] fairwinds: blackorzar_: ran into these issues as well
[12:52pm] dubcanada_: Yes
[12:53pm] dubcanada_: As did Daegalus
[12:53pm] dubcanada_: So I suspect it's not a VM issue
[12:53pm] fairwinds: nor do i
[12:53pm] blackorzar_: dubcanada_: nice!!!
[12:53pm] dubcanada_: So it's one of two things.
[12:53pm] dubcanada_: 1. There is an issue with Webkit.
[12:53pm] dubcanada_: 2. There is an issue somewhere in the Drillbits JS files
[12:53pm] blackorzar_: agreed
[12:54pm] dubcanada_: Something that would be causing it to timeout.
[12:54pm] dubcanada_: Something it causing it to run extremely slow.
[12:54pm] dubcanada_: I suspect it has to do with the Webkit
[12:54pm] dubcanada_: as each OS has a different webkit version.
[12:54pm] blackorzar_: dubcanada_: how do you think it would be possible to debug that?
[12:54pm] dubcanada_: Well I'd really like to start looking at upgrading Webkit
[12:54pm] dubcanada_: In regards to how to debug that I will need to continue playing with it.
[12:55pm] dubcanada_: I really wish I had V7
[12:55pm] dubcanada_: V8*
[12:55pm] dubcanada_: Cause I could use console logs to do performance stuff
[12:55pm] fairwinds: blackorzar_: marshall is on the #titanium_app channel today. going to see if he can jump in and discuss this issue with us
[12:56pm] fairwinds: blackorzar_: are you around for a bit if he is availabe
[12:56pm] fairwinds: dubcanada_: yes, absolute
[12:57pm] dubcanada__ joined the chat room.
[12:57pm] dubcanada__: Did you get my msg's?
[12:57pm] blackorzar_: wow i didn't knew that
[12:57pm] blackorzar_: maybe mrobinson can give us a clue here
[12:57pm] dubcanada__: yah
[12:58pm] dubcanada__: I'd really like to upgrade webkit
[12:58pm] dubcanada__: I think that would solve a ton of issues
[12:58pm] dubcanada__: Even if we can maybe bring it up to 6 months old
[12:58pm] dubcanada__: Ubuntu 12 and Ubuntu 11 would most likely start working
[12:58pm] blackorzar_: fairwinds: yeap
[12:58pm] blackorzar_: dubcanada_: agreed
[12:59pm] dubcanada__: Most of the webkit patches are simply commenting out security features
[12:59pm] dubcanada__: Sadly I wish I had a PatchLog file with a list of it.
[12:59pm] dubcanada__: I could most likely do it in a day.
[12:59pm] blackorzar_: wow
[12:59pm] blackorzar_: nice
[1:00pm] fairwinds: yes, this is what I will ask marshall about as well, I did ask him for documentation on this when we had our scheduled q & a
[1:00pm] dubcanada_ left the chat room. (Ping timeout: 272 seconds)
[1:01pm] fairwinds: dubcanada_: worse case I will see if marshall can give us some scheduled time if he cannot just jump in
[1:02pm] fairwinds: but he is very supportive of what we are doing here and a great guy also
[1:03pm] matthewh: fairwinds: lion is up and running. installing java now. almost connected to jenkins...
[1:03pm] dubcanada_: The Merge WebKit upstream will be extremely difficult
[1:03pm] fairwinds: awesome!
[1:04pm] matthewh: (boot time for lion VM is 8 minutes)
[1:04pm] fairwinds: wow
[1:04pm] dubcanada__ left the chat room. (Ping timeout: 264 seconds)
[1:04pm] dubcanada_: Last one joshthecoder did was 11,528 changed files, 273,161 additions and 79369 deletions
[1:04pm] dubcanada_: So that will be fun to go through
[1:04pm] dubcanada_: And that was only about 4-5 months old
[1:05pm] fairwinds: dubcanada_: can you paste the who drillbitmodule.py somewhere
[1:05pm] fairwinds: for linux
[1:05pm] fairwinds: that you have there
[1:05pm] dubcanada_: I just crashed my browser trying to open that merge commit on github
[1:06pm] dubcanada_: lol
[1:06pm] fairwinds: heh
[1:07pm] fairwinds: s/ whole file. not who 
[1:09pm] dubcanada_: https://gist.github.com/4e46cb4084897ab0cb26
[1:11pm] fairwinds: blackorzar: what versions of ubuntu did you build specifically
[1:11pm] blackorzar: 11.04
[1:11pm] dubcanada_: 11.10
[1:12pm] dubcanada_: To be specific
[1:12pm] fairwinds: k
[1:12pm] dubcanada_: One Oneric
[1:12pm] dubcanada_: In order to get past a few of the errors
[1:12pm] dubcanada_: You need to install the natty repo
[1:12pm] dubcanada_: and apt-get install libnotify1 libffi
[1:13pm] dubcanada_: Which will solve the Missing libffi.so.5 error
[1:13pm] fairwinds: k, thats important. please make note of this somewhere
[1:14pm] fairwinds: blackorzar: that did not seem to be necessary on your build I recall
[1:15pm] blackorzar: that's right
[1:15pm] fairwinds: k, just wanted to verify
```