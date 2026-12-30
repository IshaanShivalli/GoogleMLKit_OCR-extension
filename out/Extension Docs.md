# GoogleMLKitOCR

<p>Google ML Kit OCR - Offline, on-device OCR extension powered by Google ML Kit Text Recognition v2 (Latin script). Extracts text, lines, blocks, and structured JSON from camera photos, gallery images, file paths, and content URIs.</p>

## Events

### OnOCRStarted()

Triggered when OCR image processing begins.

### OnTextRecognized(fullText)

Triggered when OCR completes successfully with the extracted text.

| Parameter | Type |
|---|---|
| fullText | text |

### OnOCRCompleted(fullText, processingTime)

Triggered when OCR processing finishes, including total processing time in milliseconds.

| Parameter | Type |
|---|---|
| fullText | text |
| processingTime | number |

### OnOCRFailed(errorCode, errorMessage)

Triggered when OCR fails with an error code and descriptive message.

| Parameter | Type |
|---|---|
| errorCode | text |
| errorMessage | text |

### OnRecognitionProgress(status)

Provides status updates during OCR processing.

| Parameter | Type |
|---|---|
| status | text |

## Methods

### RecognizeText(imagePath)

Performs on-device OCR on the image at the given file path or URI.

| Parameter | Type |
|---|---|
| imagePath | text |

### RecognizeTextFromUri(imageUri)

Performs on-device OCR on the image referenced by an Android content URI.

| Parameter | Type |
|---|---|
| imageUri | text |

### RecognizeTextFromCamera(imagePath)

Performs on-device OCR on a camera-captured image path.

| Parameter | Type |
|---|---|
| imagePath | text |

### RecognizeTextFromGallery(imagePath)

Performs on-device OCR on an image path or content URI selected from the gallery.

| Parameter | Type |
|---|---|
| imagePath | text |

### GetLastRecognizedText()

Returns the complete text from the most recent successful OCR request.

Returns `text`.

### GetRecognizedLines()

Returns the recognized lines from the most recent OCR result as a JSON array.

Returns `text`.

### GetRecognizedBlocks()

Returns the structured text blocks from the most recent OCR result as a JSON array.

Returns `text`.

### GetRecognitionResultJSON()

Returns the complete structured OCR result as a JSON object string.

Returns `text`.

### CancelRecognition()

Requests cancellation of any pending or running OCR operation.

### ClearResults()

Clears all previously stored OCR results and error state.

### ReleaseResources()

Releases the OCR recognizer and associated resources safely.

### SetTextRecognizerOptions(mode)

Retained for compatibility. ML Kit Text Recognition v2 (Latin) uses a single default on-device model, so this setting does not change recognition behavior.

| Parameter | Type |
|---|---|
| mode | text |

### FilterLines(minLineLength, maxLineLength, mergeThreshold)

Run AFTER OnOCRCompleted. Filters and optionally merges lines from the last OCR result. minLineLength and maxLineLength are in CHARACTERS (0 = no limit). mergeThreshold is vertical distance in PIXELS to merge nearby lines onto the same row (0 = no merging). Updates LastRecognizedText, GetRecognizedLines, and RecognizedLineCount.

| Parameter | Type |
|---|---|
| minLineLength | number |
| maxLineLength | number |
| mergeThreshold | number |

## Properties

### IsProcessing

Returns true while an OCR recognition request is currently running.

`boolean`, read-only.

### LastRecognizedText

Returns the full text extracted by the most recent successful OCR request.

`text`, read-only.

### LastError

Returns the error message from the most recent failed OCR request, or empty string if none.

`text`, read-only.

### RecognitionTime

Returns the processing time in milliseconds for the most recent OCR request.

`number`, read-only.

### RecognizedBlockCount

Returns the number of text blocks detected in the most recent OCR result.

`number`, read-only.

### RecognizedLineCount

Returns the number of text lines detected in the most recent OCR result.

`number`, read-only.
