<table width="100%" cellpadding="0" cellspacing="0"><tbody>
 <tr>
 <td class="vt h3" style="padding:0 5px" nowrap="nowrap">
 <img src="Issue%20271%20-%20android-scripting%20-%20Add%20triggers%20that%20work%20more%20like%20cron%20-%20Scripting%20Layer%20for%20Android%20brings%20scripting%20languages%20to%20Android.%20-%20Google%20Project%20Hosting_files/star_off.gif" style="cursor:pointer" id="star" title="Vote for this issue and get email change notifications" onclick="_toggleStar(this,'','android-scripting',271, codesite_token); _syncStarIcons(this, 'star2')" height="15" width="15">

 Issue <a href="https://code.google.com/p/android-scripting/issues/detail?id=271">271</a>:
 </td>
 <td class="vt" width="90%">
 <span class="h3">Add triggers that work more like cron</span>
 </td>
 <td>

 <div class="pagination">
 <a href="https://code.google.com/p/android-scripting/issues/detail?id=264" title="Prev" rel="nofollow">‹ Prev</a>
 40 of 281
 <a href="https://code.google.com/p/android-scripting/issues/detail?id=272" title="Next" rel="nofollow">Next ›</a>
 </div>
 </td>
 </tr>
 <tr>
 <td></td>
 <td nowrap="nowrap">
 46 people starred this issue and may be notified of changes.
 </td>
 <td nowrap="nowrap" align="center">
 <a href="https://code.google.com/p/android-scripting/issues/list?cursor=android-scripting%3A271">Back to list</a>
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

 <a class="userlink" href="https://code.google.com/u/116649822888201882715/">felix.ar...@gmail.com</a>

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
 <span class="date" title="Sat Mar 27 12:26:24 2010">Mar 27, 2010</span>

 </div>
<pre>Currently triggers launch a script every n seconds. A behavior more like 
cron where a script can be run repeatedly at certain times would also be 
useful.
</pre>

</div>

 <div class="cursor_off vt issuecomment" id="hc1">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Fri Jul  8 04:53:03 2011">
 Jul 8, 2011
 </span>



 </div>










 <span class="author">

 <a name="c1" href="https://code.google.com/p/android-scripting/issues/detail?id=271#c1">#1</a>


 <a class="userlink" href="https://code.google.com/u/mprz1024@gmail.com/">mprz1024@gmail.com</a></span>

<pre>Why not implement cron directly? I've always thought a phone needs a launch scheduler; one tht works exactly like cron. (i.e. you can do something such as */5 * * 7,8 6-7 xxx).

A crond service for Android would be very useful, not just for SL4A, but for anything else, provided you could call any application or perform activities with some sort of activity chooser.
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc2">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Fri Jul  8 13:31:57 2011">
 Jul 8, 2011
 </span>



 </div>










 <span class="author">

 <a name="c2" href="https://code.google.com/p/android-scripting/issues/detail?id=271#c2">#2</a>


 <a class="userlink" href="https://code.google.com/u/100439304278830994363/">mplscor...@gmail.com</a></span>

<pre>2nd
</pre>
 </div>




 <div class="cursor_off vt issuecomment" id="hc3">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Wed Sep 28 09:04:56 2011">
 Sep 28, 2011
 </span>



 </div>










 <span class="author">

 <a name="c3" href="https://code.google.com/p/android-scripting/issues/detail?id=271#c3">#3</a>


 <a class="userlink" href="https://code.google.com/u/116583483973638307956/">Paul.A.D...@gmail.com</a></span>

<pre>check out TaskBomb on the android markey, it does what you're asking for
<a href="https://market.android.com/details?id=org.androidideas.taskbomb&amp;feature=search_result" rel="nofollow">https://market.android.com/details?id=org.androidideas.taskbomb&amp;feature=search_result</a>
</pre>


 </div>






 <div class="cursor_off vt issuecomment" id="hc4">
 <div style="float:right; margin-right:.3em; text-align:right">
 <span class="date" title="Fri Jan  6 20:20:18 2012">
 Jan 6, 2012
 </span>



 </div>










 <span class="author">

 <a name="c4" href="https://code.google.com/p/android-scripting/issues/detail?id=271#c4">#4</a>


 <a class="userlink" href="https://code.google.com/u/Jamaal.Speights@gmail.com/">Jamaal.Speights@gmail.com</a></span>

<pre>Just curious why can't you just use the time module in python inside of a while loop and either 
a) time.sleep(x) for the time you want or
b) inside of the loop check the current time and compare against your static time.  

After the task has ran you can of course reset the variable for (in this case x, time.sleep(x)) or increment the next day for your script to run?  

If its possible to do this, it wouldn't be hard to just write your own cron.py lib and import to the scripts you need to run at a certain time etc.
  
</pre>


</div>

