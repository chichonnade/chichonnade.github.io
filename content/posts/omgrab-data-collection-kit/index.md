---
title: "OMGrab: a wearable camera kit for training robots"
date: 2026-12-10
draft: false
cover:
  image: assets/full_kit_at_work.webp
  relative: true
  alt: "A person wearing the OMGrab kit: a depth camera on a headband, a small camera on each wrist and a recording box on the belt"
card:
  image: assets/kit_demo_card.webp
  alt: "A recording made with the kit: the head camera with the hands tracked, the depth map and the two wrist cameras while someone makes a coffee"
  summary: "A wearable camera kit that records hands at work, so robots can learn from them."
---

Robots can learn manual work by watching people do it, but first someone has to record those people. At [OMGrab](https://omgrab.com), the startup I co-founded, we built a kit for that: a depth camera on a headband, a small camera on each wrist, and a box on the belt. I worked on both the hardware and the software.

You press one button and get to work. The box records all three cameras and uploads the video as you go, so most of it is already in the cloud by the time you press stop.

<video class="loop-clip" muted loop playsinline preload="none" poster="assets/kit_demo_poster.webp" width="960" height="744" style="display: block; width: 100%; height: auto; border-radius: 8px; cursor: pointer;" aria-label="A recording made with the kit while someone prepares a coffee and rinses the milk jug: the head camera with hand landmarks, the depth map, the motion sensor view and the two wrist cameras, playing in sync">
  <source src="assets/kit_demo.mp4" type="video/mp4">
</video>

*Someone making a coffee with the kit on, played back in our dashboard. Top: the head camera with the hands tracked, the depth map, and how the head is tilted. Bottom: what each wrist camera sees.*

#### Product: [omgrab.com](https://www.omgrab.com/#product) &nbsp;|&nbsp; SDK: [GitHub](https://github.com/OMGrab/omgrab-sdk)

## The kit

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/full_kit_worn.webp" alt="The full kit worn standing: headband camera, a camera on each wrist, and the recording box clipped to the belt" style="width: 44%;" />
  <img src="assets/full_kit_at_work.webp" alt="The same kit while working on a circuit board at a table, with the head camera tilted down toward the hands" style="width: 44%;" />
</div>

*The full kit, with one cable from the box to each camera.*

The head camera does most of the work. Its lens is very wide, so it sees both hands and whatever they are reaching for, and it measures depth as well as colour. But hands often hide the thing they are holding. That's what the wrist cameras are for: they look at the fingers from up close.

<div style="display: flex; flex-wrap: wrap; gap: 12px; align-items: flex-start;">
  <img src="assets/wrist_cameras.webp" alt="Two hands on a table, each with a small camera on a swivel arm strapped to the wrist, working on a circuit board" loading="lazy" width="800" height="1067" style="flex: 9 1 0; min-width: 200px; height: auto; margin: 0;" />
  <video class="loop-clip" muted loop playsinline preload="none" poster="assets/wrist_view_poster.webp" width="480" height="360" style="flex: 16 1 0; min-width: 300px; height: auto; aspect-ratio: 4 / 3; border-radius: 4px; cursor: pointer;" aria-label="View from a wrist camera: the hand picks up a network cable and plugs it into a wall socket">
    <source src="assets/wrist_view.mp4" type="video/mp4">
  </video>
</div>

*One camera per wrist, and the view from one of them while the hand plugs in a network cable.*

## The box

{{< image_center src="assets/whats_in_the_box.webp" alt="The headband with its depth camera, the recording box, a charger and the cables laid out on a table" width="560" loading="lazy" >}}

Everything plugs into a 3D-printed box that clips to the belt. Inside are a Raspberry Pi 5, an SSD and a battery.

<div style="display: flex; gap: 2%; justify-content: center; align-items: flex-start;">
  <img src="assets/pi_stack.webp" alt="The electronics out of the box: a Raspberry Pi 5 with its cooling fan, an SSD on a small board next to the fan, and the battery board with its cells underneath" style="width: 44%;" loading="lazy" />
  <img src="assets/box_wiring.webp" alt="The printed bottom half of the box with the button, buzzer and screen connector fitted and wired to loose jumper leads, and the Pi and battery stack lying next to it" style="width: 44%;" loading="lazy" />
</div>

*Left: the electronics, stacked to fit in the box. Right: wiring the button, the buzzer and the screen.*

The Pi has to compress three cameras at once, and that's a lot to ask of such a small computer. With the wrist cameras at 720p it reached 85 °C and the head camera started to lose frames. At 640×480 it runs steadily, so that's what we record.

## One button

The people who wear the kit are not engineers, and their eyes and hands are busy. So the box has one button, and it answers with lights and sound. Green means ready and blinking red means recording. It beeps once when a recording starts and twice when it stops, so you never have to look down.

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

*The flow charts we drew for the beta, from power on to power off. Use the arrows to move between them and click one to enlarge it. The beta checked its connection before recording. Today it records with or without a network.*

## Never losing a recording

Wi-Fi drops and batteries run out, and nobody wants to redo an hour of work because of it. So the box never keeps a recording as one big file. It cuts it into one-minute clips and uploads each one while the next is being recorded.

{{< image_center src="assets/clip_timeline.svg" alt="Timeline of a recording from 10:00:20 to 10:03:40, cut into four clips at each full minute. Each clip is uploaded right after it ends, and after the fourth the cloud stitches and processes the recording" width="900" >}}

*A recording of a bit over three minutes. Each clip goes up as soon as it is finished.*

If the Wi-Fi drops, the clips wait on the SSD and go up when it comes back. If the battery dies, the box finds the clips it hadn't sent the next time it starts. The most you can lose is the minute you were in.

## From clips to training data

Once the last clip is in, the cloud joins them back into one recording, lines up the cameras and finds the hands in every frame. From the dashboard you can then trim it, add notes and export it.

We used recordings like these to train a [world model of hand manipulation](/posts/hand-world-model/), which you can steer with a keyboard.

<script>
// The clips behave like GIFs: they load and play when on screen and stop when off screen. A click pauses them.
document.querySelectorAll('.loop-clip').forEach(function (v) {
  var stopped = false;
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
});
</script>

## Credits

<span style="color: grey;">Built at OMGrab by Hendrik Chiche, Antoine Jamme and Isaac Neal. The head camera is a [Luxonis OAK-D](https://shop.luxonis.com). Hand tracking uses [MediaPipe Hands](https://arxiv.org/abs/2006.10214) and [WiLoR](https://arxiv.org/abs/2409.12259).</span>
