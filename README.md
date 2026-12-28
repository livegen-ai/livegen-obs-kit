# LiveGen OBS Kit

[LiveGen](https://livegen.ai/) · [OBS capture guide](https://livegen.ai/guides/obs-live-face-swap) · [Chat setup](https://livegen.ai/guides/twitch-kick-live-face-swap) · [Delulu comparison](https://livegen.ai/alternatives/delulu)

A starter scene, filter recipes and viewer commands for streamers. Use Issues for public bug reports and feature requests. Keep account and security questions private.

## First rehearsal

1. Export your current OBS scene collection as a backup. Use a 1920 × 1080 base canvas for this layout. Download the raw [starter JSON](templates/obs-scene-starter.json), choose **Scene Collection → Import**, add the file, import it and switch to **LiveGen Starter**. Use a fresh collection name if you already have one.
2. Expect a dark background. Capture and chat start hidden to protect your desktop. Add your gameplay or presentation above the locked background and below the other two layers.
3. Open LiveGen in its own browser window, start the visual output and leave the window visible. In **LiveGen output → Properties**, select that specific window. Reveal the source with the eye icon. Crop browser controls and inspect every corner before going live. Avoid capturing your whole desktop.
4. Source types vary by operating system. If the window source is unavailable, replace it with Window Capture on Windows, macOS Screen Capture in window mode on recent Macs, or the window picker via PipeWire on Wayland. Grant screen capture access if prompted. Use **Transform → Edit Transform**, top-left position 48,54 and scale to inner bounds 1280 × 720.
5. If you have a dedicated web output link you can use a Browser Source instead of window capture. A normal signed-in tab may not share its session with OBS. For **Chat**, replace about:blank with your private overlay URL, then reveal it. Set the viewport to 480 × 972 at 1392,54. Install OBS Browser Source support if missing. Never publish an edited collection containing real URLs.
6. Add one microphone input. Record a private test, clap once, speak and switch looks. In **Settings → Stream** select Twitch, Kick or YouTube as available, or use the server and key from your platform dashboard. Connect privately. Check the platform preview and audio meters before broadcasting.

## Build a viewer menu

[JSON pack](templates/streamer-chat-look-pack.json) · [CSV worksheet](templates/streamer-chat-look-pack.csv) · [Filter chain](templates/obs-webcam-filter-chain.md)

The pack is a planning sheet with 20 ideas across five themes. Choose a few, create authorized references and assign the matching keyword in your look menu. Type `!look toast` in a connected test chat. If using numbered slots, replace the keyword with the assigned number. Keep a moderator ready to clear the queue with `!look off`.

Start with free commands. Where supported, map the same look to a Twitch Channel Points reward, a Bits trigger or a KICKs event. On YouTube, take a chat vote and trigger the winner manually if needed. Durations, cooldowns and reward amounts are examples. Configure each integration separately and test one trigger per look before accepting paid events. The files do not install a bot or configure billing.

## Troubleshooting

| Symptom | First checks |
|---|---|
| Black frame | Check the eye icon and chosen window. Restore minimized windows. Try a different capture method and confirm OS screen recording access. |
| Browser controls visible | Hold Alt on Windows or Option on macOS and drag a source edge. Check the crop again after resizing. |
| Lips lag audio | Measure a local clap recording frame by frame. If sound leads by three frames at 30 FPS, add 100 ms to the mic sync offset in Advanced Audio Properties. If video leads, delay video with Render Delay. Retest before adding more. |
| Camera unavailable | Close meeting apps. Deactivate any OBS camera source using the same device. Let LiveGen own the camera and capture its window. Avoid feeding OBS Virtual Camera back into its own scene. |
| Echo | Mute duplicate desktop or browser audio paths. Monitor through headphones. |

Use your own likeness, original characters or authorized references. Never use a real person's likeness without explicit consent. [Privacy](https://livegen.ai/privacy) · [Terms](https://livegen.ai/terms) · [Private reports](SECURITY.md) · support@livegen.ai · [MIT](LICENSE)
