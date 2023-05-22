Unlike other packages, Spyter **does not** create readable streams that can be directly passed to *discord.js*.
The recommended way to use Spyter with *discord.js* is to use a custom `FFmpeg` stream from [`prism-media`](https://npmjs.com/package/prism-media).

# Example
```ts
import spyter from "spyter";
import { joinVoiceChannel, createAudioPlayer, createAudioResource } from "@discordjs/voice";
import { FFmpeg } from "prism-media";

const connection = joinVoiceChannel(...);

const audioPlayer = createAudioPlayer();
connection.subscribe(audioPlayer);

// Prince - Purple Rain (Live At Paisley Park, 1999)
const formats = await spyter.getVideoFormats("https://www.youtube.com/watch?v=ryT-ltTDCko");

const stream = new FFmpeg({
    args: [
        "-i", formats[formats.length - 1].url,
        "-analyzeduration", "0",
        "-loglevel", "0",
        "-f", "opus",
        "-acodec", "libopus",
        "-ar", "48000",
        "-ac", "2",
        "-reconnect", "1"
        "-reconnect_streamed", "1",
        "-reconnect_delay_max", "5"
    ],
    shell: false
});

const resource = createAudioResource(ffmpeg);
audioPlayer.play(resource);
```

# Resources
- [`prism-media` documentation](https://amishshah.github.io/prism-media/)
