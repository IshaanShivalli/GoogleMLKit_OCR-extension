# GoogleMLKitOCR – ML Kit OCR Extension for MIT App Inventor

An offline, on-device Optical Character Recognition (OCR) extension for **MIT App Inventor 2**, powered by **Google ML Kit Text Recognition v2 (Latin script)** and built with **Rush 2.1.2**.

No cloud APIs, no internet connection, and no paid services required.

---

## Key Features

- **100% On-Device OCR:** Uses `com.google.android.gms:play-services-mlkit-text-recognition:19.0.2` (Google Play services Latin script model).
- **Asynchronous Execution:** Loads images and runs ML Kit off the UI thread so your app stays responsive.
- **Robust Image Loading:** Supports plain file paths, app assets (`//filename.png` and `file:///android_asset/filename.png`), `file://` URIs, `content://` URIs (via `ContentResolver`), Camera component outputs, and ImagePicker/gallery outputs.
- **EXIF Orientation & Memory Safety:** Automatically rotates images according to EXIF metadata, downsamples oversized images (max dimension `2048px`) to prevent out-of-memory crashes, closes all streams, and recycles bitmaps promptly.
- **Structured JSON Output:** Preserves the ML Kit `Text → TextBlock → Line → Element` hierarchy with bounding boxes (no fabricated confidence scores).
- **Line Filtering:** Post‑process recognized lines to remove very short/long lines and merge nearby ones, smoothing out detection randomness.
- **Recognizer Mode Control:** Switch between `ACCURATE` and `FAST` ML Kit text‑recognition presets.
- **Safe Lifecycle & Concurrency:** Prevents overlapping requests, guarantees a single completion callback per request, defers recognizer closing until in-flight inference finishes, and cleans up on screen destroy.

---

## Dependencies

Configured in `rush.yml`:

```yaml
dependencies:
- com.google.android.gms:play-services-mlkit-text-recognition:19.0.2
```

> **Important:** Because this extension ships Android AARs (native libraries and bundled model assets), **you must test it in a compiled Android APK** (Build → Android App (.apk)). The MIT AI2 Companion app cannot load extensions that ship AARs.

---

## Installation

1. In MIT App Inventor, open your project.
2. In the **Palette** on the left, scroll to **Extension** → click **Import extension**.
3. Select the generated `.aix` file from `out/com.ishaan.mlkitocr.aix`.
4. Drag **GoogleMLKitOCR** from the Extension palette onto your Screen (it is a non‑visible component).

---

## Blocks Reference

### Properties (Read‑Only)

| Property | Type | Description |
|---|---|---|
| `IsProcessing` | Boolean | `true` while an OCR request is running. |
| `LastRecognizedText` | Text | Full text from the most recent successful OCR request. |
| `LastError` | Text | Error code and message from the most recent failure, or empty string. |
| `RecognitionTime` | Number | Processing time in milliseconds for the last OCR request. |
| `RecognizedBlockCount` | Number | Number of text blocks detected in the last result. |
| `RecognizedLineCount` | Number | Number of text lines detected in the last result. |

### Methods

| Method | Parameters | Return | Description |
|---|---|---|---|
| `RecognizeText` | `imagePath` (Text) | — | Runs OCR on a file path or URI. |
| `RecognizeTextFromUri` | `imageUri` (Text) | — | Runs OCR on an Android `content://` URI, `file://` URI, or app asset path (`file:///android_asset/...` or `//...`). |
| `RecognizeTextFromCamera` | `imagePath` (Text) | — | Runs OCR on a camera‑captured image path. |
| `RecognizeTextFromGallery` | `imagePath` (Text) | — | Runs OCR on a gallery‑selected file path or `content://` URI. |
| `GetLastRecognizedText` | — | Text | Returns the full extracted text. |
| `GetRecognizedLines` | — | Text (JSON Array) | Returns individual lines as a JSON array of strings. |
| `GetRecognizedBlocks` | — | Text (JSON Array) | Returns structured text blocks (with lines, elements, and bounding boxes). |
| `GetRecognitionResultJSON` | — | Text (JSON Object) | Returns the complete recognition result JSON. |
| `CancelRecognition` | — | — | Requests cancellation of an in‑progress OCR operation. |
| `ClearResults` | — | — | Clears stored text, JSON results, counts, and error state. |
| `ReleaseResources` | — | — | Closes the ML Kit recognizer and releases resources safely. |
| `SetTextRecognizerOptions` | `mode` (Text) | — | Retained for compatibility. ML Kit Text Recognition v2 (Latin) uses a single default on-device model. |
| `FilterLines` | `minLineLength` (Number), `maxLineLength` (Number), `mergeThreshold` (Number) | — | Run **after** `OnOCRCompleted`. `minLineLength`/`maxLineLength` are in **characters** (`0` = no limit). `mergeThreshold` is vertical distance in **pixels** to merge lines onto the same row (`0` = no merge). Updates `LastRecognizedText`, `GetRecognizedLines`, and `RecognizedLineCount`. |

