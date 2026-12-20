# SOTKAI PDF

[Русский](README.md) · **English**

I built this to send several photos of a document as one PDF from my phone. The browser processes the images on the device without uploading them.

**[Open the converter](https://sotkai.github.io/image-to-pdf/)** · [Download for offline use](https://github.com/sotkai/image-to-pdf/archive/refs/heads/main.zip)

## Make a PDF

The interface is in Russian. I’ve included the button labels below.

1. Click **Выбрать файлы** to select images, or drop them on the page.
2. Use ↑ and ↓ to reorder pages and ↻ to rotate a photo by 90°. Click a filename to preview the page with its margins.
3. Enter a filename. For printing, try A4 with automatic orientation. Choose **По изображению** to match each page to its image.
4. Keep **Один PDF из всех изображений** for one document or choose **Отдельный PDF для каждого** for separate files. Click **Создать PDF**.

On an iPhone or iPad, open the [converter in Safari](https://sotkai.github.io/image-to-pdf/). If **Поделиться / сохранить** is available, tap it and choose **Save to Files**. You can also tap **Открыть PDF** and save from the browser. The HTML preview in Files may leave the buttons inactive.

## Size and quality

I usually choose JPEG 82% for photos. For small print or drawings, the lossless option keeps the decoded pixels at full resolution. This can produce much larger files. JPEG mode reduces the dimensions of large photos on iPhone and iPad.

The converter accepts JPG, PNG, WebP and other formats your browser can open. HEIC support varies. GIFs use one frame and transparent areas become white. Text remains part of the image.

## Offline use

Unzip the download and open [index.html](index.html) in a browser with JavaScript enabled. The file contains the entire converter.

## Licence

I allow personal, non-commercial use and private changes to the converter. Commercial use and redistribution require my written permission. Your photos and the PDFs you create are outside the scope of these terms. [Full licence](LICENSE)
