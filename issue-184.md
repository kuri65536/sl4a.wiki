<table width="100%" cellpadding="0" cellspacing="0"><tbody>
 <tr>
 <td class="vt h3" style="padding:0 5px" nowrap="nowrap">
 <img src="Issue%20184%20-%20android-scripting%20-%20Allow%20running%20scripts%20as%20root%20on%20rooted%20phones%20-%20Scripting%20Layer%20for%20Android%20brings%20scripting%20languages%20to%20Android.%20-%20Google%20Project%20Hosting_files/star_off.gif" style="cursor:pointer" id="star" title="Vote for this issue and get email change notifications" onclick="_toggleStar(this,'','android-scripting',184, codesite_token); _syncStarIcons(this, 'star2')" height="15" width="15">

 Issue <a href="https://code.google.com/p/android-scripting/issues/detail?id=184">184</a>:
 </td>
 <td class="vt" width="90%">
 <span class="h3">Allow running scripts as root on rooted phones</span>
 </td>
 <td>

 <div class="pagination">
 <a href="https://code.google.com/p/android-scripting/issues/detail?id=152" title="Prev" rel="nofollow">‹ Prev</a>
 12 of 281
 <a href="https://code.google.com/p/android-scripting/issues/detail?id=186" title="Next" rel="nofollow">Next ›</a>
 </div>
 </td>
 </tr>
 <tr>
 <td></td>
 <td nowrap="nowrap">
 63 people starred this issue and may be notified of changes.
 </td>
 <td nowrap="nowrap" align="center">
 <a href="https://code.google.com/p/android-scripting/issues/list?cursor=android-scripting%3A184">Back to list</a>
 </td>
 </tr>
</tbody></table>

<table cellpadding="0" cellspacing="0">
 <tbody><tr><th align="left">Status:&nbsp;</th>
 <td width="100%">

 <span title="Problem reproduced / Need acknowledged">Accepted</span>
 </td>
 </tr>
 <tr><th align="left">Owner:&nbsp;</th><td>

 <a class="userlink" href="https://code.google.com/u/111315168223845673859/">damonkoh...@gmail.com</a>

 </td>
 </tr>

 <tr><td colspan="2">

 <div style="padding-top:2px">

 <a href="https://code.google.com/p/android-scripting/issues/list?q=label:Type-Enhancement" title="Request for enhancement" class="label"><b>Type-</b>Enhancement</a>

 </div>




 <div style="padding-top:2px">

 <a href="https://code.google.com/p/android-scripting/issues/list?q=label:Priority-Medium" title="Normal priority" class="label"><b>Priority-</b>Medium</a>

 </div>


 </td></tr>

</tbody></table>

<div class="cursor_off vt issuedescription" id="hc0">


 <div class="author">
 <span class="role_label">Project Member</span>
 Reported by


 <a class="userlink" href="https://code.google.com/u/111315168223845673859/">damonkoh...@gmail.com</a>,
 <span class="date" title="Wed Jan 27 15:59:20 2010">Jan 27, 2010</span>

 </div>
<pre>Should be useful for people that use rooted phones.

</pre>

</div>

 <div class="cursor_off vt issuecomment" id="hc1">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu Feb  4 14:54:23 2010">
 Feb 4, 2010
 </span>



 </div>










 <span class="author">

 <a name="c1" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c1">#1</a>


 <a class="userlink" href="https://code.google.com/u/115705131584745732113/">mindsoc...@gmail.com</a></span>

<pre>This would be fantastic.  I have a particular use for this now, an ssh client that I 
installed can't work in ASE (in a shell script) because the uid of the application 
isn't in /etc/passwd.  There are no such problems when running outsied of ASE as root.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc2">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Fri Feb 12 20:50:18 2010">
 Feb 12, 2010
 </span>



 </div>










 <span class="author">

 <a name="c2" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c2">#2</a>


 <a class="userlink" href="https://code.google.com/u/rhickman/">rhickman</a></span>

<pre>Here is a project that would benefit from this:
<a href="http://www.instructables.com/id/Android-G1-Serial-To-Arduino/" rel="nofollow">http://www.instructables.com/id/Android-G1-Serial-To-Arduino/</a>

