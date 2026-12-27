[The Ethan Show Remastered.html](https://github.com/user-attachments/files/36887493/The.Ethan.Show.Remastered.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Ethan Show</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: #130812;
      background-image: radial-gradient(circle at top, #280f22 0%, #130812 65%);
      color: #fdf2f8;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 32px 16px;
    }

    .container {
      width: 100%;
      max-width: 980px;
    }

    header {
      text-align: center;
      margin-bottom: 28px;
    }

    header h1 {
      font-size: 2.5rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      background: linear-gradient(90deg, #fb7185, #c026d3);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    header p {
      color: #c9a7c2;
      margin-top: 6px;
      font-size: 0.95rem;
    }

    .player-card {
      background-color: #1f0e1c;
      border: 1px solid #3f1d38;
      border-radius: 14px;
      overflow: hidden;
      box-shadow: 0 20px 45px rgba(8, 2, 7, 0.65);
      margin-bottom: 28px;
    }

    .video-wrapper {
      position: relative;
      background-color: #090308;
      width: 100%;
      aspect-ratio: 16 / 9;
    }

    #videoPlayer {
      width: 100%;
      height: 100%;
      display: block;
      outline: none;
    }

    video::cue {
      background-color: rgba(19, 8, 18, 0.85);
      color: #fff1f2;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      font-size: 1rem;
      line-height: 1.4;
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.85);
    }

    .now-playing {
      padding: 18px 22px;
      border-top: 1px solid #3f1d38;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 14px;
    }

    .now-playing-label {
      font-size: 0.75rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: #f43f5e;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .now-playing-title {
      font-size: 1.35rem;
      font-weight: 700;
      color: #fff1f2;
    }

    .captions-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background-color: #2b1427;
      border: 1px solid #5e2d53;
      color: #e4c6de;
      font-size: 0.88rem;
      font-weight: 600;
      padding: 8px 14px;
      border-radius: 999px;
      cursor: pointer;
      transition: background-color 0.15s ease, border-color 0.15s ease, color 0.15s ease, transform 0.12s ease;
    }

    .captions-btn:hover {
      background-color: #381a32;
      border-color: #8b427a;
      transform: translateY(-1px);
    }

    .captions-btn.active {
      background-color: rgba(225, 29, 116, 0.18);
      border-color: #e11d74;
      color: #fff1f2;
    }

    .cc-badge {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 0.7rem;
      font-weight: 800;
      letter-spacing: 0.04em;
      padding: 2px 6px;
      border-radius: 5px;
      background-color: #4c2243;
      color: #e4c6de;
      transition: background-color 0.15s ease, color 0.15s ease;
    }

    .captions-btn.active .cc-badge {
      background-color: #e11d74;
      color: #ffffff;
    }

    .episodes-heading {
      font-size: 1.1rem;
      font-weight: 700;
      margin-bottom: 14px;
      color: #e4c6de;
    }

    .episode-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(min(100%, 340px), 1fr));
      gap: 16px;
    }

    .episode-btn {
      background-color: #1f0e1c;
      border: 1px solid #3f1d38;
      border-radius: 12px;
      overflow: hidden;
      text-align: left;
      color: #fdf2f8;
      cursor: pointer;
      transition: transform 0.15s ease, border-color 0.15s ease, background-color 0.15s ease;
      display: flex;
      flex-direction: column;
      padding: 0;
    }

    .episode-btn:hover {
      background-color: #2b1427;
      border-color: #6b305c;
      transform: translateY(-3px);
    }

    .episode-btn.active {
      background-color: #30152b;
      border-color: #e11d74;
      box-shadow: 0 0 0 1px rgba(225, 29, 116, 0.35);
    }

    .thumb-box {
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 9;
      background-color: #0d050c;
      overflow: hidden;
    }

    .thumb-video {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      pointer-events: none;
      transition: transform 0.25s ease;
    }

    .episode-btn:hover .thumb-video {
      transform: scale(1.03);
    }

    .play-pill {
      position: absolute;
      bottom: 10px;
      right: 10px;
      background: rgba(19, 8, 18, 0.85);
      border: 1px solid rgba(251, 113, 133, 0.25);
      color: #fdf2f8;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 4px 10px;
      border-radius: 999px;
      backdrop-filter: blur(4px);
    }

    .episode-btn.active .play-pill {
      background: #e11d74;
      color: #ffffff;
      border-color: #e11d74;
    }

    .episode-info {
      padding: 14px 16px 16px;
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    .episode-number {
      font-size: 0.76rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: #fb7185;
    }

    .episode-name {
      font-size: 1.02rem;
      font-weight: 600;
      line-height: 1.35;
    }

    footer {
      margin-top: 40px;
      color: #936b8b;
      font-size: 0.85rem;
      text-align: center;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>The Ethan Show</h1>
      <p>All 4 Episodes • Stream Online</p>
    </header>

    <main>
      <div class="player-card">
        <div class="video-wrapper" oncontextmenu="return false;">
          <video
            id="videoPlayer"
            controls
            playsinline
            preload="metadata"
            controlsList="nodownload noplaybackrate"
            disablePictureInPicture
            oncontextmenu="return false;"
          ></video>
        </div>

        <div class="now-playing">
          <div>
            <div class="now-playing-label" id="currentEpNumber">Episode 1</div>
            <div class="now-playing-title" id="currentEpTitle">Cheesy Cheesers Origin</div>
          </div>

          <button type="button" id="captionsToggle" class="captions-btn active" aria-pressed="true">
            <span class="cc-badge">CC</span>
            <span id="captionsStatus">Captions: On</span>
          </button>
        </div>
      </div>

      <h2 class="episodes-heading">Episodes</h2>
      <div class="episode-list" id="episodeList"></div>
    </main>

    <footer>
      &copy; The Ethan Show
    </footer>
  </div>

  <script>
    const episodes = [
      {
        number: "Episode 1",
        title: "Cheesy Cheesers Origin",
        src: "https://github.com/steammnice42-coder/SixChat/releases/download/ethanshow/Episode1TheEthanShowEdited.mp4",
        vtt: `WEBVTT

cue-1
00:00:00.280 --> 00:00:01.920
Okay, I'm shining my flashlight

cue-2
00:00:04.200 --> 00:00:05.360
in hopes to see him.

cue-3
00:00:07.340 --> 00:00:07.920
Where is he?

cue-4
00:00:10.520 --> 00:00:14.040
Oh, he's, he's just said he's going out.
Okay. Okay, okay, okay. I've gotta check.

cue-5
00:00:14.040 --> 00:00:14.040
Ow.

cue-6
00:00:14.040 --> 00:00:23.780
[laughs]

cue-7
00:00:23.780 --> 00:00:24.220
Okay.

cue-8
00:00:24.860 --> 00:00:25.100
Wait.

cue-9
00:00:36.240 --> 00:00:37.880
It's so cold. Ryder, Ryder.

cue-10
00:00:38.800 --> 00:00:39.340
Where, where'd he go?

cue-11
00:00:39.960 --> 00:00:46.780
Where'd he go? [laughs] Okay, wait, wait.

cue-12
00:00:48.516 --> 00:00:49.156
I'm in a rush

cue-13
00:00:49.800 --> 00:00:51.880
-Go, go to the front. Go to the front.
-I can not hear you.

cue-14
00:00:52.600 --> 00:00:53.560
I said go to the front.

cue-15
00:00:56.420 --> 00:00:56.780
He's going.

cue-16
00:01:03.300 --> 00:01:03.540
Okay.

cue-17
00:01:05.720 --> 00:01:07.160
I need to close that one. Shit, I forgot.

cue-18
00:01:07.900 --> 00:01:08.360
Oh, shit.

cue-19
00:01:16.460 --> 00:01:18.800
That was so fucking loud. I'm not...
That's so...

cue-20
00:01:21.360 --> 00:01:21.600
Okay.

cue-21
00:01:24.220 --> 00:01:26.960
Wait, wait, wait. I need to open the other
one. Okay, I need to open the other one.

cue-22
00:01:26.960 --> 00:01:29.180
Wait, just give me a second. Give me a
second. Oh, that's so...

cue-23
00:01:29.180 --> 00:01:35.880
[window opening] Boy, go

cue-24
00:01:35.880 --> 00:01:39.500
away. [cat meowing] Go away.

cue-25
00:01:41.180 --> 00:01:41.380
Just...

cue-26
00:01:42.680 --> 00:01:42.780
No.

cue-27
00:01:44.420 --> 00:01:44.660
Go.

cue-28
00:01:46.860 --> 00:01:48.260
This fucking cat, bro.

cue-29
00:01:49.780 --> 00:01:49.880
Okay.

cue-30
00:01:52.240 --> 00:01:53.380
All right, that's it. I, I have to...

cue-31
00:02:00.040 --> 00:02:00.420
Shit.

cue-32
00:02:01.500 --> 00:02:01.960
I'm doing it.

cue-33
00:02:08.660 --> 00:02:09.320
Oh, fuck.

cue-34
00:02:16.420 --> 00:02:18.440
It's locked. It's, it's locked. It's
locked.

cue-35
00:02:21.940 --> 00:02:22.320
Okay.

cue-36
00:02:25.100 --> 00:02:25.340
Ryder.

cue-37
00:02:26.800 --> 00:02:27.040
Ryder?

cue-38
00:02:27.720 --> 00:02:28.900
I think I need to go back.

cue-39
00:02:31.280 --> 00:02:32.560
Fuck it, I'm running to his front porch.

cue-40
00:02:33.760 --> 00:02:35.780
I'm running to his front, front porch and
putting the bottle on there.

cue-41
00:02:42.940 --> 00:02:44.960
Oh my God. What am I doing? What am I
doing? I've never done something like this

cue-42
00:02:44.960 --> 00:02:45.220
before.

cue-43
00:02:53.080 --> 00:02:53.661
I need to go back. I need to go back.

cue-44
00:02:55.520 --> 00:02:56.060
I need to go back.

cue-45
00:02:56.720 --> 00:02:56.941
I need

cue-46
00:02:57.900 --> 00:02:59.520
to go back. I hope, the cats haven't
gotten

cue-47
00:03:26.900 --> 00:03:28.800
out. Oh my God. Okay. Oh my God. Okay. I
did it.

cue-48
00:03:29.660 --> 00:03:29.760
Oh.`
      },
      {
        number: "Episode 2",
        title: "Tom Pearl's Snickers Start to Stink",
        src: "https://github.com/steammnice42-coder/SixChat/releases/download/ethanshow/Episode2TheEthanShowEdited.mp4",
        vtt: `WEBVTT

cue-1
00:00:00.780 --> 00:00:02.760
Oh, what the... Where'd you... Where'd
that thing come from?

cue-2
00:00:02.760 --> 00:00:05.360
-I don't know.
-[laughs] What do you mean you don't know?

cue-3
00:00:06.460 --> 00:00:08.260
Dude, my pool looks like still water.

cue-4
00:00:09.320 --> 00:00:12.240
-You see it? It's like-
-My pen... I, I threw my pencil in there.

cue-5
00:00:13.500 --> 00:00:15.340
You know, I wanna go in the forest and
record it.

cue-6
00:00:16.260 --> 00:00:18.620
-Hello, my bro.
-Dude, I'm gonna like-

cue-7
00:00:18.860 --> 00:00:20.600
-Allakabarka, Allakabarka.
-Shut the fuck...

cue-8
00:00:21.360 --> 00:00:24.700
-Ew, there's the bottle.
-I actually bouta smack your ass. [laughs]

cue-9
00:00:24.720 --> 00:00:25.780
Oh, my God. It's on me.

cue-10
00:00:26.480 --> 00:00:28.320
Oh, God. It's all over my face. Oh, what
the fuck?

cue-11
00:00:28.500 --> 00:00:30.200
-Oh.
-[laughs]

cue-12
00:00:30.200 --> 00:00:33.120
-Ew.
-[laughs] Oh my God. Stop, you're scaring

cue-13
00:00:33.120 --> 00:00:35.040
-me.
-It got in my eye. It got in my flipping

cue-14
00:00:35.040 --> 00:00:37.980
eye. It got in my eye. I can't see shit. I
can't see shit Owen.

cue-15
00:00:38.040 --> 00:00:42.140
[laughs] Oh my God. This is like crumbling
as I walk.

cue-16
00:00:43.560 --> 00:00:44.520
It's literally crumbling.

cue-17
00:00:46.180 --> 00:00:48.340
I think it got in my eye Owen, and I'm
scared.

cue-18
00:00:48.380 --> 00:00:50.200
-Yeah, I heard you the first time, bro.
-It got in my eye.

cue-19
00:00:51.780 --> 00:00:54.020
-[laughs]
-If i die, this is gonna be like lost

cue-20
00:00:54.020 --> 00:00:55.340
-footage.
-Oh, this is.

cue-21
00:00:56.820 --> 00:00:57.820
There's like the boogeyman.

cue-22
00:00:58.740 --> 00:00:59.000
The boo-

cue-23
00:01:01.940 --> 00:01:02.780
-Owen...
-Dude, I'm scared.

cue-24
00:01:02.780 --> 00:01:02.820
I'm scared.

cue-25
00:01:03.500 --> 00:01:07.240
The fuck? I heard that too. No, fuck this.
Fuck this.

cue-26
00:01:07.480 --> 00:01:09.700
-Do you hear the-
-Move. [laughs] I hate you fucking-

cue-27
00:01:09.700 --> 00:01:11.600
Do you hear the monsters? I can't see
shit.

cue-28
00:01:11.600 --> 00:01:17.000
[laughs] Oh my God. Where's the fucking
exit? I'm gonna trip and fall.

cue-29
00:01:18.920 --> 00:01:21.420
-I'm j- I'm... [laughs]
-Oh my God, you're gonna stink all my...

cue-30
00:01:22.040 --> 00:01:25.240
[laughs] Oh my God. I'm gonna break my
foot. [laughs]

cue-31
00:01:26.740 --> 00:01:27.120
Okay.

cue-32
00:01:30.260 --> 00:01:32.140
-trying leaving me to die.
-Dude, my flashlight's

cue-33
00:01:33.380 --> 00:01:34.760
-breaking.
-Oh my God.

cue-34
00:01:36.840 --> 00:01:38.760
-Oh, Jesus.
-What was that? I heard that.

cue-35
00:01:38.760 --> 00:01:41.520
Dude, we both heard that. It sounded like
a twig snap.

cue-36
00:01:42.100 --> 00:01:44.500
-I did too.
-Oh my God. I think the recording might

cue-37
00:01:44.500 --> 00:01:47.400
-have even heard that.
-[laughs] I... Dude.

cue-38
00:01:49.600 --> 00:01:50.160
-I'm scared.
-What the hell?

cue-39
00:01:51.220 --> 00:01:51.400
What?

cue-40
00:01:52.600 --> 00:01:54.840
-What is going on in my house?
-[laughs] What?

cue-41
00:01:57.140 --> 00:02:01.160
I genuinely don't know what he said Like,
on my top window.

cue-42
00:02:02.920 --> 00:02:05.180
-Why is it so bright in there?
-[laughs] I don't know.

cue-43
00:02:05.580 --> 00:02:07.060
-It's never like-
-Isn't it usually like that?

cue-44
00:02:08.080 --> 00:02:10.400
No, there's like stuff moving in there.
What the heck?

cue-45
00:02:11.460 --> 00:02:12.160
What could that be?

cue-46
00:02:13.060 --> 00:02:14.180
-Oh, I don't know.
-Wait.

cue-47
00:02:15.060 --> 00:02:17.400
-You know, I don't know. Because I-
-You wanna go back in the forest?

cue-48
00:02:17.600 --> 00:02:19.920
-Nope. Nope.
-[laughs] Shit.

cue-49
00:02:19.920 --> 00:02:21.860
-I'm not.
-I'm Mulligan Miners.

cue-50
00:02:22.700 --> 00:02:24.780
-Oh, shit. [laughs]
-Get a close view of it.

cue-51
00:02:25.240 --> 00:02:28.580
-We got the close view of the Tom Pearls.
-Ew. What is it?

cue-52
00:02:28.580 --> 00:02:32.820
Oh my God, bro. [laughs] Is that a bug
moving? Like, what the fuck is that?

cue-53
00:02:33.260 --> 00:02:35.460
-Ew, what is it?
-Ew, it looks like a spider.

cue-54
00:02:36.160 --> 00:02:37.800
You can see this... You can see the
cheese.

cue-55
00:02:38.740 --> 00:02:41.000
-Ew. [laughs]
-Someone might be in the kitchen.

cue-56
00:02:43.160 --> 00:02:43.361
I, I, I can't tell

cue-57
00:02:44.360 --> 00:02:46.180
if that's my sister or my dad

cue-58
00:02:47.960 --> 00:02:50.580
-?????????????????????????????/
-[laughs] It is.

cue-59
00:02:51.400 --> 00:02:53.800
Well, if you dump that out in the pool,
we're all done.

cue-60
00:02:54.840 --> 00:02:56.340
Like, it's gonna mix up... What are you...

cue-61
00:02:56.800 --> 00:03:00.640
-I don't know, bro. I think... You know.
-Is that my sister? Hold on, let me see.

cue-62
00:03:00.680 --> 00:03:02.540
-Ew.
-I need to, like, roll up my sleeve so it

cue-63
00:03:02.540 --> 00:03:06.260
doesn't hurt. Here, hold this flashlight
for a second. [coughs]

cue-64
00:03:08.060 --> 00:03:08.600
-It's so annoying.
-Oh my...

cue-65
00:03:10.880 --> 00:03:12.560
-Wait, bro.
-[laughs] Wait.

cue-66
00:03:13.260 --> 00:03:17.100
Dude, I can't see shit. Give me...
[laughs] Okay.

cue-67
00:03:17.780 --> 00:03:18.700
Hey, come back.

cue-68
00:03:19.680 --> 00:03:20.360
Your neighbor's over there.

cue-69
00:03:25.500 --> 00:03:27.800
Oh, shit. It landed. Oh, that landed good,
bro.

cue-70
00:03:28.100 --> 00:03:28.101
That was Owen...

cue-71
00:03:29.920 --> 00:03:32.000
-Wait.
-Dude, give me my flashlight back.

cue-72
00:03:32.440 --> 00:03:35.820
-Take the thing. Hey.
-It's in your sleeve. What the fuck?

cue-73
00:03:38.100 --> 00:03:39.740
Oh, yeah. No, I do have a camera.

cue-74
00:03:40.620 --> 00:03:43.300
-Oh, yeah. But-
-Yeah, that displays audio.

cue-75
00:03:43.380 --> 00:03:44.300
Did he, did he see it?

cue-76
00:03:45.000 --> 00:03:47.000
No. At lea- at least I don't think so.

cue-77
00:03:47.620 --> 00:03:47.920
Ugh.

cue-78
00:03:48.520 --> 00:03:50.880
-Ew.
-It smells gross.

cue-79
00:03:50.900 --> 00:03:53.180
-[laughs] It was so...
-It's smelly, bro.`
      },
      {
        number: "Episode 3",
        title: "Forest Fire",
        src: "https://github.com/steammnice42-coder/SixChat/releases/download/ethanshow/Episode3TheEthanShowEdited.mp4",
        vtt: `WEBVTT

cue-1
00:00:00.740 --> 00:00:03.160
Hey, guys. Welcome to episode three of
the, the Ethan Show.

cue-2
00:00:03.420 --> 00:00:07.120
Yeah, it's gonna be yummy. First, you guys
probably know about the

cue-3
00:00:07.740 --> 00:00:10.580
Tom Pearl's Stinky Snickers. It's right
there.

cue-4
00:00:10.900 --> 00:00:13.720
-Hold this. Hold this. Hold this.
-All right.

cue-5
00:00:14.060 --> 00:00:17.360
Hold it. Oh, my fucking hair. [laughs]
Okay, wait.

cue-6
00:00:17.380 --> 00:00:20.380
-It's right there.
-Uh, wait. Hold this too.

cue-7
00:00:20.780 --> 00:00:25.180
-I'm not holding that shit.
-Hold it. The fucking plastic. [laughs]

cue-8
00:00:25.200 --> 00:00:28.581
No, no, not right now. Like, it's not,
like, lets do it in the actual forest.

cue-9
00:00:29.120 --> 00:00:29.700
Oh, okay.

cue-10
00:00:30.680 --> 00:00:34.500
That's, by the way, just a, just a fact,
Tom Pearl Stinky Snickers

cue-11
00:00:35.240 --> 00:00:37.900
is a chicken patty I put in my bottle from
school

cue-12
00:00:38.760 --> 00:00:40.460
a few, like, a lot of days ago,

cue-13
00:00:41.420 --> 00:00:42.500
-and it's super old.
-[laughs]

cue-14
00:00:43.380 --> 00:00:46.840
Hold this so I can burn it. Oh my god, why
is the, why is the Q-tips out more?

cue-15
00:00:47.420 --> 00:00:49.140
-Wait.
-There's more Q-tips. There's Q-tips.

cue-16
00:00:49.180 --> 00:00:50.480
Ew. [laughs]

cue-17
00:00:51.080 --> 00:00:54.220
Come on, but wait, hold on. B- I want you
to burn the paper so the whole thing can,

cue-18
00:00:54.220 --> 00:00:55.960
-like, ignite.
-Well, I, I know, but wait.

cue-19
00:00:56.180 --> 00:00:58.500
-It's like coming out. [laughs]
-Wait, stop. No.

cue-20
00:01:01.660 --> 00:01:02.520
Gonna burn the ash.

cue-21
00:01:04.040 --> 00:01:06.360
-Yo, it touched you.
-[laughs] It's burning.

cue-22
00:01:16.720 --> 00:01:18.380
Oh, shit. I keep falling. Oh, shit.

cue-23
00:01:20.920 --> 00:01:22.240
Here, put that like right there.

cue-24
00:01:23.060 --> 00:01:23.340
I know.

cue-25
00:01:24.060 --> 00:01:25.280
We gotta do some. Where's my lighter?

cue-26
00:01:26.160 --> 00:01:29.620
I'm just prop this... Oh, god. It's black
everywhere. Oh, gosh.

cue-27
00:01:30.560 --> 00:01:31.000
Wait, I gotta...

cue-28
00:01:31.740 --> 00:01:32.060
Ew.

cue-29
00:01:32.900 --> 00:01:35.660
The Q-tip started expanding and it turned
into, like, black poop.

cue-30
00:01:35.660 --> 00:01:41.560
-[laughs]
-Like one of those snake fireworks.

cue-31
00:01:41.560 --> 00:01:45.560
[laughs] Wait. I got an idea. Oh, that
stinks.

cue-32
00:01:46.240 --> 00:01:49.680
-Oh, it does stink. Oh my god.
-Ew. Okay, I, I'm gonna-

cue-33
00:01:49.680 --> 00:01:53.201
-Ew, it actually smells like shit.
-[laughs] Wait, I got an idea. I got an

cue-34
00:01:53.201 --> 00:01:56.180
-idea. Your flashlight's right there.
-What if I just burn the bottle?

cue-35
00:01:56.860 --> 00:02:00.600
-Wait, no, no, no, no, don't do that.
-[laughs] Uh, wait.

cue-36
00:02:01.440 --> 00:02:05.760
-Hold on, hold it up, like, upside down.
-Ew. [laughs] That's disgusting.

cue-37
00:02:05.760 --> 00:02:10.440
-What the fuck is in that? There's a red-
-Ew. No, I stopped actually. [laughs]

cue-38
00:02:10.460 --> 00:02:11.800
I gotta burn the fucking paper.

cue-39
00:02:12.420 --> 00:02:17.240
Wait, okay, wait. Where's the paper?
[laughs] Where's the paper? [laughs]

cue-40
00:02:17.960 --> 00:02:20.280
It's on the bottle, dumbass. It's here on
the bottle.

cue-41
00:02:20.600 --> 00:02:20.940
Oh, okay.

cue-42
00:02:21.880 --> 00:02:23.060
Oh, yeah, yeah, yeah. Right, right, right.

cue-43
00:02:23.540 --> 00:02:25.060
-Yeah, I'll burn this and put it on.
-Okay.

cue-44
00:02:29.100 --> 00:02:29.320
Uh.

cue-45
00:02:30.380 --> 00:02:31.900
-It's weird.
-Here, li- hold on, let me do it.

cue-46
00:02:31.960 --> 00:02:33.140
Here. Yeah, light it out. Hold it.

cue-47
00:02:36.380 --> 00:02:36.580
Okay.

cue-48
00:02:37.200 --> 00:02:39.160
No, dude, you need to let me... Why is it
green?

cue-49
00:02:39.980 --> 00:02:42.840
-Why the fuck is the fire green?
-Because of the, because of the dye.

cue-50
00:02:42.840 --> 00:02:44.140
That's actually so cool, I'm not gonna
lie.

cue-51
00:02:48.000 --> 00:02:49.720
-Why is it-
-Okay, it's, like, spreading. What the

cue-52
00:02:49.720 --> 00:02:53.240
-fuck? Wait. Ooh. [laughs]
-There you go.

cue-53
00:02:53.680 --> 00:02:55.800
There you go. Now the whole bottle's
burning.

cue-54
00:02:56.800 --> 00:02:57.220
-Why are you-
-Oh.

cue-55
00:02:57.220 --> 00:02:59.100
-... burning this now, man?
-Oh, my flashlight.

cue-56
00:02:59.860 --> 00:03:00.420
Why is it...

cue-57
00:03:01.020 --> 00:03:01.900
-Dude.
-Wait.

cue-58
00:03:02.580 --> 00:03:04.320
Dude, hold on. Stop, like, stay up here.

cue-59
00:03:05.740 --> 00:03:06.120
I swear.

cue-60
00:03:07.480 --> 00:03:09.880
Maybe just, like, prop it up there. That's
probably the best.

cue-61
00:03:10.360 --> 00:03:12.160
-Oh my god, bro.
-Yeah, that's the best your gonna get.

cue-62
00:03:12.480 --> 00:03:14.220
Oh, my foot hurts. I must shit down.

cue-63
00:03:17.760 --> 00:03:20.240
Grab it. I just dropped my lighter. Where
is it?

cue-64
00:03:29.060 --> 00:03:32.820
-Ew, it stinks with this.
-Oh, stinky poop. [laughs] Oh my god. Ah!

cue-65
00:03:33.680 --> 00:03:35.000
It just exploded on me.

cue-66
00:03:36.580 --> 00:03:38.260
Oh, it's, like, popping. Wait, wait, wait,
wait, wait.

cue-67
00:03:39.140 --> 00:03:41.760
-That's not good.
-No, you need... Dude, I wanna just-

cue-68
00:03:41.780 --> 00:03:44.480
-I'm not holding this shit.
-Okay, you, you can just put it down, but

cue-69
00:03:44.480 --> 00:03:45.180
don't light it out.

cue-70
00:03:47.580 --> 00:03:51.140
-After I get it to burn.
-It smells awfully good now. [laughs]

cue-71
00:03:51.160 --> 00:03:53.240
Ugh. It smells like a sandwich or
something.

cue-72
00:03:54.340 --> 00:03:55.700
Okay, wait. Okay, you don't have to hold
it. Just...

cue-73
00:03:57.620 --> 00:03:58.360
Why is it popping?

cue-74
00:04:00.300 --> 00:04:02.780
That's actually got... Oh, gosh. Wait,
that's actually concerning.

cue-75
00:04:03.260 --> 00:04:03.480
Wait.

cue-76
00:04:05.100 --> 00:04:07.640
Let me burn it from the bottom so it
spreads upward. You know what I mean?

cue-77
00:04:11.320 --> 00:04:12.120
Oh, wait. Stop.

cue-78
00:04:13.600 --> 00:04:14.400
Hold on, let me keep doing it.

cue-79
00:04:25.120 --> 00:04:27.100
-Okay, I think that's good. Nope. Dude.
-Okay, wait.

cue-80
00:04:30.000 --> 00:04:30.700
Ugh, it smells kind of...

cue-81
00:04:31.620 --> 00:04:32.580
Ugh, weird. [laughs]

cue-82
00:04:33.500 --> 00:04:33.840
-Uh.
-The hell-

cue-83
00:04:33.900 --> 00:04:35.880
Wait. Okay, wait, wait. I have an idea.
Give me, give me the paper.

cue-84
00:04:37.340 --> 00:04:40.200
I'm gonna, um, light the paper, and then
I'm gonna wrap it around the Q-tips.

cue-85
00:04:40.320 --> 00:04:40.980
Uh, yeah, yeah, yeah.

cue-86
00:04:42.900 --> 00:04:44.360
Yeah, yeah, yeah, yeah, yeah, yeah.

cue-87
00:04:49.220 --> 00:04:53.760
-Oh my god, Oh my fucking god. [laughs]
-Oh my gosh.

cue-88
00:04:54.820 --> 00:04:57.840
Dude, okay, wait. [laughs] He's gonna burn
the fucking Q-tip.

cue-89
00:04:58.200 --> 00:04:59.620
Dude, it's... Why is it so green? I like
it.

cue-90
00:04:59.760 --> 00:05:02.320
Ew, it's like, you can see the smoke on
the floor.

cue-91
00:05:02.320 --> 00:05:03.440
-Ew.
-Okay, stop.

cue-92
00:05:04.360 --> 00:05:04.840
Yeah, but like,

cue-93
00:05:06.020 --> 00:05:06.560
I need more.

cue-94
00:05:15.340 --> 00:05:22.320
Wait. [laughs] It's gonna pop. It's gonna,
like,

cue-95
00:05:22.320 --> 00:05:24.900
-explode in your hand.
-I know. I'm kinda scared of that.

cue-96
00:05:26.100 --> 00:05:28.940
-I don't think it's whatever.
-You should leave it. Ew. Oh my god.

cue-97
00:05:28.960 --> 00:05:29.820
There's ashes.

cue-98
00:05:31.700 --> 00:05:33.820
Wait, hold on. I wanna show you the tomato
that's in it.

cue-99
00:05:34.420 --> 00:05:36.800
Oh, yeah, the... Where is it? Ew, the
tomato.

cue-100
00:05:37.020 --> 00:05:38.960
-Wait, hold on. I gotta zoom back out.
-Let me squish it.

cue-101
00:05:42.060 --> 00:05:44.820
-Yeah, it looks like, uh, mashed potatoes.
-Ugh.

cue-102
00:05:44.840 --> 00:05:47.020
-You like... It fucking exploded.
-Ew.

cue-103
00:05:48.040 --> 00:05:51.500
-I got an idea. Ew. [laughs]
-Ew. Look how juicy this is. [laughs]

cue-104
00:05:52.720 --> 00:05:53.760
Okay, give me my phone back. Give me my
phone.

cue-105
00:05:53.820 --> 00:05:58.780
-Okay, wait. [laughs] Ew.
-Oh my god.

cue-106
00:05:58.820 --> 00:06:01.360
Squeeze the Q-tip. Ew, it's all co- Oh,
get... No, my flashlight.

cue-107
00:06:01.360 --> 00:06:01.420
Wait.

cue-108
00:06:02.140 --> 00:06:02.280
Oh.

cue-109
00:06:03.460 --> 00:06:05.300
-Ew.
-My flashlight is so cooked.

cue-110
00:06:05.900 --> 00:06:09.800
Ew. Ew, it's freaking... Ew. Okay, no, I'm
actually... I'm about to leave this

cue-111
00:06:09.800 --> 00:06:11.160
flashlight, like, over there.

cue-112
00:06:12.200 --> 00:06:16.020
-I'm gonna clean that tomorrow.
-Dude. [laughs] Okay, bye. Ew, it's like

cue-113
00:06:16.020 --> 00:06:22.000
red everywhere. [laughs] Ew, it's brown.
[laughs]

cue-114
00:06:22.020 --> 00:06:28.960
Oh my gosh. [laughs] Oh, shit. I'm start-
I'm not starting a for... Ow,

cue-115
00:06:28.960 --> 00:06:29.760
fuck. I burned myself.

cue-116
00:06:30.600 --> 00:06:31.680
Yeah, okay, I'm gonna go home.

cue-117
00:06:39.420 --> 00:06:39.960
Did you see that?

cue-118
00:06:41.080 --> 00:06:43.880
Dude, you're gonna start... It's gonna,
like, explode in flames.

cue-119
00:06:44.140 --> 00:06:47.480
-I don't think it's doing anything.
-Okay, okay, I'm going home now. It's

cue-120
00:06:47.500 --> 00:06:49.580
-getting too dark. What time is it?
-Um,

cue-121
00:06:51.120 --> 00:06:51.780
it's 8:08.`
      },
      {
        number: "Episode 4",
        title: "Forest Campfire",
        src: "https://github.com/steammnice42-coder/SixChat/releases/download/ethanshow/Episode4TheEthanShowEdited.mp4",
        vtt: `WEBVTT

cue-1
00:00:00.520 --> 00:00:01.920
Ethan Show, episode four.

cue-2
00:00:04.760 --> 00:00:06.200
Scissors, I threw them into the ground.

cue-3
00:00:07.520 --> 00:00:08.960
Dude, I don't think that's [laughs] gonna
work, bro.

cue-4
00:00:09.800 --> 00:00:10.360
It's paper.

cue-5
00:00:11.200 --> 00:00:13.420
Th- that's not paper. That's... Are you
crazy, bro?

cue-6
00:00:14.300 --> 00:00:18.700
Oh, that's... The... That's a... What are
you talking about? There's another paper

cue-7
00:00:18.700 --> 00:00:19.040
over here.

cue-8
00:00:19.940 --> 00:00:20.820
-What?
-There's another...

cue-9
00:00:21.620 --> 00:00:22.100
Ew.

cue-10
00:00:22.960 --> 00:00:24.200
-Wait.
-What is this? That's not... That's

cue-11
00:00:24.200 --> 00:00:25.300
plastic, bro. It's not even...

cue-12
00:00:30.160 --> 00:00:30.440
I think I...

cue-13
00:00:31.460 --> 00:00:32.200
I think I know what to...

cue-14
00:00:33.180 --> 00:00:34.520
I think I know where some stuff could be.

cue-15
00:00:36.980 --> 00:00:38.720
Ugh, the hell? That fucking hurt. Oh my
god.

cue-16
00:00:40.080 --> 00:00:41.980
Yo, I'm, I'm like on the highway area.

cue-17
00:00:45.140 --> 00:00:46.460
This is our old trampoline net,

cue-18
00:00:47.300 --> 00:00:49.360
but there's more stuff over here, like
lying around.

cue-19
00:00:50.400 --> 00:00:51.120
No, that... Ugh.

cue-20
00:00:57.160 --> 00:00:58.340
Get that, like a metal thing.

cue-21
00:00:58.940 --> 00:00:59.980
Is that part of a car?

cue-22
00:01:02.380 --> 00:01:03.140
Oh, god, it's heavy.

cue-23
00:01:04.959 --> 00:01:06.260
This might be a piece of a car.

cue-24
00:01:09.360 --> 00:01:09.940
Yeah, that's...

cue-25
00:01:11.280 --> 00:01:14.320
Oh, okay. There's a whole bunch of loot up
there. Like a whole bunch of garbage.

cue-26
00:01:15.360 --> 00:01:15.540
Oh.

cue-27
00:01:17.980 --> 00:01:18.460
Take this.

cue-28
00:01:19.800 --> 00:01:20.900
-It's like a cardboard.
-Ew, there's a bunch of flies

cue-29
00:01:25.220 --> 00:01:29.960
-Marijuana? Oh, fuck no.
-Marijuana? [laughs] What? Ew, there's a

cue-30
00:01:29.960 --> 00:01:33.800
-bunch of flies.
-Oh, there's... People probably got some.

cue-31
00:01:34.500 --> 00:01:38.100
-Ew. [laughs]
-Im not even going to lie, there's probably rats

cue-32
00:01:38.100 --> 00:01:39.380
[laughs] And there's more over here.

cue-33
00:01:40.920 --> 00:01:42.240
Yeah, okay, I don't wanna go over here
anymore.

cue-34
00:01:44.620 --> 00:01:45.900
I think the flies are chasing me.

cue-35
00:01:49.340 --> 00:01:50.400
-Oh, what about this area?
-This area.

cue-36
00:01:56.640 --> 00:02:00.440
-We've been here before.
-Oh, yeah. I remember this.

cue-37
00:02:00.440 --> 00:02:00.600
Yeah.

cue-38
00:02:01.780 --> 00:02:04.380
Okay, this is like too far close into the
property. Maybe we shouldn't...

cue-39
00:02:05.740 --> 00:02:05.960
Come on.

cue-40
00:02:07.900 --> 00:02:10.340
-Ew, it smells like shit. Do you smell it?
-Why is it-

cue-41
00:02:11.000 --> 00:02:13.000
Yo, what? Why are you putting so much
plastic, bro?

cue-42
00:02:17.000 --> 00:02:17.420
Wet.

cue-43
00:02:18.620 --> 00:02:19.740
-You quit.
-Oh.

cue-44
00:02:20.800 --> 00:02:22.760
-Is it wet? I think it's wet.
-Kind of.

cue-45
00:02:25.860 --> 00:02:26.500
Oh, yeah.

cue-46
00:02:27.260 --> 00:02:28.760
Wait, there's a bag of stuff up there.

cue-47
00:02:29.740 --> 00:02:32.980
-That looks like candy.
-It's probably gonna be like fucking grapes

cue-48
00:02:32.980 --> 00:02:37.900
-or like...
-[laughs] No, I'm grabbing the tree.

cue-49
00:02:38.400 --> 00:02:41.500
It's... The branch is gonna snap. Don't
you... Don't do that.

cue-50
00:02:42.300 --> 00:02:44.180
-It's my candy.
-I know it's...

cue-51
00:02:44.180 --> 00:02:44.720
It's candy.

cue-52
00:02:47.020 --> 00:02:47.700
It's trash.

cue-53
00:02:48.300 --> 00:02:49.740
All right. Is it plastic?

cue-54
00:02:50.660 --> 00:02:53.300
It's, it's like tra... It's candy trash
and it's wet. Ugh.

cue-55
00:02:54.740 --> 00:02:58.540
-Did you fucking put one in your mouth?
-What the fuck happened to this flamingo?

cue-56
00:02:58.540 --> 00:02:59.680
[laughs] What the hell?

cue-57
00:03:00.340 --> 00:03:02.260
-Was that on my back?
-[laughs] What?

cue-58
00:03:03.980 --> 00:03:05.700
Just stop. You're gonna break it. Oh my
god, you're gonna break it. Wait.

cue-59
00:03:06.800 --> 00:03:07.380
Should I go higher?

cue-60
00:03:08.560 --> 00:03:09.100
I'm gonna go higher.

cue-61
00:03:14.420 --> 00:03:14.600
Ugh.

cue-62
00:03:15.540 --> 00:03:20.700
-The hell, bro?
-[laughs] Oh.

cue-63
00:03:22.200 --> 00:03:22.960
Maybe I should...

cue-64
00:03:24.040 --> 00:03:25.500
Raider, what are you doing? I'm gonna
fall.

cue-65
00:03:27.760 --> 00:03:28.780
Okay, I need to get back down.

cue-66
00:03:33.240 --> 00:03:35.280
I would've gone to the other one because
it's higher, but

cue-67
00:03:36.400 --> 00:03:40.020
there was... I wanted to look at what this
bag was. [laughs] This isn't good,

cue-68
00:03:40.020 --> 00:03:40.360
Raider.

cue-69
00:03:41.500 --> 00:03:44.960
-Oh.
-[laughs]

cue-70
00:03:44.960 --> 00:03:48.240
Oh, my god. Oh my god. Oh my god, I almost
fell. Oh, I need to get down.

cue-71
00:03:50.380 --> 00:03:50.800
Oh, shit.

cue-72
00:03:53.460 --> 00:03:54.520
No, everything's gonna break.

cue-73
00:03:55.580 --> 00:03:57.520
How the fuck can I get down from here? Ow.

cue-74
00:03:58.600 --> 00:04:00.500
Okay, wait. I think I see what I can do.
Oh, I did it.

cue-75
00:04:01.480 --> 00:04:02.240
I'm on this branch.

cue-76
00:04:03.160 --> 00:04:04.680
Ooh, that is not stable.

cue-77
00:04:07.360 --> 00:04:07.700
Oh my god.

cue-78
00:04:08.460 --> 00:04:09.320
I'm actually tweaking right now.

cue-79
00:04:14.760 --> 00:04:16.880
No, that was not... Ow, fuck.

cue-80
00:04:20.019 --> 00:04:20.640
Holy shit.

cue-81
00:04:21.779 --> 00:04:22.460
Oh, god. Owen.

cue-82
00:04:23.140 --> 00:04:24.100
-What?
-It's stuck.

cue-83
00:04:24.680 --> 00:04:24.900
Ooh.

cue-84
00:04:25.680 --> 00:04:32.460
-Oh my god, that's like... Oh my god.
-[laughs]

cue-85
00:04:32.460 --> 00:04:32.860
Nah, this...

cue-86
00:04:33.500 --> 00:04:33.720
Okay.

cue-87
00:04:38.260 --> 00:04:39.480
Oh, I almost hit you in the head.

cue-88
00:04:41.840 --> 00:04:42.800
Fuck the flamingo.

cue-89
00:04:48.280 --> 00:04:55.200
-Ah.
-[laughs] Wait,

cue-90
00:04:55.200 --> 00:04:55.460
move.

cue-91
00:04:56.420 --> 00:04:57.040
-What?
-I'm trying to...

cue-92
00:04:58.400 --> 00:04:58.580
Don't be...

cue-93
00:04:59.220 --> 00:05:01.280
-[laughs]
-Don't throw it on the... Don't throw it on the road.

cue-94
00:05:05.780 --> 00:05:06.800
Yo, what are you doing?

cue-95
00:05:13.920 --> 00:05:14.000
Ugh.`
      }
    ];

    const vttBlobUrls = episodes.map((ep) => {
      const blob = new Blob([ep.vtt.trim() + "\n"], { type: "text/vtt" });
      return URL.createObjectURL(blob);
    });

    const videoPlayer = document.getElementById("videoPlayer");
    const currentEpNumber = document.getElementById("currentEpNumber");
    const currentEpTitle = document.getElementById("currentEpTitle");
    const episodeList = document.getElementById("episodeList");
    const captionsToggle = document.getElementById("captionsToggle");
    const captionsStatus = document.getElementById("captionsStatus");

    let activeIndex = 0;
    let captionsEnabled = true;
    let isLoadingEpisode = false;

    function updateCaptionsButton() {
      captionsToggle.classList.toggle("active", captionsEnabled);
      captionsToggle.setAttribute("aria-pressed", String(captionsEnabled));
      captionsStatus.textContent = captionsEnabled ? "Captions: On" : "Captions: Off";
    }

    function applyCaptionState() {
      const tracks = videoPlayer.textTracks;
      for (let i = 0; i < tracks.length; i++) {
        tracks[i].mode = captionsEnabled ? "showing" : "hidden";
      }
    }

    captionsToggle.addEventListener("click", () => {
      captionsEnabled = !captionsEnabled;
      applyCaptionState();
      updateCaptionsButton();
    });

    videoPlayer.addEventListener("loadedmetadata", () => {
      applyCaptionState();
      isLoadingEpisode = false;
    });

    videoPlayer.textTracks.addEventListener("change", () => {
      if (isLoadingEpisode || videoPlayer.textTracks.length === 0) return;
      const isNowOn = videoPlayer.textTracks[0].mode === "showing";
      if (isNowOn !== captionsEnabled) {
        captionsEnabled = isNowOn;
        updateCaptionsButton();
      }
    });

    function buildEpisodeCards() {
      episodeList.innerHTML = "";

      episodes.forEach((ep, index) => {
        const button = document.createElement("button");
        button.type = "button";
        button.className = "episode-btn";
        button.dataset.index = String(index);

        const thumbBox = document.createElement("div");
        thumbBox.className = "thumb-box";
        thumbBox.setAttribute("oncontextmenu", "return false;");

        const thumbVideo = document.createElement("video");
        thumbVideo.className = "thumb-video";
        thumbVideo.src = ep.src + "#t=0.5";
        thumbVideo.muted = true;
        thumbVideo.playsInline = true;
        thumbVideo.preload = "metadata";
        thumbVideo.disablePictureInPicture = true;
        thumbVideo.setAttribute("oncontextmenu", "return false;");

        // Seek slightly into the video once metadata loads so the thumbnail isn't a black fade-in frame
        thumbVideo.addEventListener("loadedmetadata", () => {
          if (Number.isFinite(thumbVideo.duration) && thumbVideo.duration > 0) {
            thumbVideo.currentTime = Math.min(3, thumbVideo.duration * 0.2);
          }
        }, { once: true });

        const pill = document.createElement("span");
        pill.className = "play-pill";
        pill.textContent = "▶ Watch";

        thumbBox.appendChild(thumbVideo);
        thumbBox.appendChild(pill);

        const info = document.createElement("div");
        info.className = "episode-info";
        info.innerHTML = `
          <span class="episode-number">${ep.number}</span>
          <span class="episode-name">${ep.title}</span>
        `;

        button.appendChild(thumbBox);
        button.appendChild(info);
        button.addEventListener("click", () => loadEpisode(index, true));

        episodeList.appendChild(button);
      });
    }

    function updateActiveCard() {
      const buttons = episodeList.querySelectorAll(".episode-btn");
      buttons.forEach((btn, index) => {
        const isActive = index === activeIndex;
        btn.classList.toggle("active", isActive);
        btn.querySelector(".play-pill").textContent = isActive ? "Selected" : "▶ Watch";
      });
    }

    function loadEpisode(index, shouldAutoPlay = false) {
      activeIndex = index;
      const ep = episodes[index];
      isLoadingEpisode = true;

      videoPlayer.querySelectorAll("track").forEach((t) => t.remove());

      // #t=0.001 helps mobile browsers show the real first frame before pressing play
      videoPlayer.src = ep.src + "#t=0.001";

      const track = document.createElement("track");
      track.kind = "captions";
      track.label = "English";
      track.srclang = "en";
      track.default = captionsEnabled;
      track.src = vttBlobUrls[index];
      track.addEventListener("load", applyCaptionState);
      videoPlayer.appendChild(track);

      currentEpNumber.textContent = ep.number;
      currentEpTitle.textContent = ep.title;

      applyCaptionState();
      updateActiveCard();
      updateCaptionsButton();

      if (shouldAutoPlay) {
        videoPlayer.play().catch(() => {});
      }
    }

    buildEpisodeCards();
    loadEpisode(0, false);
  </script>
</body>
</html>
