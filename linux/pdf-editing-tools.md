# PDF editing and compression tools

## QPDF

`qpdf` is a command-line tool for **structural** operations on PDF files (merging, splitting, rotating, encrypting/decrypting, linearizing, and repairing). It does not edit visual text, fonts, or page layouts.

### Key Capabilities & Examples

#### 1\. Merging & Page Extraction

To select, reorder, or merge pages, use `--empty` (to start from a blank slate) followed by `--pages`:

- **Extract specific pages:**

```bash
qpdf input.pdf --pages . 1-5,8,11-15 -- output.pdf
```

- **Merge multiple files:**

```bash
qpdf --empty --pages doc1.pdf 1-z doc2.pdf 1-z -- merged.pdf
```

_(Note: `1-z` specifies page 1 through the end of the document)_.

#### 2\. Splitting PDFs

Split a document into individual pages or equal chunks:

- **Split into single-page PDFs:**

```bash
qpdf --split-pages=1 input.pdf page_%d.pdf
```

#### 3\. Rotating Pages

Rotate specific pages clockwise (`+90`, `+180`, `+270`):

- **Rotate all pages by 180 degrees:**

```bash
qpdf input.pdf output.pdf --rotate=+180
```

- **Rotate specific pages:**

```bash
qpdf input.pdf output.pdf --rotate=+90:1,3,5-7
```

#### 4\. Encryption & Decryption

Add or remove passphrases and permissions:

- **Decrypt a password-protected PDF:**

```bash
qpdf --password=secret --decrypt encrypted.pdf decrypted.pdf
```

- **Encrypt with AES-256 (User & Owner passwords):**

```bash
qpdf --encrypt user-pass owner-pass 256 -- input.pdf encrypted.pdf
```

#### 5\. Compression, Optimization & Repair

- **Linearize (optimize for fast web viewing):**

```bash
qpdf --linearize input.pdf output.pdf
```

- **Compress/Shrink file size (generate object streams):**

```bash
qpdf --object-streams=generate --recompress-flate input.pdf compressed.pdf
```

- **Repair corrupted PDF structures:**

```bash
qpdf --check input.pdf repaired.pdf
```

#### 6\. In-Place Modifications

By default, `qpdf` requires distinct input and output files. Use `--replace-input` to write back safely to the source file:

```bash
qpdf --replace-input --rotate=+90 input.pdf
```

## Compression explained

`qpdf` compresses PDFs **structurally** by packing small objects into compressed object streams (`--object-streams=generate`), uncompressing and re-compressing internal zlib streams (`--recompress-flate`), and maximizing compression effort (`--compression-level=9`), rather than aggressively scaling down embedded images.

### The Ultimate Compression Command

To achieve the highest structural compression possible with `qpdf`, chain these options together:

```bash
qpdf --object-streams=generate --recompress-flate --compression-level=9 input.pdf compressed.pdf
```

#### Breakdown of Key Compression Flags

- **`--object-streams=generate`**
  - _What it does:_ By default, standard PDFs keep individual objects (dictionaries, annotations, pages) as separate entities. Generating object streams groups hundreds of tiny objects into a single container and compresses the entire container using zlib/deflate. This is usually the single biggest factor in shrinking PDF file size.

- **`--recompress-flate`**
  - _What it does:_ Most PDF streams are already compressed using the Flate algorithm (`/FlateDecode`). By default, `qpdf` skips these to save processing time. Forcing a re-compression allows `qpdf` to apply a higher compression level.

- **`--compression-level=N`** (where `N` is `1` to `9`)
  - _What it does:_ Sets the zlib compression effort. Setting it to `9` uses maximum compression (slower processing speed, smallest output file size). _Requires `--recompress-flate` to affect already-compressed streams._

### Additional Ways to Strip Bloat

If your PDF still has a large footprint, you can safely strip unused assets and metadata using these flags:

- **Remove Unreferenced Resources:**

```bash
qpdf --remove-unreferenced-resources=yes input.pdf output.pdf
```

_(Cleans out fonts, colorspaces, or images that are embedded in the file structure but never actually rendered on any page)._

- **Strip Metadata and Document Info:**

```bash
qpdf --remove-info --remove-metadata input.pdf output.pdf
```

_(Removes creator info, XMP metadata blocks, and modification dates)._

### When to use `qpdf` vs. other tools