It uses an Android phone to connect to an Arduino board over serial. The script must 
currently be launched from the terminal under su.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc3">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Feb 22 07:55:10 2010">
 Feb 22, 2010
 </span>



 </div>










 <span class="author">

 <a name="c3" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c3">#3</a>


 <a class="userlink" href="https://code.google.com/u/108322587002358858580/">iconra...@gmail.com</a></span>

<pre>Is "su -c 'command goes here'" not working?
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc4">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Feb 22 13:35:31 2010">
 Feb 22, 2010
 </span>



 </div>










 <span class="author">
 <span class="role_label">Project Member</span>
 <a name="c4" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c4">#4</a>


 <a class="userlink" href="https://code.google.com/u/111315168223845673859/">damonkoh...@gmail.com</a></span>

<pre>I think the point is to make it easier to launch scripts as root from within ASE. Just 
for the sake of convenience.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc5">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Sun May  2 02:48:51 2010">
 May 2, 2010
 </span>



 </div>










 <span class="author">
 <span class="role_label">Project Member</span>
 <a name="c5" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c5">#5</a>


 <a class="userlink" href="https://code.google.com/u/111315168223845673859/">damonkoh...@gmail.com</a></span>

<pre><i>(No comment was entered for this change.)</i>
</pre>


 <div class="updates">
 <div class="round4"></div>
 <div class="round2"></div>
 <div class="round1"></div>
 <div class="box-inner">

 <b>Labels:</b>
 -Type-Defect Type-Enhancement

 <br>

 </div>
 <div class="round1"></div>
 <div class="round2"></div>
 <div class="round4"></div>
 </div>

 </div>






 <div class="cursor_off vt issuecomment" id="hc6">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Wed May  5 23:39:36 2010">
 May 5, 2010
 </span>



 </div>










 <span class="author">

 <a name="c6" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c6">#6</a>


 <a class="userlink" href="https://code.google.com/u/mr.mcfiddles/">mr.mcfiddles</a></span>

<pre>This should be doable. When ASE starts a proc for a script, that proc needs to get the su 
runtime and write everything else after that to to su's stdin.

This could be an option or just coded to "detect" the su binary and then proceed 
accordingly.

I'll try and come up with some source in my clone to test this out.

PS: All my attempts at running ase as root with external code have failed.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc7">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu May 13 18:32:30 2010">
 May 13, 2010
 </span>



 </div>










 <span class="author">

 <a name="c7" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c7">#7</a>


 <a class="userlink" href="https://code.google.com/u/115781397614770090008/">CJE...@gmail.com</a></span>

<pre>Can't something like this be incorporated into the code?

<a href="https://code.google.com/p/gscript-android/source/browse/trunk/GScript/src/nl/rogro/GScript/GScriptExec.java" rel="nofollow">https://code.google.com/p/gscript-android/source/browse/trunk/GScript/src/nl/rogro/GScript/GScriptExec.java</a>

If ASE has root access it'll become one of the most powerful tools available I
believe, I really wish we could get it.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc8">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu May 13 23:40:09 2010">
 May 13, 2010
 </span>



 </div>










 <span class="author">

 <a name="c8" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c8">#8</a>


 <a class="userlink" href="https://code.google.com/u/mr.mcfiddles/">mr.mcfiddles</a></span>

<pre>I have been trying to use a modded version of SuperUser.java pulled from the DroidMod git 
repo. The problem, for me at least, is trying to figure out what proc to wrap the 
SuperUser.oneShot() method around.  ASE doesn't create an initial proc from which 
everything else is run. Its really dynamic, which is a good thing, but getting everything after 
a script is run to be passed to the su binary's stdin is really tricky.

So far I have managed to compile a version of ASE that imports SuperUser.java into ASE's 
Exec.java, but all attemps at integrating SuperUser.oneShot() have crashed Android.

Maybe we could just use a .bashrc file that makes every terminal a root terminal??
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc9">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Sat May 15 12:48:44 2010">
 May 15, 2010
 </span>



 </div>










 <span class="author">

 <a name="c9" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c9">#9</a>


 <a class="userlink" href="https://code.google.com/u/115781397614770090008/">CJE...@gmail.com</a></span>

<pre>After many hours toiling with the source, I had a brilliant idea.  Although it
doesn't give ASE scripts root access, you can perform root commands.  It uses the
functionality of 'su -c &lt;command&gt;'.  When calling su -c the user has to allow for
each command called.  Using the following script, with the syntax 'sush "&lt;command1&gt;"
"&lt;command2&gt;" ... "&lt;commandN&gt;"' you can now use root-based commands in ASE scripts! =)

