**Workaround the issue "otclient module is not found"**

Make sure you *replace* the path of the otclient module in:
     * forgottenmapeditor/init.lua
 If you have followed the guide written over here in the wiki page "Installing", then this is for you.
Simply replace the following line:
> if not g_resources.addSearchPath(g_resources.getWorkDir() .. "../otclient/modules", true) then

with the following:
> if not g_resources.addSearchPath(g_resources.getWorkDir() .. "otclient/modules", true) then

Notice the difference, the .. indicates the previous dir of the current working directory which is let's say your home folder or desktop, wherever you have your forgottenmapeditor.


**...  Sounds a bit dumb doesn't it?**
Well, for easier development I like to have my tree like so:
   * /home/niczkx/otclient/...
   * /home/niczkx/forgottenmapeditor

So whenever I edit the source code and compile, all I have to do is move the binary to the forgottenmapeditor directory and run through that.  It could be even easier if I had moved the whole thing into the otclient directory but I believe git would get confused ;-)

**Workaround the issue "loadMonsters() field is nil value"**

Solve it by compiling latest otclient revision, this bug was fixed earlier in [#e5df872](https://github.com/edubart/otclient/commit/e5df87260087e89a1ca568d4c9b4ae46f89a7791)

Since edubart does not update the win32 build frequently, i'll try to get my hands on a windows machine and compile it for newbies. Although, there's a nice tutorial over the otclient wiki for *codeblocks* and is straight-forward. So you better off follow the tutorial and try first, let us know if you've experienced some weird error then we'll gladly help you.