- **Use `qpdf` when:** The PDF contains lots of vector graphics, text, forms, or structural bloat, and you want to keep text searchable and vector art crystal clear without losing quality.
- **Use `ghostscript` (or similar raster tools) when:** The PDF contains massive, high-DPI scanned photos or images that need to be down-sampled (e.g., converting 300 DPI images to 150 DPI JPEG) to drastically reduce the file size.

## Ghostscript for compressing PDFs containing lots of images

Ghostscript compresses image-heavy PDFs using the `pdfwrite` device combined with preset quality profiles (`/ebook` or `/screen`) or custom image downsampling flags to drastically reduce file size by re-encoding embedded bitmaps.

### The Standard Compression Command

The most common way to run Ghostscript for PDF compression is using the `pdfwrite` device:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dPDFSETTINGS=/ebook \
   -dNOPAUSE -dQUIET -dBATCH \
   -sOutputFile=compressed.pdf input.pdf
```

#### Understanding Preset Quality Profiles (`-dPDFSETTINGS`)

Ghostscript provides built-in profiles to control the compression target via `-dPDFSETTINGS=/name`:

- **`/screen`** (Lowest quality, ~72 DPI): Best for quick web previews or text-heavy documents where image fidelity doesn't matter. Yields the smallest file size.
- **`/ebook`** (Balanced quality, ~150 DPI): Great general-purpose setting. Compresses images nicely while keeping text and diagrams readable. This is usually the sweet spot.
- **`/printer`** (High quality, ~300 DPI): Suitable for documents intended for physical printing. Retains higher image resolution.
- **`/prepress`** (Highest quality, preserves color preservation): Retains maximum quality and color management settings, resulting in larger files.

### Fine-Tuning Image Resolution & Quality (Advanced)

If the presets are too aggressive or not aggressive enough, you can manually override resolution and JPEG compression levels:

```bash
gs -sDEVICE=pdfwrite \
   -dCompatibilityLevel=1.4 \
   -dDownsampleColorImages=true \
   -dColorImageResolution=150 \
   -dGrayImageResolution=150 \
   -dMonoImageResolution=150 \
   -dColorImageDownsampleType=/Average \
   -dJPEGQ=85 \
   -dNOPAUSE -dQUIET -dBATCH \
   -sOutputFile=output.pdf input.pdf
```

- `-dColorImageResolution=150`: Sets the target DPI for color images.
- `-dJPEGQ=85`: Sets the JPEG compression quality factor (from `0` to `100`). Lower numbers decrease file size and visual quality.
- `-dDownsampleColorImages=true`: Ensures Ghostscript actually shrinks images that exceed the target resolution.

### Quick Automation Snippet (Fish Shell)

If you want a quick wrapper function in your Fish configuration to compress any PDF on the fly using the ebook preset:

```fish
function compress-pdf
    if test (count $argv) -lt 2
        echo "Usage: compress-pdf input.pdf output.pdf"
        return 1
    end
    gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook \
       -dNOPAUSE -dQUIET -dBATCH -sOutputFile=$argv[2] $argv[1]
end
```

## Compression in place

**Yes**, you can compress PDFs in-place using `qpdf` with the `--replace-input` flag. However, **Ghostscript cannot do this directly** and will corrupt your file if you try to use the same file for both input and output.

### In-Place Compression with `qpdf`

`qpdf` natively supports safely rewriting the source file via `--replace-input`:

```bash
qpdf --replace-input --object-streams=generate --recompress-flate input.pdf
```

_Note: Because `qpdf` operates structurally, it creates a secure temporary file in the background and swaps it with the original only after a successful write, preventing data corruption if interrupted._

### Handling Ghostscript Safely (The Workaround)

Because Ghostscript reads and writes simultaneously, pointing `-sOutputFile=` to the same path as your input file will result in a zero-byte or corrupted PDF.

If you want an "in-place" workflow with Ghostscript, you can use a temporary file within a quick shell script (for example, in **Fish**):

```fish
function gs-compress-inplace
    set input $argv[1]
    set temp (mktemp --suffix=.pdf)

    gs -sDEVICE=pdfwrite -dCompatibilityLevel=1.4 -dPDFSETTINGS=/ebook \
       -dNOPAUSE -dQUIET -dBATCH -sOutputFile=$temp $input

    mv $temp $input
    echo "Compressed in place: $input"
end
```