I would put sush in /system/xbin, I will not explain how to do this.

Example in Lua (shows usage and limitations):

[WILL WORK]
require "android"
os.execute('sush "mount -o remount,rw -t yaffs2 /dev/block/mtdblock4 /system" "cp
/system/build.prop /system/build.prop.old"')


[WILL NOT WORK]
require "android"
os.execute('sush "mount -o remount,rw -t yaffs2 /dev/block/mtdblock4 /system"')
os.execute("cp /system/build.prop /system/build.prop.old")
</pre>

 <div class="attachments">








 <table border="0" cellpadding="2" cellspacing="3">
 <tbody><tr><td width="20">
 <a href="https://android-scripting.googlecode.com/issues/attachment?aid=7848804342329889892&amp;name=sush&amp;token=ABZ6GAd14qgv-VfWhS-NrnSJgIlJe70upg%3A1430697376185&amp;id=184&amp;mod_ts_token=ABZ6GAcYS89eshBGhUVk742nbdabghivYA%3A1430697376185">
 <img src="Issue%20184%20-%20android-scripting%20-%20Allow%20running%20scripts%20as%20root%20on%20rooted%20phones%20-%20Scripting%20Layer%20for%20Android%20brings%20scripting%20languages%20to%20Android.%20-%20Google%20Project%20Hosting_files/paperclip.gif" height="15" width="15" border="0">
 </a>
 </td>
 <td style="min-width:16em" valign="top">

 <b>sush</b>
 <br>
 374 bytes


 &nbsp; <a href="https://code.google.com/p/android-scripting/issues/attachmentText?id=184&amp;aid=7848804342329889892&amp;name=sush&amp;token=ABZ6GAd14qgv-VfWhS-NrnSJgIlJe70upg%3A1430697376185" target="_blank">View</a>

 &nbsp; <a href="https://android-scripting.googlecode.com/issues/attachment?aid=7848804342329889892&amp;name=sush&amp;token=ABZ6GAd14qgv-VfWhS-NrnSJgIlJe70upg%3A1430697376185&amp;id=184&amp;mod_ts_token=ABZ6GAcYS89eshBGhUVk742nbdabghivYA%3A1430697376185">Download</a>

 </td>

 </tr>

 </tbody></table>



 </div>


 </div>






 <div class="cursor_off vt issuecomment" id="hc10">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu May 20 10:06:07 2010">
 May 20, 2010
 </span>



 </div>










 <span class="author">

 <a name="c10" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c10">#10</a>


 <a class="userlink" href="https://code.google.com/u/firer4t@googlemail.com/">firer4t@googlemail.com</a></span>

<pre>this is a horribly insecure way to do it, but

#!/sytem/bin/sh
echo "#!/sytem/bin/sh
mount -o remount,rw -t yaffs2 /dev/block/mtdblock4 /system
cp /system/build.prop /system/build.prop.old" &gt; /sqlite_stmt_journals/foo.sh
su -c "sh /sqlite_stmt_journals/foo.sh"
rm /sqlite_stmt_journals/foo.sh


nasty thing about it is if the user ticks always allow ( on su perms ) ase will 
always be able to execute that script as root!!
should at least check that the file did get created as we expected..

</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc13">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Sun Jul  4 07:18:26 2010">
 Jul 4, 2010
 </span>



 </div>










 <span class="author">

 <a name="c13" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c13">#13</a>


 <a class="userlink" href="https://code.google.com/u/116852494252092220349/">girts.ni...@gmail.com</a></span>

<pre>As horrible as the above, but atleast does not require an echo to a su - runnable file (all kinds of problems with escaping for advanced scripts) - basically calls the script itself with su if not root:

#!/system/bin/sh
if [ "$(id -u)" == "0" ]; then
  echo -e "\n\n"
  echo -e "Mounting /system RW...\n"
  mount -o remount,rw -t yaffs2 /dev/block/mtdblock3 /system
else
  echo -e "Getting root priveleges\n"
  su&lt;$0
fi

</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc14">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Sun Sep  5 05:35:13 2010">
 Sep 5, 2010
 </span>



 </div>










 <span class="author">

 <a name="c14" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c14">#14</a>


 <a class="userlink" href="https://code.google.com/u/103362809880784393477/">TheW...@gmail.com</a></span>

<pre>CEnnis:
thanks for the workaround, sush is working great with my bash scripts!
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc15">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu Dec  2 00:42:28 2010">
 Dec 2, 2010
 </span>



 </div>










 <span class="author">

 <a name="c15" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c15">#15</a>


 <a class="userlink" href="https://code.google.com/u/107164681719825828065/">eic...@gmail.com</a></span>

<pre>Given
$ cat /sdcard/sl4a/scripts/my_uid.py
import os
print "UID=", os.getuid()
$ cat /sdcard/sl4a/scripts/execsu.py
import os
import sys

pythonexe = os.path.join(sys.prefix, "bin/python")
print "before", os.getuid()
os.system("%s -c 'import os; print os.getuid()'" % pythonexe)
os.execv("/system/xbin/su", ["su", "-c", "%s /sdcard/sl4a/scripts/my_uid.py" % pythonexe])

Runnning execsu.py from SL4A displays 
   before 10105
   10105
   UID= 0
under rooted CyanogenMod 6 (you get a prompt from the su-manager before the UID=0.)

I used os.execv directly because "import subprocess" fails to import select, and I suppose using os.execvp would have simplified it a little as well - to use this, all you need is one "invoke su" wrapper, which strips down to

import os, sys
pythonexe = os.path.join(sys.prefix, "bin/python")
os.execv("/system/xbin/su", ["su", "-c", "%s /sdcard/sl4a/scripts/my_program.py" % pythonexe])

and then my_program.py itself is whatever you want to run as root.  (I dug into this because I actually want a helper to turn device_provisioned back on in settings.db...)
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc16">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu Jan  6 12:11:37 2011">
 Jan 6, 2011
 </span>



 </div>










 <span class="author">

 <a name="c16" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c16">#16</a>


 <a class="userlink" href="https://code.google.com/u/104181773115890270831/">hueth...@gmail.com</a></span>

<pre>I can't get sush to work. I downloaded the file and copied it to /system. I know above it recommends /system/xbin, but I figured /system should work. But when I try and do 

os.system('sush &lt;somecommand&gt;') 

in a python script I get sush: permission denied

ANy ideas?
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc17">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Tue Feb  1 06:24:25 2011">
 Feb 1, 2011
 </span>



 </div>










 <span class="author">

 <a name="c17" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c17">#17</a>


 <a class="userlink" href="https://code.google.com/u/110080375247127650915/">brettway...@gmail.com</a></span>

<pre>permission denied might actually mean that the file is not found.  Try using the recommended path (/system/xbin) and see if that fixes the problem.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc18">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Tue Mar  8 12:06:08 2011">
 Mar 8, 2011
 </span>



 </div>










 <span class="author">

 <a name="c18" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c18">#18</a>


 <a class="userlink" href="https://code.google.com/u/111060425178316724837/">pink.ban...@gmail.com</a></span>

<pre>How about something like:

if os.getuid() != 0:
   cmd="su -c `cat /proc/%s/cmdline`" % os.getpid()
   os.execute(cmd)
   sys.exit()

at the start of the code? (Python)
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc19">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu Mar 31 20:29:30 2011">
 Mar 31, 2011
 </span>



 </div>










 <span class="author">

 <a name="c19" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c19">#19</a>


 <a class="userlink" href="https://code.google.com/u/113887975856809340324/">mma...@mailinator.com</a></span>

<pre>I used sush posted above and created the script:

#!/system/bin/sh
sush "sh /sdcard/myscript.sh"

That worked perfectly. I can now add scripts to Tasker by linking to the above script to run my actual script, "myscript.sh". This of course has the drawback of not being secure in the least. It works for now. 

</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc20">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Jun  6 06:47:54 2011">
 Jun 6, 2011
 </span>



 </div>










 <span class="author">

 <a name="c20" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c20">#20</a>


 <a class="userlink" href="https://code.google.com/u/115781397614770090008/">CJE...@gmail.com</a></span>

<pre>@hueth...@gmail.com

if you're going to put it in /system then you'll have to do /system/sush, which is annoying, if /system/xbin isn't there, put it in /system/bin.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc21">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Aug 22 07:28:16 2011">
 Aug 22, 2011
 </span>



 </div>










 <span class="author">

 <a name="c21" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c21">#21</a>


 <a class="userlink" href="https://code.google.com/u/104844908041444355275/">poetter...@googlemail.com</a></span>

<pre>Hi,

if i follow this example:


$ cat /sdcard/sl4a/scripts/my_uid.py
import os
print "UID=", os.getuid()
$ cat /sdcard/sl4a/scripts/execsu.py
import os
import sys

pythonexe = os.path.join(sys.prefix, "bin/python")
print "before", os.getuid()
os.system("%s -c 'import os; print os.getuid()'" % pythonexe)
os.execv("/system/xbin/su", ["su", "-c", "%s /sdcard/sl4a/scripts/my_uid.py" % pythonexe])

I end up with message: could not load needed library 'libphython2.6.so' ...

I tried setting PYTHONHOME, PYTHONPATH, PATH and LD_LIBRARY_PATH in a sh script and call python from within, but the variables are not exported when started with su -c.

Is there a way to set these variables permanently, so that they are recognized from Shell scripts and python can be started as both root and non root?
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc22">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Oct  3 13:58:33 2011">
 Oct 3, 2011
 </span>



 </div>










 <span class="author">

 <a name="c22" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c22">#22</a>


 <a class="userlink" href="https://code.google.com/u/100881048868628458396/">albertas...@gmail.com</a></span>

<pre>Here's a script I put at /bin/python that works for me to start the interpreter from the command line::

  #!/bin/sh
  export PYTHONPATH=/sdcard/com.googlecode.pythonforandroid/extras/python:/sdcard/com.googlecode.pythonforandroid/files/python/lib/python26.zip
  export PYTHONHOME=/data/data/com.googlecode.pythonforandroid/files/python/ 
  export LD_LIBRARY_PATH=/data/data/com.googlecode.pythonforandroid/files/python/lib/
  exec /data/data/com.googlecode.pythonforandroid/files/python/bin/python "$@"

With this `su -c "python script.py"` works fine.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc23">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu Jan 12 15:21:58 2012">
 Jan 12, 2012
 </span>



 </div>










 <span class="author">

 <a name="c23" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c23">#23</a>


 <a class="userlink" href="https://code.google.com/u/118323029386640613972/">kitsu...@gmail.com</a></span>

<pre>Note: over-writing the value of LD_LIBRARY_PATH _will_ cause Android system tools to stop working (in the active session). I was just trying to launch SL4A in server mode from ConnectBot using the am tool, but it kept failing with linker errors.

Change the above to "export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/data/data/com.googlecode.pythonforandroid/files/python/lib/" and it will work for both Python and any subsequent commands.

</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc24">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Thu Mar 29 13:33:10 2012">
 Mar 29, 2012
 </span>



 </div>










 <span class="author">

 <a name="c24" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c24">#24</a>


 <a class="userlink" href="https://code.google.com/u/116540100146296923536/">francwal...@gmail.com</a></span>

<pre>Unfortunately it is not possible to use sush like this:

sush "command 1"
"command 2"
"command 3"

It is neccessary to write it in one line, what is with Android phones a bit difficult to view, write and read.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc25">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Jun  4 17:24:46 2012">
 Jun 4, 2012
 </span>



 </div>










 <span class="author">

 <a name="c25" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c25">#25</a>


 <a class="userlink" href="https://code.google.com/u/101601787836440824300/">Darten.b...@gmail.com</a></span>

<pre>The whole “su” thing makes only sense if not everything can get root rights! sush fails horribly here.

To make it right:
1)
$ su -c '/absolute/path/to/command with as much arguments you want'

