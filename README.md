<p align="center"><img src="docs/images/icon.png" width="112" alt="DOAC Podcast Trailer app icon"></p>

<h1 align="center">DOAC Podcast Trailer</h1>

<p align="center"><strong>Turn a long podcast episode into a 60-95 second trailer.</strong></p>

<p align="center"><a href="dist/doac-podcast-trailer.zip">Download the skill</a> · works with Claude</p>

## Give it an episode, get a trailer

Give Claude a podcast episode (a file, a YouTube link or a Google Drive link) and ask for a trailer. It makes a video in the style of *The Diary of a CEO*: it opens on the guest's boldest claim, introduces the guest, gives away one useful idea, and ends on a cliffhanger.

You get a `trailer.mp4` with big captions, key words in colour and sound effects, a project you can open and tweak, and a short note listing every clip it used and where it came from.

## Ask for changes in plain words

Say "too long", "open on a different line" or "colour the word *money* red". Claude adjusts the plan and makes the video again.

## Get started

1. [Download `doac-podcast-trailer.zip`](dist/doac-podcast-trailer.zip).
2. In Claude, go to **Settings > Capabilities > Skills** and upload the zip. Code execution must be turned on.
3. Ask: "Make a trailer from this episode: *link*".

The first run installs the tools it needs, transcribing takes about a quarter of the episode's length, and the video takes a few minutes to render.

## Use it in Claude Code

Run `/plugin marketplace add thiernoyunus/doac-podcast-trailer`, then `/plugin install doac-podcast-trailer@doac-podcast-trailer`.

## Note

An independent fan-made tool that imitates an editing style. It isn't affiliated with *The Diary of a CEO* or Steven Bartlett. Only cut trailers from episodes you have the right to use. MIT license.
