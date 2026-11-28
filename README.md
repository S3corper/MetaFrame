# MetaFrame

**Keep the moment. Keep the story.**

A hand-drawn editorial photo and video metadata editor. Import an image to edit its capture date/time and GPS, or extract a video frame with its original metadata. Everything stays on your device.

## Use it

Serve this repository with any static HTTPS host, or run:

```sh
python3 -m http.server 4173
```

Then open http://localhost:4173. No package installation or build step is required. `index.html` contains the website’s HTML, CSS, JavaScript, original SVG illustrations, fonts, and demo clip. First-party application code is readable inside its module script; the WebAssembly wrapper is third-party generated code.

1. Choose a photo or video, or try the illustrated video demo.
2. For a photo, edit its date/time and GPS directly; video controls are hidden. For a video, hover for a thumbnail, drag to select a frame, or enter seconds and use **Jump to** (Enter also works). Use **−0.1 s** and **+0.1 s** for fine adjustments.
3. Review or manually change the recording date/time and GPS.
4. Choose a filename, JPEG or HEIC (`.HEIC`), and quality, then export.

Common MP4/QuickTime recording dates, Apple keyed tags, legacy GPS, and 3GPP location metadata are supported. Google Takeout JSON can supply or override missing dates/GPS. GPS can be removed before export. The image uses the video’s original resolution.

## Recording time, never download time

MetaFrame does not use the downloaded file’s modification date. It reads embedded recording metadata or a Google Takeout sidecar. Dates display in the **GPS location’s local timezone**, with daylight saving at the capture date. Untouched dates keep their original stored values, offsets and precision. Explicit date/time or timezone edits embed the displayed local time and UTC offset. Use the timezone selector to correct the automatic timezone. Without GPS, the file’s recorded offset is preserved; when neither is available, the time stays as stored. The original recording timestamp is the default; an optional checkbox adds the selected frame’s offset.

For edited or transcoded videos, verify that the embedded container creation date still reflects the original recording time. Missing metadata stays blank and can be entered manually.

## Image imports

The importer detects photos and videos from their file contents. JPEG, PNG, WebP, AVIF, GIF and BMP previews use the browser; HEIC uses native decoding when available and a local WebAssembly decoder otherwise. Other image formats depend on browser decoding support. Images show a static preview plus capture date/time, GPS, filename and export settings, with no timeline, playback or video-offset option. Export JPEG or uppercase `.HEIC` at the image’s displayed, orientation-corrected resolution.

Original EXIF capture dates and GPS are read from common photo containers. Explicit offsets preserve the capture instant while GPS determines the displayed local timezone. When EXIF has no offset but GPS exists, its time is treated as camera-local in that timezone. Without GPS or a recorded offset, it is labelled **AS STORED** and exported without inventing a timezone. Missing capture dates remain blank; file-download dates are never substituted.

## Playback and timeline preview

Video playback includes sound by default; **Sound on/off** toggles mute. The timeline shows a small thumbnail and timestamp on hover, keyboard focus and touch scrubbing. A separate silent decoder prepares previews locally without interrupting playback or changing the selected frame. Thumbnails load on demand and use a small bounded memory cache.

**Jump to** is an explicit button: enter seconds, then click it or press Enter. The ±0.1-second buttons accumulate repeated clicks even while earlier frames are still decoding.

## Copy GPS from another media file

Choose **Copy GPS from media** in Location, then select a photo or video. MetaFrame copies only validated latitude and longitude; the current recording date, selected frame and source video stay unchanged. If the selected file has no usable GPS, an error appears and the current coordinates are kept. Common JPEG, PNG, WebP, TIFF and HEIC/HEIF EXIF and MP4/MOV GPS are supported.

Playback and seeking are coordinated: rapid timeline changes settle at the latest requested time, and export waits for a decoded frame. HEIC downloads use the uppercase `.HEIC` extension.

## JPEG and HEIC

Both formats contain EXIF recording time and GPS when provided. JPEG encoding is native to the browser. HEIC import/export downloads pinned, SHA-256-verified WebAssembly codecs from jsDelivr when needed and runs them locally in workers. The codec download sends no video, frame or metadata. HEIC therefore needs an internet connection when a codec download is required.

The HEIC encoder is @pbk20191/icodec 0.9.3 (libheif + x265). Its pinned binary hash is `eff631d18612e715b027943a72aad8a1a9b51e11fea1f1abcb3720f62a38236c`. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for notices, licenses and upstream source.

## Limits and privacy

- Video codec support depends on your browser; HEVC may need a compatible browser/device.
- Seeking is approximate, not guaranteed frame-index accuracy.
- Timed GPS tracks, proprietary camera metadata, HDR preservation, batch export and cloud storage are not implemented.
- Exports are 8-bit browser-rendered images; HDR may be tone-mapped to SDR.
- HEIC can take time on large frames. Exports above 40 megapixels are rejected and HEIC jobs time out after three minutes.
- Takeout `(0, 0)` coordinates are treated as an absent placeholder; that point can still be entered manually.
- Some image viewers expose fewer EXIF fields than others.
- Closing or reloading clears editing state. Source videos are unchanged.
- There are no uploads, accounts, analytics, or cloud media storage.

## Verification

The implementation was checked in Chrome at desktop, tablet and narrow mobile sizes. JPEG and HEIC metadata were independently read with ExifTool; HEIC also decoded with macOS image tools. The modular-source tests cover recording date preservation, absence of download-date fallback, keyed QuickTime metadata, Takeout precedence, filename validation, malformed boxes, and EXIF roundtrips.

### Local time and timezone accuracy

Timezone lookup runs on-device with @photostructure/tz-lookup 11.8.0. Its compact boundaries are approximate; verify media taken near timezone borders and use the timezone selector when needed. **Closest city** shows the automatic timezone derived from GPS and updates when coordinates or capture date change. Select a city to keep its timezone fixed while editing location and date; select **Automatic** to resume following GPS or the stored timezone. The timezone name and UTC offset use the capture date’s daylight saving rules. The [GeoNames](https://www.geonames.org/export/) city catalog is bundled and searched in your browser. Invalid times during the spring clock change are rejected; repeated fall-back times preserve the imported offset when available, otherwise the earlier occurrence is used. Changing GPS re-displays the same capture instant when known.

## Preserve original metadata

Photo imports default to **Original**. With no date/GPS/quality changes, saving or renaming keeps the complete source file byte-for-byte, including camera/lens information and all other metadata (HEIC downloads use `.HEIC`). JPEG/HEIC metadata-only edits retain the compressed image data. Only explicitly edited date/time/timezone or GPS fields are replaced; GPS-driven local-time display alone does not rewrite an original timestamp. Restore returns date/GPS to the imported values.

Camera/lens EXIF, serial numbers, exposure settings, notes, copyright and opaque MakerNotes are retained. EXIF payload offsets and byte order are preserved. Format conversion/quality changes retain EXIF while updating orientation/dimensions and dropping stale thumbnail references. Metadata-only JPEG edits retain other JPEG application blocks; edited standard EXIF/XMP date/GPS duplicates are cleared. Original formats other than JPEG/HEIC can be saved untouched; choose JPEG or HEIC to edit their metadata or quality. Very large EXIF blocks that exceed JPEG limits fail explicitly. Manufacturer-private location fields may remain in opaque MakerNotes; Remove GPS clears standard EXIF/XMP GPS and is not a forensic scrubber. Container-specific color/HDR metadata may not transfer across reencoding or format changes.
