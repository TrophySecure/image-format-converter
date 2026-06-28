[Image Format Converter](https://apify.com/akash9078/image-format-converter?fpr=data)

## What is Image Format Converter?

**Image Format Converter** is an Apify Actor that converts images between formats (JPEG, PNG, WebP, AVIF, GIF, TIFF, BMP, HEIF) with quality control and compression optimization. It processes images from any public URL, making it ideal for web developers, photographers, digital asset managers, and e-commerce platforms requiring automated image processing pipelines.

Use cases include:

- **Web optimization** – Convert images to WebP or AVIF for faster page loads and reduced bandwidth
- **E-commerce** – Standardize product images to consistent formats across catalogs
- **Digital asset management** – Batch convert and optimize large image libraries
- **Content marketing** – Prepare images for blogs, social media, and publishing platforms
- **Photography workflows** – Convert RAW and high-quality formats for web delivery

## Features

| Feature | Description |
| --- | --- |
| **9 Output Formats** | JPEG, PNG, WebP, AVIF, GIF, TIFF, BMP, HEIF, and more |
| **Quality Control** | Adjustable quality (1-100) for lossy and lossless formats |
| **Compression Optimization** | Automatic ratio reporting and size optimization |
| **Google Drive Support** | Convert images from Google Drive files, Docs, Sheets, Slides |
| **Format Detection** | Automatic input format detection from MIME type and URL |
| **Retry Logic** | Built-in retry with exponential backoff for failed downloads |
| **Dimension Limits** | Supports images up to 10,000 x 10,000 pixels |
| **Size Limits** | Handles files up to 50MB |

### Supported Formats

| Format | Best Use Case | Lossy/Lossless | Compression |
| --- | --- | --- | --- |
| **WebP** | Web images, modern browsers | Both | Excellent |
| **AVIF** | Next-generation web, best compression | Both | Superior |
| **JPEG** | Photographs, universal compatibility | Lossy | Good |
| **PNG** | Transparency, logos, graphics | Lossless | Medium |
| **GIF** | Animated images | Lossless | Low |
| **TIFF** | Archival, print quality | Both | Variable |
| **BMP** | Uncompressed bitmap | Lossless | None |
| **HEIF** | Apple ecosystem, high efficiency | Both | Excellent |

---

## Quick Start

### 1. Provide Image URL

Enter the direct URL of any publicly accessible image.

### 2. Select Output Format

Choose your target format. **WebP** is recommended for web optimization.

### 3. Set Quality (Optional)

Adjust quality from 1-100. Default is 85, optimal for web delivery.

---

## Input Parameters

| Parameter | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `imageUrl` | string | Yes | – | Public URL of image to convert (max 50MB, max 10,000×10,000px) |
| `outputFormat` | string | Yes | `webp` | Target format: `jpeg`, `png`, `webp`, `gif`, `avif`, `tiff`, `bmp`, `heif` |
| `quality` | integer | No | `85` | Quality 1-100 (applies to lossy formats) |

### Example Input

```
{
  "imageUrl": "https://upload.wikimedia.org/wikipedia/commons/thumb/4/47/PNG_transparency_demonstration_1.png/640px-PNG_transparency_demonstration_1.png",
  "outputFormat": "webp",
  "quality": 85
}
```

---

## Output Data

Each conversion produces a result object with the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `originalUrl` | string | Source image URL |
| `outputUrl` | string | Converted image URL in Key-Value Store |
| `originalFilename` | string | Original file name |
| `outputFilename` | string | Converted file name |
| `originalFormat` | string | Detected input format (e.g., "JPEG") |
| `targetFormat` | string | Output format (e.g., "WEBP") |
| `originalSize` | integer | Original file size in bytes |
| `convertedSize` | integer | Converted file size in bytes |
| `compressionRatio` | string | Percentage size change (e.g., "25.00%") |
| `compressionSavings` | string | Human-readable savings (e.g., "0.59MB saved") |
| `status` | string | `success` or `error` |
| `processingTime` | integer | Processing time in milliseconds |
| `error` | string | Error message if conversion failed |

### Example Output (Success)

```
{
  "originalUrl": "https://example.com/photo.jpg",
  "originalFilename": "photo.jpg",
  "originalFormat": "JPEG",
  "targetFormat": "WEBP",
  "originalSize": 2457600,
  "convertedSize": 1843200,
  "compressionRatio": "25.00%",
  "compressionSavings": "0.59MB saved",
  "outputUrl": "https://api.apify.com/v2/key-value-stores/abc123/records/photo.webp",
  "outputFilename": "photo.webp",
  "status": "success",
  "processingTime": 1250
}
```

### Example Output (Error)

```
{
  "originalUrl": "https://example.com/broken-image.jpg",
  "status": "error",
  "error": "Failed to download image after 4 attempts: 404 Not Found",
  "processingTime": 0
}
```

---

## Pricing

**Pay-per-event (PPE)** pricing model – you only pay for successful conversions.

### Event Types

| Event | Price | Description |
| --- | --- | --- |
| `image-converted` | $0.01 | Successfully converted image |
| `image-download-failed` | $0.001 | Failed download attempt |

### Cost Examples

| Images Processed | Cost |
| --- | --- |
| 1 image | $0.01 |
| 100 images | $1.00 |
| 1,000 images | $10.00 |
| 10,000 images | $100.00 |

### Spending Controls

Set a maximum spending limit per run in Apify Console. The Actor automatically stops when the limit is reached.

---

## Integration

### REST API

```
curl -X POST "https://api.apify.com/v2/acts/apify~image-format-converter/run" \
  -H "Authorization: Bearer YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "imageUrl": "https://example.com/image.png",
    "outputFormat": "webp",
    "quality": 90
  }'
```

### JavaScript SDK

```
const { ApifyClient } = require('apify-client');

const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });

const run = await client.actor('apify~image-format-converter').call({
  imageUrl: 'https://example.com/image.png',
  outputFormat: 'webp',
  quality: 90,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient('YOUR_API_TOKEN')

run = client.actor('apify~image-format-converter').call(
    run_input={
        'imageUrl': 'https://example.com/image.png',
        'outputFormat': 'webp',
        'quality': 90
    }
)

items = client.dataset(run['defaultDatasetId']).list_items()
print(items)
```

---

## Technical Specifications

| Specification | Value |
| --- | --- |
| Maximum file size | 50 MB |
| Maximum dimensions | 10,000 × 10,000 pixels |
| Memory allocation | 128 MB – 256 MB |
| Timeout | 300 seconds |
| Retry attempts | 3 (exponential backoff) |

### Limitations

- Output to BMP format converts to PNG due to Sharp library constraints
- Google Drive integration exports Docs/Sheets/Slides as PDF

---

## Frequently Asked Questions

**Q: Which format should I use for web images?**
A: WebP offers the best balance of compression and compatibility. AVIF provides superior compression but has limited browser support.

**Q: What quality setting should I use?**
A: 80-90 is optimal for web images, balancing quality and file size. Use 95-100 for high-quality archival purposes.

**Q: Does the Actor charge for failed conversions?**
A: Yes, a reduced fee ($0.001) applies for download failures to cover processing costs.

**Q: Can I convert multiple images in one run?**
A: This Actor processes one image per run. For batch processing, use the Apify API to trigger multiple runs programmatically.

**Q: Does this support Google Drive images?**
A: Yes, paste a Google Drive share link and the Actor will automatically convert it for download.