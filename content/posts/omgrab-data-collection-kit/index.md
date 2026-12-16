---
title: "OMGrab: a wearable kit that records hands at work and uploads as it goes"
date: 2026-12-10
draft: false
cover:
  image: assets/full_kit_at_work.webp
  relative: true
  alt: "A person wearing the OMGrab kit: a depth camera on a headband, a small camera on each wrist and a recording box on the belt"
---

At [OMGrab](https://omgrab.com) we build the hardware that robot teams use to collect human demonstrations: video of people doing manual work, seen from their own point of view. This page is about the kit itself. It is a depth camera on a headband, a small camera on each wrist, and a box on the belt that records all three and sends the video to the cloud while the person keeps working.

The operator has one button. One press starts a recording and the next press stops it. Behind that button, the box cuts the recording into one-minute clips and uploads each clip as soon as it is finished, so most of a recording is already in the cloud when the operator presses stop. If the Wi-Fi drops, the clips wait on the box. If the battery dies, we lose the minute in progress and nothing else.

#### Product: [omgrab.com](https://www.omgrab.com/#product) &nbsp;|&nbsp; SDK: [GitHub](https://github.com/OMGrab/omgrab-sdk)

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/full_kit_worn.webp" alt="The full kit worn standing: headband camera, a camera on each wrist, and the recording box clipped to the belt" style="width: 44%;" />
  <img src="assets/full_kit_at_work.webp" alt="The same kit while working on a circuit board at a table, with the head camera tilted down toward the hands" style="width: 44%;" />
</div>

*The full kit. One cable runs from the box to the head camera and one to each wrist.*

<video id="kit-demo" muted loop playsinline preload="none" poster="assets/kit_demo_poster.webp" width="960" height="744" style="display: block; width: 100%; height: auto; border-radius: 8px; cursor: pointer;" aria-label="A recording made with the kit while someone prepares a coffee and rinses the milk jug: the head camera with hand landmarks, the depth map, the motion sensor view and the two wrist cameras, playing in sync">
  <source src="assets/kit_demo.mp4" type="video/mp4">
</video>
<script>
(function () {
  // Behaves like a GIF: loads and plays when on screen, stops when off screen. A click pauses it.
  var v = document.getElementById('kit-demo'), stopped = false;
  if (!('IntersectionObserver' in window) || matchMedia('(prefers-reduced-motion: reduce)').matches) { v.controls = true; return; }
  function play() { var p = v.play(); if (p) p.catch(function (e) { if (e.name === 'NotAllowedError') v.controls = true; }); }
  new IntersectionObserver(function (entries) {
    if (entries[entries.length - 1].isIntersecting) { if (!stopped) play(); } else v.pause();
  }, { threshold: 0.25 }).observe(v);
  v.addEventListener('click', function () {
    if (v.controls) return;
    stopped = !v.paused;
    if (stopped) v.pause(); else play();
  });
})();
</script>

*A recording made with the kit, played back in our dashboard. Top: the head camera with the hand landmarks drawn on it, its depth map, and the head's orientation from the motion sensor (IMU). Bottom: the left and right wrist cameras.*

## What is in the kit

{{< image_center src="assets/whats_in_the_box.webp" alt="The headband with its depth camera, the recording box, a charger and the cables laid out on a table" width="560" loading="lazy" >}}

| Part | What we used | What it does |
|---|---|---|
| Head camera | Luxonis OAK-D W | Colour at 1280×800 and depth at 640×400, 25 frames per second, plus a motion sensor (IMU) at 100 Hz |
| Wrist cameras | Two small USB cameras | 640×480 at 30 frames per second |
| Computer | Raspberry Pi 5 | Compresses every stream and runs the uploads |
| Storage | 512 GB NVMe SSD | Holds the clips until they are uploaded |
| Power | Battery board on the Pi with two 18650 cells | Runs the box and reports its own voltage and current |
| Controls | One push button, a green and a red light, a buzzer, a 0.96-inch screen | Everything the operator touches or looks at |
| Printed parts | The box, the camera housing, a cable clip for the strap, the wrist camera cases | 3D printed |

Our earlier [hand shadowing](/posts/vision-based-hand-shadowing/) project used an Intel RealSense camera. For the kit we moved to the OAK-D W. Its lens is much wider, 150° from corner to corner, which matters when one camera has to see two hands and whatever they are reaching for. It also works out depth on its own chip and has the motion sensor built in, so the Pi only has to compress and store what comes down the cable.

The Pi 5 compresses all the video in software, and that set the limits for the rest. With both wrist cameras at 720p the Pi ran at 86% CPU and 85 °C, and the head camera started to lose frames. At 640×480 it runs steadily, so that is what the wrist cameras record.

The battery is a board that sits on the Pi, not a USB power bank. The board tells the Pi its voltage and current, so the box can show a battery level on its screen and in our dashboard.

The wrist cameras are ordinary USB webcams. The box tells left from right by which USB socket each one is plugged into, so there is nothing to pair, and any camera can replace another.

## From glasses to a headband

Our first head mount was a pair of 3D-printed glasses with the camera on the front, the same idea as in the hand shadowing project. The OAK-D is too heavy for that: all of its weight ends up on the nose. The headband has a third strap over the top of the head, and that strap carries the camera.

{{< image_center src="assets/headband_tilt_mount.webp" alt="Side view of the head camera in its printed housing, hanging from a hinge on the headband" width="380" loading="lazy" >}}

*The camera in its printed housing, on the hinge that sets its tilt.*

The camera sits in a printed housing that protects it. The housing hangs from a hinge with a single screw, so the operator can tilt the camera down toward their hands. In that position the camera is upside down, so the software turns the picture and the motion readings the right way up again.

A double press on the button shows the live picture on the box's screen. That is how the operator checks the tilt before starting. A printed clip on the strap holds the cable on its way down to the box.

<!-- TODO photo: CAD render of the headband mount (render.png in the OMHeadband folder) and a photo of the old glasses next to the headband -->

## Wrist cameras

{{< image_center src="assets/wrist_cameras.webp" alt="Two hands on a table, each with a small camera on a swivel arm strapped to the wrist, working on a circuit board" width="460" loading="lazy" >}}

*One camera per wrist, each on a swivel arm.*

Each wrist camera sits in a printed case on a swivel arm, on a strap around the wrist. The arm lets the operator aim the camera at their fingers. It gives a close view of the fingers and the object from the hand's side, at 640×480 and 30 frames per second.

The wrist cameras are optional. If none is plugged in, the box records the head camera alone.

## The box

The box is two printed halves with a belt clip. Inside are the Pi, the SSD and the battery board. On the outside are the button, the two lights, the buzzer and the screen.

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/pi_stack.webp" alt="The electronics out of the box: a Raspberry Pi 5 with its cooling fan, an SSD on a small board next to the fan, and the battery board with its cells underneath" style="width: 44%;" loading="lazy" />
  <img src="assets/box_wiring.webp" alt="The printed bottom half of the box with the button, buzzer and screen connector fitted and wired to loose jumper leads, and the Pi and battery stack lying next to it" style="width: 44%;" loading="lazy" />
</div>

*Left: the electronics as one stack, with the SSD and the fan on top of the Pi and the battery board underneath. Right: the bottom half of the box during assembly, with the button, buzzer and screen already wired.*

The electronics are one stack: the battery board with its two cells at the bottom, the Pi on top of it, and the SSD on a small board over the Pi, next to its fan. The button, the lights, the buzzer and the screen are fixed to the printed case and wired to short leads. Each lead ends in a plug that pushes onto the Pi's pins, so the stack lifts out of the case.

<!-- TODO photo: a close-up of the closed box showing the button, lights and screen -->

## One button

The people who wear the kit are not engineers, and while they work their eyes and hands are busy. So the box has one button, and it answers with lights and sound.

<style>
.flow-carousel { width: max(100%, min(1040px, 92vw)); position: relative; left: 50%; transform: translateX(-50%); margin: 1.5rem 0 0.5rem; }
.flow-carousel .fc-track { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none; background: #fff; border: 1px solid var(--border); border-radius: 8px; }
.flow-carousel .fc-track::-webkit-scrollbar { display: none; }
.flow-carousel .fc-slide { flex: 0 0 100%; scroll-snap-align: center; aspect-ratio: 5 / 2; margin: 0; padding: 1.5%; box-sizing: border-box; display: flex; align-items: center; justify-content: center; }
.flow-carousel .fc-slide img { max-width: 100%; max-height: 100%; height: auto; object-fit: contain; margin: 0; border-radius: 0; cursor: zoom-in; }
.flow-carousel .fc-bar { display: flex; align-items: center; justify-content: center; gap: 1rem; margin-top: 0.6rem; font-size: 0.95rem; }
.flow-carousel .fc-label { min-width: 13em; text-align: center; }
.flow-carousel .fc-count { color: var(--secondary); margin-left: 0.5em; }
.flow-carousel button { width: 2.2rem; height: 2.2rem; border: 1px solid var(--border); border-radius: 50%; background: var(--entry); color: var(--primary); font-size: 1.2rem; line-height: 1; cursor: pointer; }
.flow-carousel button:disabled { opacity: 0.35; cursor: default; }
.fc-zoom { position: fixed; inset: 0; z-index: 1000; background: rgba(0, 0, 0, 0.88); overflow: auto; display: flex; cursor: zoom-out; }
.fc-zoom img { margin: auto; width: 96vw; min-width: 1000px; max-width: none; background: #fff; padding: 16px; box-sizing: border-box; border-radius: 6px; }
</style>
<div class="flow-carousel" id="flow-carousel">
  <div class="fc-track" tabindex="0" aria-label="Flow charts, one per workflow">
    <figure class="fc-slide" data-title="Power on"><img src="assets/flow_power_on.png" alt="Flow chart for power on: the switch is set to ON, the box boots and starts its software with both lights solid, tries the Wi-Fi and launches a hotspot for the user to enter credentials if there is no connection, then tries the server, and turns the green light solid when both are connected" style="width: 100%;" loading="lazy" /></figure>
    <figure class="fc-slide" data-title="Idle"><img src="assets/flow_idle.png" alt="Flow chart for idle: every five seconds the box checks the Wi-Fi and the server; both lights blink rapidly if the Wi-Fi is down and the red light flashes quickly if the server is unreachable" style="width: 99%;" loading="lazy" /></figure>
    <figure class="fc-slide" data-title="Start recording"><img src="assets/flow_start_recording.png" alt="Flow chart for starting a recording: the record button is pressed, the box checks power, Wi-Fi and server, then sounds a short single buzz and blinks the red light slowly to show that the recording has started" style="width: 100%;" loading="lazy" /></figure>
    <figure class="fc-slide" data-title="Recording"><img src="assets/flow_recording.png" alt="Flow chart for recording: the box reads data from the camera and writes it to disk, uploads the file when the server and Wi-Fi are connected, and blinks both lights fast when the connection has been down for more than 30 seconds" style="width: 100%;" loading="lazy" /></figure>
    <figure class="fc-slide" data-title="Stop recording"><img src="assets/flow_stop_recording.png" alt="Flow chart for stopping a recording: the record button is pressed, the box checks Wi-Fi and server, the red light stops and the green light blinks while the remaining files upload, and the recording is stopped when none remain" style="width: 100%;" loading="lazy" /></figure>
    <figure class="fc-slide" data-title="Power off"><img src="assets/flow_power_off.png" alt="Flow chart for power off: the power switch is set to OFF and the box shuts down at once" style="width: 44%;" loading="lazy" /></figure>
  </div>
  <div class="fc-bar">
    <button type="button" class="fc-prev" aria-label="Previous chart">&#8249;</button>
    <span class="fc-label"><span class="fc-title">Power on</span><span class="fc-count">1 / 6</span></span>
    <button type="button" class="fc-next" aria-label="Next chart">&#8250;</button>
  </div>
</div>
<script>
(function () {
  var root = document.getElementById('flow-carousel');
  var track = root.querySelector('.fc-track');
  var slides = root.querySelectorAll('.fc-slide');
  var prev = root.querySelector('.fc-prev'), next = root.querySelector('.fc-next');
  var title = root.querySelector('.fc-title'), count = root.querySelector('.fc-count');
  function index() { return Math.round(track.scrollLeft / track.clientWidth); }
  function show() {
    var i = index();
    title.textContent = slides[i].dataset.title;
    count.textContent = (i + 1) + ' / ' + slides.length;
    prev.disabled = i === 0;
    next.disabled = i === slides.length - 1;
  }
  function go(i) { track.scrollTo({ left: Math.max(0, Math.min(slides.length - 1, i)) * track.clientWidth, behavior: 'smooth' }); }
  prev.addEventListener('click', function () { go(index() - 1); });
  next.addEventListener('click', function () { go(index() + 1); });
  track.addEventListener('scroll', show);
  track.addEventListener('keydown', function (e) {
    if (e.key === 'ArrowLeft') { e.preventDefault(); go(index() - 1); }
    if (e.key === 'ArrowRight') { e.preventDefault(); go(index() + 1); }
  });
  track.addEventListener('click', function (e) {
    if (e.target.tagName !== 'IMG') return;
    var zoom = document.createElement('div');
    zoom.className = 'fc-zoom';
    var big = document.createElement('img');
    big.src = e.target.src; big.alt = e.target.alt;
    zoom.appendChild(big);
    function close() { zoom.remove(); document.removeEventListener('keydown', esc); }
    function esc(ev) { if (ev.key === 'Escape') close(); }
    zoom.addEventListener('click', close);
    document.addEventListener('keydown', esc);
    document.body.appendChild(zoom);
  });
  show();
})();
</script>

*The flow charts we drew for the beta kit, one for each step from power on to power off. The arrows move between them, and a click on a chart enlarges it. "DB" in the charts is our server.*

A solid green light means the box is ready. A slowly blinking red light means it is recording. The box beeps once when a recording starts and twice when it stops, so the operator knows the press was taken without looking down. Five beeps mean the camera has stopped sending pictures, and the screen says to check the cable.

Two more presses cover everything else. A double press shows the camera's live picture on the screen. Holding the button for five seconds opens a Wi-Fi hotspot on the box itself: the operator joins it from a phone and types in the password of the local network. There is no app to install.

The charts are from the beta. There the lights also report Wi-Fi and server problems, and the box checks its connection before it starts a recording. In the software we run now, the lights only say whether the box is recording. Network, battery and upload progress are on the screen, and recording never waits for the network.

The lights and the buzzer run in their own high-priority process, so the blinking stays even while the Pi is busy compressing video.

## One-minute clips

A recording is not one file. Every time the clock reaches a new minute, the box closes the current clip and starts the next one. A clip is a single MKV file with everything from that minute in it:

- colour and wrist video, compressed with H.264, with a full frame every second so a recording can later be cut to the second
- depth, stored without loss as 16-bit millimetres
- the motion sensor readings, written as a subtitle track so they sit on the same clock as the pictures

Every frame keeps the time it was captured, not an assumed frame rate, so a late or missing frame does not shift the ones after it. Each stream is compressed in its own thread into its own file, and at the minute mark they are joined into one clip without compressing again.

{{< image_center src="assets/clip_timeline.svg" alt="Timeline of a recording from 10:00:20 to 10:03:40, cut into four clips at each full minute. Each clip is uploaded right after it ends, and after the fourth the cloud stitches and processes the recording" width="900" >}}

*A recording of three minutes and twenty seconds. Clips are cut on the minute, so the first and the last are short. Each clip uploads while the next one is being recorded. The upload times are drawn for illustration.*

## Uploading as it records

{{< image_center src="assets/upload_flow.svg" alt="Sequence of messages for one recording between the box, the API, the storage bucket and the processing service. The box announces a recording, then for every clip announces the clip, asks for an upload link, and sends the file straight to storage, which reports the finished file to the API. After the stop message the API starts processing" width="900" >}}

*One recording, from the first message to the processed result. The blue arrow is the only one that carries video.*

The box makes up the identifiers itself. The recording and every clip get a random ID on the box, not from the server, so a recording can start with no connection at all.

Two lists on the SSD keep track of what still has to be sent. One holds small messages for our API: a recording started, a clip started, a recording stopped. The other holds the clip files. Both survive a reboot or a power cut.

For each clip, the box asks the API for an upload link. The link is signed, points at one file in our storage bucket, and works for an hour. The box sends the clip straight to storage with it, so video never passes through the API.

The box does not have to report that an upload worked. The storage bucket does: when a file is completely written it raises an event, and a small service marks that clip as done. The box deletes its copy once the upload has gone through. If it asks for a link to the same clip again, the API answers that the clip is already there. Sending the same message or the same file twice changes nothing, so the box can retry freely.

When the operator presses stop, the box tells the API. The API answers "uploading" until every clip of that recording is marked done, and then hands the recording over for processing.

Three things can go wrong, and each has its own answer:

- **No network.** The box keeps recording. Clips collect on the SSD, and the screen shows how much is waiting. Uploads start again on their own once the API can be reached.
- **A failed upload.** The clip is sent again from the start after a short pause. A clip is one minute long, so this costs little.
- **A power cut.** On the next start the box finds the finished clips it had not sent yet and queues them. It tells the API that the half-written clip will never come, so the recording is not left waiting for it.

The [open-source SDK](https://github.com/OMGrab/omgrab-sdk) that comes with the kit leaves the cloud out. It records the same one-minute clips, joins them into one file when the recording stops, and shares that file over the local network. The upload described here is the cloud-connected version of the same software.

## In the cloud

Once every clip is in, the cloud joins them into one file without compressing again, so the stitched recording holds the same data the box wrote. From that file it makes a video per camera that plays in a browser (depth is drawn as a colour map), thumbnails, the motion readings as a text file, and hand landmarks for every frame. The hand landmarks come from [MediaPipe Hands](https://arxiv.org/abs/2006.10214), or from [WiLoR](https://arxiv.org/abs/2409.12259) when 3D hand pose is needed.

The cameras do not all start at the same instant. Tracks that start late are padded with black frames, so every video of a recording begins at the same time zero.

A dashboard shows each recording with the hand landmarks drawn over the video, as in the clip at the top of this page. It also shows each box with its battery, Wi-Fi signal, free storage and upload progress, which the box reports every few seconds. From there a recording can be trimmed, annotated and exported as one MKV file, with the hand landmarks, the motion data and the notes as extra tracks.

Every night a simulated box records three one-minute clips and pushes them through the whole path, from upload to export, to check that it still works.

This is the kind of recording our [hand world model](/posts/hand-world-model/) was trained on.

## Credits

<span style="color: grey;">Built at OMGrab by Hendrik Chiche, Antoine Jamme and Isaac Neal. The head camera is a [Luxonis OAK-D](https://shop.luxonis.com). Hand landmarks come from [MediaPipe Hands](https://arxiv.org/abs/2006.10214) and [WiLoR](https://arxiv.org/abs/2409.12259).</span>
