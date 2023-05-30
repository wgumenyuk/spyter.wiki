Spyter is a modern, audio-focused YouTube crawler for Node.js. It allows you to easily search YouTube and retrieve information about playlists and videos.

- Modern and consistent API
- Performant
- No dependencies

## Overview
- [Installation](#installation)
- [Quick Start](#quick-start)
- [API](https://github.com/wgumenyuk/spyter/wiki/API)
    - [Usage with *discord.js*](https://github.com/wgumenyuk/spyter/wiki/Usage-with-discord.js)
- [Links](#links)
- [License](#license)

## Installation
**Node.js v18.0.0 or newer is required.**

```sh-session
$ npm install spyter
```

## Quick Start
```ts
import * as spyter from "spyter";

const video = await spyter.getVideo(
    "https://www.youtube.com/watch?v=ryT-ltTDCko"
);

/*
    {
        id: "ryT-ltTDCko",
        url: "https://www.youtube.com/watch?v=ryT-ltTDCko",
        title: "Prince - Purple Rain (Live At Paisley Park, 1999)",
        channelUrl: "https://www.youtube.com/channel/UCk3ZjUeo6rwtXVdvelevVag",
        channelName: "princevevo",
        thumbnails: [ ... ],
        duration: 696,
        isLive: false,
        formats: [ ... ]
    }
*/
```

### Usage with CommonJS
```js
const spyter = require("spyter");
```

## Links
- [Documentation](https://github.com/wgumenyuk/spyter/wiki)
- [GitHub](https://github.com/wgumenyuk/spyter)
- [NPM](https://npmjs.com/package/spyter)

## License
[![license](https://img.shields.io/github/license/wgumenyuk/spyter?label=License&style=flat-square)](https://github.com/wgumenyuk/spyter/blob/main/LICENCE)