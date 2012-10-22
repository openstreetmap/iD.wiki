    alexbarth: #idparty!
    [12:00pm] alexbarth: sorry, this is misleading, there's no room #idparty, just used the pound sign in the hashtag spirit : p
    [12:00pm] alexbarth: RichardF: tmcw: should we get started?
    [12:00pm] brianpWins joined the chat room.
    [12:00pm] _sev|work joined the chat room.
    [12:00pm] RichardF: ¡hola! yes, ok
    [12:00pm] alexbarth: who else is here for the iD check in? jfire? samanbb ?
    [12:00pm] alexbarth: muy buenos dias
    [12:00pm] jfire: present!
    [12:00pm] samanbb: hey
    [12:01pm] tmcw: heyo
    [12:01pm] • RichardF will pretend not to be too distracted by today's cycling shitstorm
    [12:01pm] tmcw: RichardF: um did lance finally...
    [12:01pm] tmcw: (googles)
    [12:01pm] tmcw: heh
    [12:01pm] tmcw: okay
    [12:01pm] • RichardF laughs
    [12:02pm] RichardF: ok, so, I guess the two things I'd like to pin down today are
    [12:02pm] RichardF: 1. roughly what we should be tackling first
    [12:02pm] Blackadder: RichardF: doping use by OSMers who edit more than 10,000 houses per day
    [12:02pm] RichardF: 2. what we keep as 'independent'/portable, and what we implement as a Dojo app
    [12:03pm] RichardF: what does everyone else want to talk about? (apart from cycling, obviously)
    [12:03pm] alexbarth: cool, i'd add as (3) we should make sure our alpha 1 backlog is up to date https://github.com/systemed/iD/wiki/Alpha-1 <
    [12:03pm] tmcw: I'd also like to discuss what the process for testing/proofing this will be
    [12:04pm] tmcw: Like, using a sandbox or something like that, basically just what happens when we get closer to 'actually pushing changesets'
    [12:04pm] RichardF: cool, yes
    [12:05pm] RichardF: shall we start with that one?
    [12:05pm] alexbarth: fine by me
    [12:05pm] simonpoole_ joined the chat room.
    [12:05pm] RichardF: with P2, we had an instance on .dev.osm.org that was automatically updated from the latest source
    [12:05pm] • alexbarth takes minutes here http://meetingwords.com/Z4B2oeVdTI
    [12:06pm] alexbarth: which is not functional right now i take it
    [12:06pm] RichardF: yep
    [12:06pm] RichardF: http://random.dev.openstreetmap.org/potlatch2/potlatch2.html - I think it's broken at the moment, but basically the idea was that it pulled the latest git source, compiled, and then ran against the api06.dev.osm.org test database
    [12:06pm] RedFox left the chat room. (Quit: Parti)
    [12:07pm] RichardF: obviously with JS you can omit the compile step (for testing, anyway - presuming there's minification that can be done before deploying to production)
    [12:07pm] alexbarth: RichardF: o, but http://api06.dev.osm.org/  is an API we could point a first functioning iD at w/o worrying about funky write ops?
    [12:07pm] RichardF: yes, absolutely
    [12:07pm] alexbarth: tmcw: is that what you've been looking for?
    [12:08pm] jfire: provided we have CORS support we can even test with a local checkout pointed at the right API url
    [12:08pm] RichardF: aiui it's a fully functional copy of the current Rails port, just with a test db behind it
    [12:08pm] _sev|work left the chat room. (Quit: This computer has gone to sleep)
    [12:08pm] tmcw: I think something like a .dev.osm.org server would be awesome
    [12:08pm] RichardF: so yes, if we get CORS on the main site I'm guessing it'll propagate to api06 too
    [12:09pm] RichardF: policy for *.dev.osm.org is that it's username.dev... rather than projectname.dev... but I can happily set stuff up on richard.dev.osm.org if needs be
    [12:10pm] alexbarth: tmcw .dev.osm.org would be awesome for what? hosting a test instance of iD? or do you see any other needs?
    [12:10pm] Firefishy: The dev server account policy: http://wiki.openstreetmap.org/wiki/Dev_Server_Account_Policy + http://wiki.openstreetmap.org/wiki/Using_the_dev_server#Getting_An_Account
    [12:11pm] tmcw: For having a test instance, and for having something to test against; like for instance having samanbb on UI stuff it'd be nice to not require a local dev server in order to do the full 'create change -> commit -> success' loop
    [12:12pm] RichardF: you should be able just to point your local copy against api06 then, I think
    [12:12pm] alexbarth: tmcw: RichardF: right.
    [12:12pm] alexbarth: so no need for a *.osm.org staging server for the iD app for now at least?
    [12:13pm] alexbarth: and if there are issues w/ cross domain requests we should iron those out, no?
    [12:13pm] RichardF: no need for our development purposes, no. I think it's good to have one running so that the curious can see what it does without having to download the code - "live demo" stuff, basically. but I've got that setup at geowiki.com and am happy to keep doing it
    [12:13pm] jfire: CORS support is in progress BTW: https://github.com/openstreetmap/openstreetmap-website/pull/138
    [12:13pm] alexbarth: RichardF: live demo on geowiki.com sounds good to me - tmcw?
    [12:14pm] tmcw: yep
    [12:14pm] RichardF: excellent.
    [12:14pm] alexbarth: cool
    [12:15pm] RichardF: hokay. shall we move on to the portable/Dojo divide?
    [12:15pm] tmcw: yes, let's go for it..
    [12:16pm] tmcw: okay, so as far as I've been seeing it, there's not a lot of demand for dojo outside of the gfx code
    [12:17pm] tmcw: and, given the loading system & it's relatively arcane way of wrapping & rereporting errors, it's trying to be an all-or-nothing system
    [12:17pm] RichardF: I think the three main selling points of Dojo are, yep, the gfx; the UI widgets; and the code structure
    [12:17pm] tmcw: so, I think that renderer/* should be dojo, everything else less so
    [12:18pm] RichardF: certainly the drawing API works nicely. the widgets seem good but then I'm used to Flex and everything is a breath of fresh air after that clusterfuck... code structure, well, it makes sense to me coming from an AS3 background, but not so sure if it does to others
    [12:18pm] tmcw: Yeah, it's... er
    [12:18pm] • RichardF laughs
    [12:19pm] tmcw: Let's just say it doesn't feel very "native javascript"
    [12:19pm] RichardF: sure, I can see that. it's Java/AS3-like.
    [12:19pm] tmcw: It has that feeling of corporate Java inheritance that feels familiar to when I used to 'hack' on 'openlayers'
    [12:20pm] RichardF: I do think there's a lot of merit in keeping the code pretty rigidly organised. if we can do that without the corporate feel, that's good. but editor code really can end up growing like topsy.
    [12:20pm] tmcw: Definitely, there's a lot of need for structure.
    [12:21pm] alexbarth: tmcw: RichardF: what are the specific portions where we'll need to decide Dojo or not for Alpha 1? Or are we at a point where we'd like to reconsider Dojo on a more fundamental level?
    [12:21pm] tmcw: As far as I can see, I'm fine with keeping dojo for the graphics level, dropping it for everything else.
    [12:22pm] tmcw: in the coordinate-refactor branch, for instance, this is basically the case (except it still uses the module loading system & inheritance)
    [12:22pm] tmcw: I've got a promising demo of the model architecture bolted to d3 instead of the dojo graphics layer, but that's definitely a post-alpha-1 thing to even think about
    [12:22pm] RichardF: the main outstanding thing I think we'll need to port to 'portable' JS is the actions - i.e. the "do stuff to the data model" code
    [12:22pm] tmcw: I've got a promising demo of the model architecture bolted to d3 instead of the dojo graphics layer, but that's definitely a post-alpha-1 thing to even think about
    [12:22pm] RichardF: that's hugely portable stuff that makes sense for any JS-based editor
    [12:23pm] jfire: yes, data model should be fairly vanilla JS
    [12:23pm] alexbarth: RichardF: i see ..
    [12:23pm] RichardF: the ControllerStates (i.e. what "mode" you're currently in) are currently Dojo and in theory they benefit quite a lot from inheritance
    [12:23pm] jfire: I support using an events lib though
    [12:23pm] RichardF: they're more specifically iD-related than generic-editor-related so there's probably not such a pressing need to move them
    [12:23pm] tmcw: RichardF: I can look into that later on, I think it's doable minus inheritance
    [12:24pm] alexbarth: tmcw: can you specify 'keeping dojo for the graphics level' better? i'm hearing 'everything graphical user interface' when you say that
    [12:24pm] tmcw: oh, no
    [12:24pm] tmcw: only map rendering
    [12:25pm] jfire: have we decided if we're going to support multiple backends?
    [12:25pm] RichardF: jfire: in terms of map rendering?
    [12:25pm] tmcw: I don't think we need GUI widgets that much if we have design bandwidth - samanbb and our crew know how to do things from scratch pretty well
    [12:25pm] jfire: I've lost more blood sweat and tears to VML debugging than any other IE compatibility issue
    [12:25pm] jfire: RichardF: yes
    [12:26pm] tmcw: jfire: heh vml is the number one reason why mapbox has never ever supported vectors in browser
    [12:26pm] RichardF: jfire: in theory Dojo does that for you so, if as tmcw suggests, we keep Dojo for the renderer then it shouldn't need to be an issue. but presumably VML's going away anyway?
    [12:26pm] jfire: IE 9 supports SVG to some degree
    [12:26pm] RichardF: yep, and I don't think we need to support IE<9
    [12:27pm] TomH: that means no XP support
    [12:27pm] tmcw: if (ie < 9) { potlatch2(); }
    [12:27pm] RichardF: tmcw: exactly that
    [12:28pm] RichardF: I'm happy to be persuaded if there's a case that the number of people we'll lose because of that exceeds the heartache of coding for it 
    [12:28pm] alexbarth: lol
    [12:28pm] tmcw: I'd much prefer to go single-backend; it's very hard to optimize code when it has multiple modes of rendering
    [12:29pm] jfire: sounds like we want to do SVG only then
    [12:30pm] RichardF: optimise for SVG, aim to retain support for canvas?
    [12:31pm] ris: oh here we go 
    [12:31pm] tmcw: I guess? Kind of unclear which platforms would use canvas instead
    [12:32pm] RichardF: I guess the thing I'm most concerned about is iOS performance... I've seen SVG issues there in the past, though maybe they've been resolved since (I'm still on iOS 4.3.5)
    [12:32pm] • ris must remember to go and make some noise in mozilla irc channels about wtf is going on with svg
    [12:32pm] DennisL: RichardF, performance or correctness issues?
    [12:33pm] TomH: iOS 6 has some nasty SVG issues apparently due to them basing it on a buggy webkit snapshot
    [12:33pm] RichardF: DennisL: mostly performance IIRC
    [12:33pm] TomH: doubtless that will get fixed in dur course though
    [12:33pm] alexbarth: tmcw: RichardF: i take it Dojo right now supports SVG with a VML fallback. could we use the Dojo map graphics stack for Alpha 1 and just punt on the issue for after Alpha 1? I. e. after Alpha 1 keep running on Dojo or gut it and replace it with a native SVG stack?
    [12:33pm] tmcw: Yeah... unclear whether SVG bugs on iOS will really be worse than the propped-up-scenegraph-bugs of Canvas and interaction
    [12:33pm] RichardF: alexbarth: yep, I'm up for that
    [12:34pm] alexbarth: (or of course SVG with an open door for canvas if that makes sense)
    [12:34pm] tmcw: alexbarth: yep
    [12:34pm] RichardF: the renderer is the most complete bit of iD right now, so it makes sense to spend time on the other stuff
    [12:34pm] alexbarth: cool, so we'll run with map rendering by dojo for now and worry about it again when it becomes an issue
    [12:35pm] RichardF: so to wrap up this point, we're saying that the renderer stays Dojo, and tmcw is going to have a look at doing the ControllerStates without the Dojo inheritance model - is that right?
    [12:35pm] tmcw: Yep
    [12:35pm] alexbarth: and...
    [12:35pm] alexbarth: we agree that actions still need to be made dojo independent?
    [12:35pm] tmcw: Yep
    [12:35pm] alexbarth: cool
    [12:35pm] RichardF: actions, definitely
    [12:36pm] • alexbarth updates http://meetingwords.com/Z4B2oeVdTI accordingly
    [12:36pm] tmcw: Can I also tack on what to do about development process right now 
    [12:36pm] urban_mackerski left the chat room. (Ping timeout: 480 seconds)
    [12:36pm] alexbarth: sounds good to me
    [12:36pm] RichardF: go for it!
    [12:36pm] tmcw: My pulls keep becoming megaapulls https://github.com/systemed/iD/pull/24
    [12:37pm] RichardF: that's fairly monstrous 
    [12:37pm] jj0hns0n left the chat room. (Quit: jj0hns0n)
    [12:38pm] tmcw: so, for instance that one is still unfinished because it really is just a whole lot of refactoring
    [12:38pm] brianpWins left the chat room. (Quit: brianpWins)
    [12:38pm] Firefishy left the chat room. (Remote host closed the connection)
    [12:38pm] tmcw: So, anyway, not a ton to say about that - the chunks will likely get smaller, but right now any commit to iD would get clobbered
    [12:38pm] RichardF: if it helps, right now I'm not at all afraid of pulling stuff into master - no-one's expecting it to be a functional editor that they rely on
    [12:39pm] RichardF: I'd tend to suggest using branches for experimental stuff where you're not sure whether it'll work, but anything else can go straight against master. but that might not work with others' git-fu
    [12:39pm] alexbarth: k
    [12:40pm] tmcw: Aight
    [12:40pm] alexbarth: now, lastly, priorities (first actions) and backlog?
    [12:40pm] alexbarth: https://github.com/systemed/iD/wiki/Alpha-1 <
    [12:40pm] RichardF: (and yes, do ping me if you think there's something that needs to be merged sooner rather than later)
    [12:41pm] RichardF: on this, is it worth me taking 15 seconds to explain very roughly how I see the UI for this (esp. with the experience of P2)?
    [12:42pm] tmcw: Cool, yeah so next day/few days looking at just finishing the coordinate-refactor branch, then working on getting no-dojo actions done & tested
    [12:42pm] alexbarth: RichardF: shoot
    [12:42pm] RichardF: ok
    [12:42pm] kimaidou left the chat room. (Quit: kimaidou)
    [12:43pm] RichardF: fundamentally the biggest problem with P1/2 has always been "um... what now?". you _can_ do everything, but for the newcomer, it's not clear how to.
    [12:43pm] RichardF: so my overall vision for iD is to ratchet up the UI-prompted modality, rather than relying on knowing when you need to hold shift and so on.
    [12:43pm] tmcw_ joined the chat room.
    [12:44pm] RichardF: i.e. via the modes at the top left of the screen, and contextual stuff when you click on something.
    [12:44pm] RichardF: what I would _like_ to do is retain the P2 stuff (though not slavishly) as shortcuts... so you can still (say) shift-click to add a point in a way, but it's not the prime or sole way of doing it.
    [12:45pm] RichardF: same principle as you can press command-P to print a document, but there's a more obvious way of doing it if you don't know that. 
    [12:45pm] RichardF: does that make some sort of sense?
    [12:46pm] alexbarth: absolutely
    [12:46pm] alexbarth: right now the first word i read on potlatch is 'save' where on id it's 'add point' - i guess this illustrates the point no
    [12:46pm] alexbarth: ?
    [12:46pm] RichardF: yes, exactly.
    [12:47pm] alexbarth: so, i wonder when we need to start nailing those decisions…
    [12:48pm] • alexbarth looking at tmcw and RichardF
    [12:48pm] RichardF: the actions are pretty much going to be common to anything, so not everything is entirely dependent on design work.
    [12:48pm] tmcw: I think we've got a while before those decisions need to be finalized
    [12:49pm] RichardF: (sorry, that should be Actions with a cap-A as in action code in iD, not actions of the meeting)
    [12:49pm] alexbarth: understood
    [12:50pm] RichardF: (don't forget, incidentally, that on the design side, all the Mapzen icons are now BSD-licensed and reusable)
    [12:51pm] alexbarth: i guess it would help to flesh out the UI paradigms here a little more comprehensively, i. e. wire them out with some notes on it. I know RichardF you have thoughts here, I know tmcw has thought about this and i know that samanbb is eager on pushing on UI work
    [12:52pm] RichardF: yep, I'm good with that
    [12:52pm] alexbarth: RichardF: looking forward to your thoughts here. maybe you'll just open a ticket on the github issue queue sharing your thoughts and we'll take it from there?
    [12:53pm] RichardF: no problem - will do that.
    [12:53pm] ppawel: zere, hi matt, do you have a minute ? I have started working on a plugin for osmosis that populates a database with changes. here is the schema (inspired by owl obviously) - https://github.com/ppawel/osmosis/blob/changedb-plugin/package/script/changedb_schema.sql
    [12:53pm] alexbarth: cool
    [12:54pm] alexbarth: so, my personal next action is to actually read the code of iD, haven't gotten around to that yet.
    [12:54pm] jfire: mine too
    [12:54pm] jaakkoh left the chat room. (Ping timeout: 480 seconds)
    [12:54pm] RichardF: so, I guess, the conclusion is that there's enough to be getting on with?
    [12:54pm] RichardF: the README explains, very very briefly, how it fits together
    [12:55pm] alexbarth: any thoughts on documntation?
    [12:55pm] alexbarth: https://github.com/systemed/iD/wiki/Alpha-1
    [12:55pm] alexbarth: RichardF: in short, yes
    [12:55pm] RichardF: user-facing or developer documentation? (or both?)
    [12:56pm] alexbarth: RichardF: more user facing. what should our goals be for Alpha 1?
    [12:57pm] RichardF: well, it's a bit of a truism to say that "no-one reads documentation"... but that's certainly been the case for P2 (which is probably just as well, as it's not very good)
    [12:57pm] RichardF: so I'm keen to have as much of it as contextual help as possible, and fewer long screeds
    [12:57pm] alexbarth: RichardF: so a short one-pager of 'here's the new iD, here's how to get started' could be just fine?
    [12:57pm] RichardF: definitely. the docs/walkthroughs are probably the thing that GMM does best
    [12:58pm] alexbarth: cool, we should make that 1-pager intro part of the alpha 1 deliverable then… saman and i could work on this
    [12:58pm] RichardF: go for it.
    [12:58pm] dieterdreist joined the chat room.
    [12:59pm] EdLoach: RichardF: These icons? http://gitorious.org/mapzen-port/mapzen-port/trees/master/src/assets/nodes ?
    [12:59pm] alexbarth: now, lastly… i wanted to bring up https://github.com/systemed/iD/issues/17 <
    [12:59pm] EdLoach: (I note they have a nightclub.png, harking back to earlier comment)
    [12:59pm] alexbarth: tmcw: RichardF: jfire ^^
    [12:59pm] RichardF: EdLoach: yep, and http://gitorious.org/mapzen-port/mapzen-port/trees/master/src/assets/presets
    [1:00pm] RichardF: alexbarth: ok, this is a biggy 
    [1:01pm] tmcw: haha oh man, punt on translation
    [1:01pm] alexbarth: so if we had translation working in alpha 1 it would be really sexy to roll out bilingual. from an actual translation perspective this would be easy
    [1:01pm] RichardF: translating the UI itself is not a hugely hard problem. I have a preference for keeping the English strings in code, partly because I think it makes it easier for people to dive in and hack, partly because language=design and so there needs to be a definitive "this is what we want it to be".
    [1:01pm] jfire: the rails port uses https://github.com/fnando/i18n-js, which I think can be used independently of rails
    [1:01pm] RichardF: the hard bit is translating the presets.
    [1:01pm] RichardF: because you basically get into the tension between "this is what we call a 'primary road' in the US" and "this is what 'primary road' means in the US"
    [1:02pm] RichardF: now we absolutely _should_ be giving people unambiguous "click this option for an Interstate" UI... but good luck to the person who wants to face down talk-us on that one 
    [1:02pm] alexbarth: RichardF: hmm, so tranlation needs to support a high degree of localization?
    [1:02pm] RichardF: yeah. there are two issues - language and national context. unfortunately they're not always the same.
    [1:03pm] RichardF: think about it too much and you start having to provide Welsh highway tagging norms in Thai or something...
    [1:03pm] skorasaurus left the chat room. (Quit: left. )
    [1:03pm] samanbb left the chat room. (Quit: Leaving.)
    [1:03pm] RichardF: (but, hey, we iterate from "the simplest thing that works")
    [1:03pm] jfire: yeah, I think we're going to need different approaches for how we translate simple UI strings versus what we do for presets
    [1:03pm] alexbarth: RichardF: but given a way of translating strings, managing multiple localization buckets is trivial (en-us, es, es-ar, es-cl, etc..)
    [1:04pm] • alexbarth likes iterating from the simplest thing that works
    [1:04pm] alexbarth: so, the first issue with translations is we need research into existing options?
    [1:04pm] RichardF: alexbarth: that might be a good start - I suspect it could get complex in due course, but let's not worry about that now
    [1:05pm] RichardF: the OSM standard mechanism is that we use translatewiki
    [1:05pm] RichardF: but I'm definitely not an expert on that - the P2 code for that was done by Andy and I tend to run away any time P2 translations are mentioned
    [1:05pm] alexbarth: RichardF: which fixes the translate content problem but doesn't provide any code-level l10n or i18n solutions, right?
    [1:05pm] alexbarth: LOL
    [1:05pm] apmon: RichardF: Can you not "just" load a per language/country presets template and keep that completely separate from the i18n of the UI?
    [1:05pm] jfire: how are we going to provide preset data in general? are they bundled with the iD source or downloaded separately?
    [1:06pm] RichardF: alexbarth: AIUI yes
    [1:06pm] jfire: apmon: +1
    [1:06pm] tmcw: jfire: for now they're JSON configs bundled in the source
    [1:06pm] tmcw: https://github.com/tmcw/iD/blob/coordinate-refactor/presets/way.json
    [1:07pm] jj0hns0n joined the chat room.
    [1:07pm] EdLoach: So something like map_features_usa.xml map_features.xml (as default) map_features_gb.xml and others?
    [1:07pm] apmon: Presumably that could be done in potlatch2 as well?
    [1:07pm] alexbarth: alright. here's what i'm hearing: we don't have an approach for translations yet, whatever this approach is, if it does not capture nicely our needs for presets, we can always use per-language presets.
    [1:08pm] jfire: ideally presets can be reused across editors, like the core data model code
    [1:08pm] christoffer left the chat room. (Quit: christoffer)
    [1:08pm] RichardF: apmon: yes, I think so, but you have to manage expectations around that very carefully - because people will naturally translate "motorway" as "autobahn" or "autoroute" or "interstate" even if they're not quite the same
    [1:08pm] RichardF: it could, definitely
    [1:08pm] RichardF: yep.
    [1:08pm] alexbarth: is preset formats a post alpha 1 priority?
    [1:09pm] RichardF: getting presets maintainable by non-coders is, I think, crucial to keeping the project viable. you really don't want coding resources wasted on adding the latest fad from the wiki and/or letting down the tag's proponents gently. we've struggled with that with P2
    [1:09pm] alexbarth: gotcha, cool
    [1:09pm] apmon: The combination of language and country should probably mean that using "autobahn" and "interstate" shouldn't be too much of a problem?
    [1:09pm] RichardF: hence why I'm keen to use something more human-readable in iD than the XML behemoth that P2 uses
    [1:10pm] alexbarth: makes a lot of sense
    [1:10pm] alexbarth: i'll put translation options research on my plate
    [1:10pm] ris: RichardF: am i right in thinking flash can do vector content with different blend modes "no problem"?
    [1:10pm] RichardF: ris: probably, but I've never really looked into blending
    [1:11pm] alexbarth: these are the minutes i have of our weekly checkin meeting #1 http://meetingwords.com/Z4B2oeVdTI <
    [1:11pm] ris: RichardF: if so, i take back my "html5 can do everything you need"
    [1:11pm] ris: (though clearly in this case you didnt need that feature)
    [1:11pm] alexbarth: anything that should be added / modified, please go ahead and add / modifiy?
    [1:11pm] apmon: As long as there is an automated checker to verify that the presets file is valid, I am not sure the current features.xml of P2 is too much for non coders
    [1:11pm] alexbarth: (no question mark)
    [1:11pm] apmon: Imho, it is reasonably intuitive
    [1:12pm] RichardF: alexbarth: excellent, thank you. would be good to have the log somewhere too, if possible
    [1:12pm] • ris shall stop interrupting
    [1:12pm] RichardF: apmon: I've had several people say the opposite, sadly
    [1:12pm] alexbarth: RichardF: hmm, is it ok and all good with irc ettiquette to just copy paste that log out of the osm-dev channel?
    [1:12pm] RichardF: yeah, that's fine - I think someone logs #osm anyway
    [1:12pm] alexbarth: cool
    [1:12pm] alexbarth: i'lld o that then and link it in
    [1:12pm] apmon: If P2 has a way to load different sets of presets, I am pretty sure, there will be a set of country specific presets fairly soon
    [1:13pm] RichardF: we'll probably end up being quoted in a TPM article 
    [1:13pm] brianpWins joined the chat room.
    [1:13pm] • alexbarth facepalms
    [1:13pm] RichardF: apmon: remind me of that... I can start to look at it at some point
    [1:13pm] RichardF: apologies in advance that I'm going to have fairly limited bandwidth for the next fortnight - work pressures this week (though I should hopefully still have some free time for this) and then holiday the week after
    [1:13pm] alexbarth: we should find out a time for the next meeting. RichardF as far as i remember, you're not availaible next monday at 5pm utc?
    [1:13pm] RichardF: indeed
    [1:14pm] alexbarth: RichardF: what times do you suggest?
    [1:14pm] RichardF: hm, I'd suggest you carry on without me for next week - I'm pretty much out of contact that week
    [1:15pm] RichardF: http://osm.org/go/euY_tLS--?layers=C <--- hills and bike routes \o/
    [1:15pm] RichardF: (and, so I'm told, more pubs per head of population than anywhere else in Britain... not that that was germane to my choice of it for a holiday)
    [1:16pm] RichardF: but do mail me as/when relevant and I'll try and pick up mail during the week, 3G permitting
    [1:17pm] alexbarth: RichardF: sweet bike plans
    [1:17pm] jfire: RichardF: Lovely area. I spent a wet night camped here http://osm.org/go/euZpVmbg--?layers=C
    [1:17pm] alexbarth: RichardF: sounds good
    [1:17pm] RichardF: jfire: oh, wow, near the source of the Severn. big haul up that hill!
    [1:17pm] alexbarth: everyone else fine with Monday 29 5PM UTC for next irc check in?