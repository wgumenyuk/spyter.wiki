Spyter provides a modern and consistent API. It allows you to easily search on YouTube and retrieve information about videos and playlists.

# Videos
### `isVideoUrl(url)`
Checks whether a URL matches the format of a video URL on YouTube.

| Parameter | Type | Optional | Default | Description |
|---|---|---|---|---|
| `url` | `unknown` | ❌ |  | Video URL. |

**Returns:** <pre>boolean</pre>

<br/>

### `getVideoMeta(url, [options])`
Gets the metadata of a video.

| Parameter | Type | Optional | Default | Description |
|---|---|---|---|---|
| `url` | `string` | ❌ |  | Video URL. |
| `options` | [`VideoOptions`](#videooptions) | ✔️ | See [`VideoOptions`](#videooptions). | Video retrieval options. |

**Returns:** <pre>Promise&lt;<a href="#videometa">VideoMeta</a>&gt;</pre>

<br/>

### `getVideoFormats(url, [options])`
Gets the audio formats of a video.

| Parameter | Type | Optional | Default | Description |
|---|---|---|---|---|
| `url` | `string` | ❌ |  | Video URL. |
| `options` | [`VideoOptions`](#videooptions) | ✔️ | See [`VideoOptions`](#videooptions). | Video retrieval options. |

**Returns:** <pre>Promise&lt;<a href="#format">Format</a>[]&gt;</pre>

<br/>

### `getVideo(url, [options])`
Gets the metadata and audio formats of a video.

| Parameter | Type | Optional | Default | Description |
|---|---|---|---|---|
| `url` | `string` | ❌ |  | Video URL. |
| `options` | [`VideoOptions`](#videooptions) | ✔️ | See [`VideoOptions`](#videooptions). | Video retrieval options. |

**Returns:** <pre>Promise&lt;<a href="#video">Video</a>&gt;</pre>

<br/>

# Playlists
### `isPlaylistUrl(url)`
Checks whether a URL matches the format of a playlist URL on YouTube.

| Parameter | Type | Optional | Default | Description |
|---|---|---|---|---|
| `url` | `unknown` | ❌ |  | Playlist URL. |

**Returns:** <pre>boolean</pre>

<br/>

### `getPlaylist(url, [options])`
Retrieves information about a playlist on YouTube.

| Parameter | Type | Optional | Default | Description |
|---|---|---|---|---|
| `url` | `string` | ❌ |  | Playlist URL. |
| `options` | [`PlaylistOptions`](#playlistoptions) | ✔️ | See [`PlaylistOptions`](#playlistoptions). | Playlist retrieval options. |

**Returns:** <pre>Promise&lt;<a href="#playlist">Playlist</a>&gt;</pre>

<br/>

# Search
### `search(query, [options])`
Performs a search on YouTube.

| Parameter | Type | Optional | Default | Description |
|---|---|---|---|---|
| `url` | `string` | ❌ |  | Playlist URL. |
| `options` | [`SearchOptions`](#searchoptions) | ✔️ | See [`SearchOptions`](#searchoptions). | Search options. |

**Returns:** <pre>Promise&lt;<a href="#videometa">VideoMeta</a>[]&gt;</pre>

<br/>

# Types
### `VideoOptions`
Video retrieval options.

| Property | Type | Default | Description |
|---|---|---|---|
|`language?`|`string`|`en`|[ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1_codes) language code (e.g., `en`, `de`).|
|`region?`|`string`|`US`|[ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) region code (e.g., `US`, `DE`).|

<br/>

### `PlaylistOptions`
Playlist retrieval options.

| Property | Type | Default | Description |
|---|---|---|---|
|`maxPages?`|`number`|`1`|Maximum number of pages to retrieve.|
|`maxVideos?`|`number`|`100`|Maximum number of videos to retrieve.|
|`language?`|`string`|`en`|[ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1_codes) language code (e.g., `en`, `de`).|
|`region?`|`string`|`US`|[ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) region code (e.g., `US`, `DE`).|

<br/>

### `SearchOptions`
Search options.

| Property | Type | Default | Description |
|---|---|---|---|
|`maxVideos?`|`number`|`1`|Maximum number of videos to retrieve.|
|`language?`|`string`|`en`|[ISO 639-1](https://en.wikipedia.org/wiki/ISO_639-1_codes) language code (e.g., `en`, `de`).|
|`region?`|`string`|`US`|[ISO 3166-2](https://en.wikipedia.org/wiki/ISO_3166-2) region code (e.g., `US`, `DE`).|

<br/>

### `Video`
Video.

| Property | Type | Description |
|---|---|---|
| `id` | `string` | Video ID. |
| `url` | `string` | Video URL. |
| `title` | `string` | Video title. |
| `channelUrl` | `string` | Channel URL. |
| `channelName` | `string` | Channel name. |
| `thumbnails` | [`Thumbnail[]`](#thumbnail) | List of available thumbnails. |
| `duration` | `number` | Duration in seconds. If the video is live, `duration` will be `Infinity`. |
| `isLive` | `boolean` | Whether a video is a livestream or not. |
| `formats` | [`Format[]`](#format) | List of available audio formats. |

> ⚠️ **Note:** `formats` is filled with available audio formats only when using the [`getVideo()`](#getvideourl-options) or [`getVideoFormats()`](#getvideoformatsurl-options) methods.

<br/>

### `VideoMeta`
See [`Video`](#video), except without `formats`.

<br/>

### `Playlist`
Playlist.

| Property | Type | Description |
|---|---|---|
|`id`|`string`|Playlist ID.|
|`url`|`string`|Playlist URL.|
|`title`|`string`|Playlist title.|
|`channelUrl`|`string`|Channel URL of the playlist owner.|
|`channelName`|`string`|Channel name of the playlist owner.|
|`thumbnails`|[`Thumbnail[]`](#thumbnail)|List of available thumbnails.|
|`videos`|[`VideoMeta[]`](#videometa)|List of videos from the playlist.|

<br/>

### `Format`
Audio format.

| Property | Type | Description |
|---|---|---|
| `url` | `string` | Audio format URL. |
| `itag` | `number` | Format code. See this [gist](https://gist.github.com/AgentOak/34d47c65b1d28829bb17c24c04a0096f) for more information. |
| `mimeType` | `string` | MIME type. |
| `codec` | `string` | Audio codec. |
| `bitrate` | `number` | Audio bitrate. |
| `isLive?` | `boolean` | Whether the format is a live format or not. |

> ⚠️ **Note:** Livestreams can only be played via formats that have the `isLive` property, otherwise you will only get a small portion of the audio.

<br/>

### `Thumbnail`
Video thumbnail.

| Property | Type | Description |
|---|---|---|
| `url` | `string` | Thumbnail URL. |
| `width` | `number` | Width in `px`. |
| `height` | `number` | Height in `px`. |

<br/>