### Events

| Event | Parameters | Description |
|---|---|---|
| `OnOCRStarted` | — | Fired when OCR processing begins. |
| `OnTextRecognized` | `fullText` (Text) | Fired when OCR succeeds with the extracted text. |
| `OnOCRCompleted` | `fullText` (Text), `processingTime` (Number) | Fired when OCR finishes, with elapsed milliseconds. |
| `OnOCRFailed` | `errorCode` (Text), `errorMessage` (Text) | Fired when OCR fails or is cancelled. |
| `OnRecognitionProgress` | `status` (Text) | Status updates during loading and recognition. |

### Error Codes

- `INVALID_IMAGE_PATH`
- `INVALID_IMAGE_URI`
- `IMAGE_NOT_FOUND`
- `IMAGE_DECODE_FAILED`
- `UNSUPPORTED_IMAGE`
- `OCR_INITIALIZATION_FAILED`
- `OCR_PROCESSING_FAILED`
- `OCR_CANCELLED`
- `RESOURCE_RELEASED`
- `UNKNOWN_ERROR`

---

## MIT App Inventor Block Examples

### Camera Integration

```text
When Button_Scan.Click
    call Camera1.TakePicture

When Camera1.AfterPicture(image)
    call GoogleMLKitOCR1.RecognizeTextFromCamera(image)
```

### Gallery / ImagePicker Integration

```text
When ImagePicker1.AfterPicking
    call GoogleMLKitOCR1.RecognizeTextFromGallery(ImagePicker1.Selection)
```

### Asset Image Integration

```text
When Button_Scan.Click
    call GoogleMLKitOCR1.RecognizeTextFromUri(File1.MakeFullPath(FileScope.Asset, "ChessMoves1.png"))
```

You can also pass the App Inventor asset shorthand directly:

```text
When Button_Scan.Click
    call GoogleMLKitOCR1.RecognizeText("//ChessMoves1.png")
```

### Setting Recognizer Mode

```text
When Button_SetMode.Click
    call GoogleMLKitOCR1.SetTextRecognizerOptions("accurate")
```

### Filtering Lines

Call `FilterLines` **after** `OnOCRCompleted`, then read the updated result from `LastRecognizedText`, `GetRecognizedLines`, or `RecognizedLineCount`.

```text
; Remove lines shorter than 2 characters or longer than 120 characters (0 = no limit),
; and merge lines whose vertical centers are within 15 pixels onto the same row (0 = no merge).
When GoogleMLKitOCR1.OnOCRCompleted(fullText, processingTime)
    call GoogleMLKitOCR1.FilterLines(2, 120, 15)
    set TextBox_Result.Text to GoogleMLKitOCR1.LastRecognizedText
```

### Handling OCR Events

```text
When GoogleMLKitOCR1.OnOCRStarted
    set Label_Status.Text to "Reading image..."

When GoogleMLKitOCR1.OnRecognitionProgress(status)
    set Label_Status.Text to status

When GoogleMLKitOCR1.OnTextRecognized(fullText)
    set TextBox_Result.Text to fullText

When GoogleMLKitOCR1.OnOCRCompleted(fullText, processingTime)
    set Label_Status.Text to join("Done in ", processingTime, " ms")

When GoogleMLKitOCR1.OnOCRFailed(errorCode, errorMessage)
    set Label_Status.Text to join(errorCode, ": ", errorMessage)
```

---

## JSON Result Format

```json
{
  "success": true,
  "fullText": "Chapter 1: Introduction",
  "blockCount": 1,
  "lineCount": 1,
  "processingTime": 245,
  "blocks": [
    {
      "text": "Chapter 1: Introduction",
      "boundingBox": { "left": 12, "top": 20, "right": 340, "bottom": 62 },
      "lines": [
        {
          "text": "Chapter 1: Introduction",
          "boundingBox": { "left": 12, "top": 20, "right": 340, "bottom": 62 },
          "elements": [
            {
              "text": "Chapter",
              "boundingBox": { "left": 12, "top": 20, "right": 110, "bottom": 62 }
            }
          ]
        }
      ]
    }
  ]
}
```


## Troubleshooting

1. **Extension doesn't work in MIT AI2 Companion:**  
   Expected behavior for AAR‑based extensions. Build and install the `.apk` to test.
2. **`IMAGE_NOT_FOUND` or `INVALID_IMAGE_URI`:**  
   Ensure the path returned by `Camera1.AfterPicture` or `ImagePicker1.Selection` is passed directly without modifying it.
3. **`OCR_PROCESSING_FAILED` (request already in progress):**  
   Wait for `OnOCRCompleted`/`OnOCRFailed` or call `CancelRecognition()` before starting a new request.
4. **Slow first recognition:**  
   The first call lazily initializes the ML Kit recognizer. Subsequent calls reuse the same client and are much faster.