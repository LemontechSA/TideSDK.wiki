# Dependencies
Please install python 2.5, Scons and all the visual studio dependencies

Add c:\python25; c:\python25\Scripts\ and c:\program files(86)\git\bin to path. Please check the git path to ensure it exists.



# Jenkins considerations
* Install Java 7 for jenkins connection
* Add git credentials
* When you make a PATH change, you have to disconnect the JNPL agent and reconnect it

# Troubleshooting

If there is a git error. On the scripts the git should be called git (no .exe) Please check your path includes the git\bin folder (and restart the agent after that) and finally check where it is pointing to on your slave configuration, on tools section. The best way is to add the full filename there e.g. c:/git/bin/git.exe

If there is a cl error, please ensure the IDE and bin directories from Visual C++ are included in the path and you are using python 2.5. There is a patch for scons on python 2.7 but we have still to document it.