Always call your command with absolute path, so the user can check if it trusts it. As $PATH is not filtered by su, relative commands should be rejected by su (but it fails here).

2)
Does Android’s shared library loader fail on ignoring LD_LIBRARY_PATH on suid programs like su? BUG! Or does it just not remove it from the environment?

3)
Assuming we want to run a couple of python scripts as root, the user trusts those scripts. For two reasons I want to split my script in two: a generic python wrapper and the real script. a) the python binary from sl4a doesn’t run without setup and b) the minimum setup necessary should not be repeated in all scripts. The call will look like

su -c '/path/to/pythonwrapper /script/to/run/as/root'

This runs "/the/shell/of/root -c '/path/to/pythonwrapper /script/to/run/as/root'".

I can’t do much for the root-shell, beyond hoping that Android removes LD_LIBRARY_PATH from environment in the future, or su starts cleaning it (in Cyanogenmod 7.1 it does not). The shell is hopefully too simple to load profiles or anything else.

4)
The pythonwrapper runs from a possibly hostile environment, as root.
Lets implement it in shell. The first line should be

#!/the/shell/of/root
# which for me is /system/bin/sh

If this is a security risk, I was already fucked in 3). The rest is:

# clean the environment of all PYTHON*
unset "${!PYTHON@}"  # doesn’t work in my crappy Android shell

