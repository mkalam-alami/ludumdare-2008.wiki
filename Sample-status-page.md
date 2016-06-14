This is sample code for the "status" page imported in the header.

## How it works

The page consists in a series of pre-made blocks for the header, toggled through the use of a "hidden" CSS class. Find the block you want and remove the "hidden" class to enable it, and it will appear.

Countdowns are enabled thanks to the use of a "clock" CSS class, plus the "title" and "msg" attributes. The latter two hold respectively the date to countdown to, and the message to display when the countdown is over. So at no point you need to fiddle with PHP classes, all is done through HTML.

> Notes:
> * The header is updated by hand through the Wordpress administration, so the snippet below is probably obsolete. Plus it references uploaded images, which are not in the sources.
> * FYI the countdown is managed by JavaScript code in `/compo/themes/ludum/header.php`).

## The code (grabbed after the LD35 event)

```

<div class="section toppad botpad round-bot">
<div class="biggercell bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/jam2.jpg');">
<div class="overlay"></div>
<div class="botleft hidden"><img src="http://ludumdare.com/compo/wp-content/uploads/2011/11/PlayRate80Star.png" alt="PlayRate80Star" class="aligncenter size-full wp-image-419119" height="80" width="300"></div>
<div class="name" style="color:#0FA;text-shadow:0 1px #084;font-size:22px">Ludum Dare 35</div>
<div class="desc">Coming April 15th-18th Weekend</div>
<div class="clock botright" title="Sat, 16 Apr 2016 01:00:00 UTC" msg="GO! GO! GO!" style="color:#F80;">GO! GO! GO!</div>
<div class="name botright hidden">Growing, Two button controls</div>
<p> <a href="http://ludumdare.com/compo/2016/04/13/welcome-to-ludum-dare-35/" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="biggercell bigcell cell" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/jam2.jpg');">
<div class="overlay"></div>
<div class="botleft hidden"><img src="http://ludumdare.com/compo/wp-content/uploads/2011/11/PlayRate80Star.png" alt="PlayRate80Star" class="aligncenter size-full wp-image-419119" height="80" width="300"></div>
<div class="name" style="color:#F62;text-shadow:0 1px #820;font-size:22px">Ludum Dare 35</div>
<div class="desc">The Theme is:</div>
<div class="clock botright hidden" title="Sat, 18 Apr 2016 01:00:00 UTC" msg="GO! GO! GO!" style="color:#F80;">GO! GO! GO!</div>
<div class="name botright">Shapeshift</div>
<p> <a onclick="javascript:window.open('https://twitter.com/ludumdare/status/721141090993049600'); return false;" href="https://twitter.com/ludumdare/status/721141090993049600" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/judgement.jpg');">
<div class="overlay"></div>
<div class="botleft hidden"><img src="http://ludumdare.com/compo/wp-content/uploads/2011/11/PlayRate80Star.png" alt="PlayRate80Star" class="aligncenter size-full wp-image-419119" height="80" width="300"></div>
<div class="name" style="color:#F2C;text-shadow:0 1px #802;font-size:22px">Judging ends in</div>
<div class="desc">Click here to start</div>
<div class="clock botright" title="Tue, 10 May 2016 01:00:00 UTC" msg="RESULTS SOON" style="color:#08F;font-size:22px">RESULTS SOON</div>
<p> <a href="http://ludumdare.com/compo/ludum-dare-35/" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/jam3.jpg');">
<div class="overlay"></div>
<div class="botleft"></div>
<div class="name" style="color:#FC2;text-shadow:0 1px #860;font-size:22px">Submission Hour ends</div>
<div class="desc">Submission Hour! Submit now!</div>
<div class="clock botright" title="Tue, 19 Apr 2016 02:00:00 UTC" msg="GO! GO! GO!" style="color:#F80;">GO! GO! GO!</div>
<p> <a href="http://ludumdare.com/compo/ludum-dare-35/?action=edit" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/jam3.jpg');">
<div class="overlay"></div>
<div class="botleft"></div>
<div class="name" style="color:#FC2;text-shadow:0 1px #860;font-size:22px">Submission Hour ends</div>
<div class="desc">Compo Submission Hour! Submit now!</div>
<div class="clock botright" title="Mon, 18 Apr 2016 02:00:00 UTC" msg="GO! GO! GO!" style="color:#F80;">GO! GO! GO!</div>
<p> <a href="http://ludumdare.com/compo/ludum-dare-35/?action=edit" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="biggercell bigcell cell" style="display:none;background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/jam2.jpg');">
<div class="overlay"></div>
<div class="botleft"></div>
<div class="name" style="color:#0FA;text-shadow:0 1px #084;font-size:22px">Ludum Dare 34</div>
<div class="desc">Coming December 11th-14th Weekend</div>
<div class="clock botright" title="Fri, 12 Dec 2015 02:00:00 UTC" msg="Results Soon" style="color:#8F0;font-size:26px;">Results Soon</div>
<p> <a href="http://ludumdare.com/compo/" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/jam3.jpg');">
<div class="overlay"></div>
<div class="botleft"></div>
<div class="name" style="color:#FC2;text-shadow:0 1px #860;font-size:20px">October Challenge ends</div>
<div class="desc">Make a game – Take it to Market – Earn $1</div>
<div class="clock botright" title="Sun, 1 Nov 2015 11:00:00 UTC" msg="Ended. Submit Now!" style="color:#F80;font-size:24px">Ended. Submit Now!</div>
<p> <a href="http://ludumdare.com/compo/2015/09/28/october-challenge-2015/" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2015/11/twobuttons.jpeg');">
<div class="overlay"></div>
<div class="botleft"></div>
<div class="name" style="color:#0AF;text-shadow:0 1px #048;font-size:22px">The Jam ends in</div>
<div class="desc">Solo and Teams, relaxed, 72 hours. Submit here!</div>
<div class="clock botright" title="Tue, 19 Apr 2016 01:00:00 UTC" msg="GO! GO! GO!" style="color:#8F0;">GO! GO! GO!</div>
<p> <a href="http://ludumdare.com/compo/ludum-dare-35/?action=edit" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2015/11/growing.jpeg');">
<div class="overlay"></div>
<div class="botleft"></div>
<div class="name" style="color:#0FA;text-shadow:0 1px #084;font-size:22px">The Compo ends in</div>
<div class="desc">Solo, from scratch, with source, in 48 hours.</div>
<div class="clock botright" title="Mon, 18 Apr 2016 01:00:00 UTC" msg="GO! GO! GO!" style="color:#8F0;">GO! GO! GO!</div>
<p> <a href="http://ludumdare.com/compo/ludum-dare-35/?action=edit" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/finalfull.jpg');">
<div class="overlay" style="display:none;"></div>
<div class="name" style="color:#F84;text-shadow:0 1px #028;display:none;">Theme Voting</div>
<div class="desc" style="display:none;">4 Rounds of voting, new rounds every day! The top 20 themes will be your Final Round!</div>
<div class="clock botright" title="Tue, 30 Dec 2014 02:00:00 UTC" msg="Results Soon" style="color:#F8C;display:none;">Results Soon</div>
<p> <a href="http://ludumdare.com/compo/ld33-theme-voting-round-5-of-5/"><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/judgement.jpg');">
<div class="overlay"></div>
<div class="botleft"><img src="http://ludumdare.com/compo/wp-content/uploads/2011/11/PlayRate80Star.png" alt="PlayRate80Star" class="aligncenter size-full wp-image-419119" height="80" width="300"></div>
<p> <a href="http://ludumdare.com/compo/ludum-dare-35/" title=""><img src="/_.png" class="blank"></a>
</p></div>
<div class="bigcell cell hidden" style="background-image:url('http://ludumdare.com/compo/wp-content/uploads/2011/11/judgement.jpg');">
<div class="overlay"></div>
<div class="botleft hidden"><img src="http://ludumdare.com/compo/wp-content/uploads/2011/11/PlayRate80Star.png" alt="PlayRate80Star" class="aligncenter size-full wp-image-419119" height="80" width="300"></div>
<div class="name" style="color:#F2C;text-shadow:0 1px #802;font-size:22px">Ludum Dare 34 Results</div>
<div class="desc hidden">See the winners!</div>
<div class="clock botright hidden" title="Tue, 12 May 2015 01:00:00 UTC" msg="RESULTS SOON" style="color:#08F;">RESULTS SOON</div>
<p> <a href="http://ludumdare.com/compo/ludum-dare-34/" title=""><img src="/_.png" class="blank"></a>
</p></div>
</div>
<div class="section fatsection">
<div class="group-right">
<div class="free link hidden" title="I dunno! Click! There might be treasure!">What’s going on?<a href="http://ludumdare.com/compo/2014/11/25/whats-going-on/"><img src="/_.png" class="blank"></a></div>
<div class="free link">Rules<a href="http://ludumdare.com/compo/rules/"><img src="/_.png" class="blank"></a></div>
<p></p></div>
<div class="group-left">
<div class="free link hidden">LD34 Announcement<a href="http://ludumdare.com/compo/2015/11/17/ludum-dare-34-in-3-5-weeks-theme-selection-micro-site-is-live/"><img src="/_.png" class="blank"></a></div>
<div class="free link hidden">Future<a href="http://ludumdare.com/compo/2015/07/20/starship-the-new-ludum-dare-in-great-detail-2/"><img src="/_.png" class="blank"></a></div>
<div class="free link">Real World Gatherings<a href="http://ludumdare.com/compo/2016/03/02/real-world-gatherings-for-ludum-dare-35/"><img src="/_.png" class="blank"></a></div>
<div class="free link">Deals<a href="http://ludumdare.com/compo/2016/03/02/ludum-deals-for-ludum-dare-35/"><img src="/_.png" class="blank"></a></div>
<div class="free link" style="display:none">Jam Assets<a href="http://ludumdare.com/compo/2015/04/03/free-jam-assets-for-ludum-dare-32-jam-only/"><img src="/_.png" class="blank"></a></div>
<div class="free link" title="Wallpapers">Wallpapers<a href="http://ludumdare.com/compo/2016/03/02/wallpapers-for-ludum-dare-35/"><img src="/_.png" class="blank"></a></div>
<div class="free link" title="">Tools<a href="http://ludumdare.com/compo/tools/"><img src="/_.png" class="blank"></a></div>
<div class="free link hidden" title="">MiniLD #66<a href="http://ludumdare.com/compo/2016/03/02/minild-66-announcement-2/"><img src="/_.png" class="blank"></a></div>
<div class="free link hidden" title="">MiniLD #66<a href="http://ludumdare.com/compo/2015/11/05/mini-ludum-dare-63/"><img src="/_.png" class="blank"></a></div>
<div class="free link hidden" title="">#HardDare<a href="http://ludumdare.com/compo/2015/11/05/how-i-ended-2014-and-plan-to-end-2015-a-non-jam/"><img src="/_.png" class="blank"></a></div>
<div class="free link" title="">Warmup<a href="http://ludumdare.com/compo/2016/04/08/warmup-weekend-for-ludum-dare-35/"><img src="/_.png" class="blank"></a></div>
<div class="free link hidden" title="">Rules<a href="http://ludumdare.com/compo/rules/"><img src="/_.png" class="blank"></a></div>
<p></p></div>
</div>
<style>.important{background:#C30!important;color:#FF0!important;}.important a{color:#000!important;}.important a:hover{color:#FFF!important;}</p>
<p>.announce {
  background:#FC2;
  color:#620;
}
.announce a {
  color:#C40;
}
.announce a:hover {
  color:#FFF;
}</p>
<p>/*
.announce a {
  color:#880;
}
.announce a:hover {
  color:#FFF;
}*/
</style>
<div class="section toppad round-top"></div>
<div class="announce botpad" style="display:none;">The Ludum Dare 32 Theme is: <strong>An Unconventional Weapon</strong></div>
<div class="announce botpad hidden" style="background:#4AF;color:#028;">Keep working until the deadline! <strong>Submission Hour</strong> begins soon! An extra hour to submit your game!</div>
<div class="announce botpad hidden" style="background:#4AF;color:#026;"><strong>Submission Hour!</strong> <a href="http://ludumdare.com/compo/ludum-dare-35/?action=edit" style="color:#0F8;"><strong>Submit</strong></a> your Compo games now! Jammers keep working! Voting will start soon!</div>
<div class="announce botpad hidden" style="background:#4AF;color:#026;"><strong>Submission Hour!</strong> <a href="http://ludumdare.com/compo/ludum-dare-35/?action=edit" style="color:#0F8;"><strong>Submit</strong></a> your Jam games now!</div>
<div class="announce botpad hidden" style="background:#CCF;color:#026;">Join us on <a onclick="javascript:window.open('http://twitter.com/ludumdare'); return false;" href="http://twitter.com/ludumdare" style="color:#08F;"><strong>Twitter</strong></a> and <a href="/compo/irc/" style="color:#08F;"><strong>IRC</strong></a> (<strong>#ludumdare</strong> on Afternet.org) for the <strong>Theme Announcement!</strong></div>
<div class="section toppad hidden" style=""></div>
<div class="announce botpad hidden" style="background:#889;color:#EEE;">Thanks everyone for coming out! For the next 3 weeks, we’ll be <strong>Playing and Rating</strong> the games you created.<br>You <strong style="color:#4CF">NEED</strong> ratings to get a score at the end. <strong>Play and Rate</strong> games to help others find your game.<br>We’ll be announcing Ludum Dare 36’s August date alongside the results.</div>
<div class="announce botpad hidden" style="background:#6F0;color:#260;"><strong>New Server</strong>: Welcome to the New (less expensive) Server! Find any problems? <a href="http://ludumdare.com/compo/2016/03/18/moving-servers-march-18th-20th-weekend/">Report them here</a>.</div>
<div class="section toppad" style=""></div>
```