dataPath=/data/data/com.googlecode.pythonforandroid/files/python
LD_LIBRARY_PATH=/vendor/lib:/system/lib:$dataPath/lib \
PYTHONHOME=$dataPath \
PYTHONPATH=/vendor/lib:/system/lib:/sdcard/com.googlecode.pythonforandroid/extras/python \
exec "$dataPath"/bin/python "$@"

Assuming that simple shell doesn’t read aliases and functions from the environment, because “exec” may be one.

5) now it is on the “trusted script” to clean up from a possible attacker. Emptying the environment may be one thing to do.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc26">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Jul  9 06:41:29 2012">
 Jul 9, 2012
 </span>



 </div>










 <span class="author">

 <a name="c26" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c26">#26</a>


 <a class="userlink" href="https://code.google.com/u/104088163112404361701/">MQue...@gmail.com</a></span>

<pre>I've been after this issue for a few days now and i've tried most of the above fixs, but they didn't work.  The problem with using su is that only the root (uid=0) and shell (uid=2000) users are allowed to use it.  All other users, in my cases my application, receive "su: uid XXXX not allowed to su".  This is done for security reasons, no one wants a rogue application with root permissions. O wait we do... So my work around was to recompile su binary without this nasty security catch, called it suu (substitute user unrestricted), pushed it into /system/xbin, gave it permissions (chmod 6755 suu), and use it instead of su.  So far its been working pretty well.  I'm awhere this is a massive security hole, but any method of giving an application root rights is a security hole.  Hope that helps.
</pre>

 <div class="attachments">








 <table border="0" cellpadding="2" cellspacing="3">
 <tbody><tr><td width="20">
 <a href="https://android-scripting.googlecode.com/issues/attachment?aid=1840026000&amp;name=suu&amp;token=ABZ6GAfGWX_i7_rDe110IYorMuwfegj8_w%3A1430697376193&amp;id=184&amp;mod_ts_token=ABZ6GAe8-6O2bVOFo5JM6tjxwzTGU57U0Q%3A1430697376193">
 <img src="Issue%20184%20-%20android-scripting%20-%20Allow%20running%20scripts%20as%20root%20on%20rooted%20phones%20-%20Scripting%20Layer%20for%20Android%20brings%20scripting%20languages%20to%20Android.%20-%20Google%20Project%20Hosting_files/paperclip.gif" height="15" width="15" border="0">
 </a>
 </td>
 <td style="min-width:16em" valign="top">

 <b>suu</b>
 <br>
 62.9 KB


 &nbsp; <a href="https://android-scripting.googlecode.com/issues/attachment?aid=1840026000&amp;name=suu&amp;token=ABZ6GAfGWX_i7_rDe110IYorMuwfegj8_w%3A1430697376193&amp;id=184&amp;mod_ts_token=ABZ6GAe8-6O2bVOFo5JM6tjxwzTGU57U0Q%3A1430697376193">Download</a>

 </td>

 </tr>

 </tbody></table>



 </div>


 </div>






 <div class="cursor_off vt issuecomment" id="hc27">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Mon Jul  9 09:47:15 2012">
 Jul 9, 2012
 </span>



 </div>










 <span class="author">

 <a name="c27" href="https://code.google.com/p/android-scripting/issues/detail?id=184#c27">#27</a>


 <a class="userlink" href="https://code.google.com/u/101601787836440824300/">Darten.b...@gmail.com</a></span>

<pre>No, _giving_ a specific application I know root-rights is not a security hole per se. – But having a way for all application to _take_ root-rights is.

My su is not restricted to specific users, everyone can call it and a window pops up on the phone asking if I want to permit or deny this.
</pre>

</div>

