# quickpixel-tools
Free online image tools

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>QuickPixel Tools — Free Online Image Compressor & Resizer</title>
  <meta name="description" content="Compress and resize images online for free right in your browser. No server uploads, fast results, and full privacy." />
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --accent-hover: #0ea5e9;
      --border: #334155;
      --success: #22c55e;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 24px 16px 60px;
    }
    .container {
      max-width: 820px;
      margin: 0 auto;
    }
    header {
      text-align: center;
      margin-bottom: 28px;
    }
    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 10px;
    }
    h1 {
      font-size: 2rem;
      margin-bottom: 8px;
    }
    header p {
      color: var(--muted);
      font-size: 1rem;
    }
    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 20px;
      margin-bottom: 20px;
    }
    .dropzone {
      border: 2px dashed var(--border);
      border-radius: 12px;
      padding: 32px 16px;
      text-align: center;
      cursor: pointer;
      transition: border-color 0.2s, background 0.2s;
    }
    .dropzone:hover, .dropzone.dragover {
      border-color: var(--accent);
      background: rgba(56, 189, 248, 0.06);
    }
    .dropzone p {
      color: var(--muted);
      margin-top: 6px;
      font-size: 0.9rem;
    }
    input[type="file"] { display: none; }
    .controls {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 14px;
      margin-top: 20px;
    }
    .field label {
      display: block;
      font-size: 0.88rem;
      color: var(--muted);
      margin-bottom: 6px;
    }
    .field input[type="number"],
    .field select {
      width: 100%;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-size: 0.95rem;
    }
    .field input[type="range"] {
      width: 100%;
      accent-color: var(--accent);
    }
    .checkbox-row {
      display: flex;
      align-items: center;
      gap: 8px;
      margin-top: 14px;
      font-size: 0.92rem;
      color: var(--muted);
    }
    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 20px;
    }
    button, a.btn {
      padding: 11px 18px;
      border-radius: 8px;
      border: none;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }
    .btn-primary {
      background: var(--accent);
      color: #082f49;
    }
    .btn-primary:hover { background: var(--accent-hover); }
    .btn-success {
      background: var(--success);
      color: #052e16;
    }
    .preview-box {
      display: none;
      margin-top: 20px;
      padding-top: 20px;
      border-top: 1px solid var(--border);
    }
    .stats {
      display: flex;
      flex-wrap: wrap;
      gap: 16px;
      font-size: 0.9rem;
      color: var(--muted);
      margin-bottom: 14px;
    }
    .stats strong { color: var(--text); }
    .preview-box img {
      max-width: 100%;
      max-height: 360px;
      border-radius: 10px;
      border: 1px solid var(--border);
      display: block;
      margin-bottom: 14px;
    }
    .faq h2 {
      font-size: 1.25rem;
      margin-bottom: 12px;
    }
    .faq-item {
      margin-bottom: 12px;
    }
    .faq-item h3 {
      font-size: 1rem;
      margin-bottom: 4px;
    }
    .faq-item p {
      color: var(--muted);
      font-size: 0.92rem;
    }
    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
      margin-top: 24px;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <span class="badge">100% Browser-Based • Private & Free</span>
      <h1>QuickPixel Tools</h1>
      <p>Compress and resize images online for free without uploading your files to any server.</p>
    </header>

    <section class="card">
      <div id="dropzone" class="dropzone">
        <strong>Click to choose an image or drag and drop it here</strong>
        <p>Supports JPG, PNG, and WebP • Processed locally in your browser</p>
        <input type="file" id="fileInput" accept="image/jpeg,image/png,image/webp" />
      </div>

      <div class="controls">
        <div class="field">
          <label for="qualityRange">Compression Quality: <span id="qualityValue">80</span>%</label>
          <input type="range" id="qualityRange" min="10" max="100" value="80" />
        </div>
        <div class="field">
          <label for="widthInput">Width (px)</label>
          <input type="number" id="widthInput" min="1" placeholder="Auto" />
        </div>
        <div class="field">
          <label for="heightInput">Height (px)</label>
          <input type="number" id="heightInput" min="1" placeholder="Auto" />
        </div>
        <div class="field">
          <label for="formatSelect">Output Format</label>
          <select id="formatSelect">
            <option value="image/jpeg">JPEG (.jpg)</option>
            <option value="image/webp">WebP (.webp)</option>
            <option value="image/png">PNG (.png)</option>
          </select>
        </div>
      </div>

      <label class="checkbox-row">
        <input type="checkbox" id="keepRatio" checked />
        Keep aspect ratio automatically
      </label>

      <div class="actions">
        <button type="button" id="processBtn" class="btn-primary">Compress & Resize</button>
        <a id="downloadBtn" class="btn btn-success" style="display:none;" download="quickpixel-image.jpg">Download Image</a>
      </div>

      <div id="previewBox" class="preview-box">
        <div class="stats">
          <div>Original: <strong id="origSize">-</strong></div>
          <div>New Size: <strong id="newSize">-</strong></div>
          <div>Dimensions: <strong id="newDims">-</strong></div>
        </div>
        <img id="resultImg" alt="Processed image preview" />
      </div>
    </section>

    <section class="card faq">
      <h2>Why QuickPixel Tools?</h2>
      <div class="faq-item">
        <h3>Are my images uploaded to a server?</h3>
        <p>No. Every image is compressed and resized locally inside your browser using HTML5 Canvas, keeping your files private.</p>
      </div>
      <div class="faq-item">
        <h3>Is it really free with no signup?</h3>
        <p>Yes. You can compress and resize images right away without creating an account or paying a subscription.</p>
      </div>
    </section>

    <footer>
      QuickPixel Tools — Free browser-based image utilities.
    </footer>
  </div>

  <script>
    const dropzone = document.getElementById("dropzone");
    const fileInput = document.getElementById("fileInput");
    const qualityRange = document.getElementById("qualityRange");
    const qualityValue = document.getElementById("qualityValue");
    const widthInput = document.getElementById("widthInput");
    const heightInput = document.getElementById("heightInput");
    const formatSelect = document.getElementById("formatSelect");
    const keepRatio = document.getElementById("keepRatio");
    const processBtn = document.getElementById("processBtn");
    const downloadBtn = document.getElementById("downloadBtn");
    const previewBox = document.getElementById("previewBox");
    const resultImg = document.getElementById("resultImg");
    const origSizeEl = document.getElementById("origSize");
    const newSizeEl = document.getElementById("newSize");
    const newDimsEl = document.getElementById("newDims");

    let loadedImage = null;
    let originalFile = null;
    let aspectRatio = 1;

    qualityRange.addEventListener("input", () => {
      qualityValue.textContent = qualityRange.value;
    });

    dropzone.addEventListener("click", () => fileInput.click());

    dropzone.addEventListener("dragover", (e) => {
      e.preventDefault();
      dropzone.classList.add("dragover");
    });

    dropzone.addEventListener("dragleave", () => {
      dropzone.classList.remove("dragover");
    });

    dropzone.addEventListener("drop", (e) => {
      e.preventDefault();
      dropzone.classList.remove("dragover");
      if (e.dataTransfer.files.length) {
        handleFile(e.dataTransfer.files[0]);
      }
    });

    fileInput.addEventListener("change", () => {
      if (fileInput.files.length) {
        handleFile(fileInput.files[0]);
      }
    });

    function formatBytes(bytes) {
      if (!bytes && bytes !== 0) return "-";
      if (bytes < 1024) return bytes + " B";
      if (bytes < 1024 * 1024) return (bytes / 1024).toFixed(1) + " KB";
      return (bytes / (1024 * 1024)).toFixed(2) + " MB";
    }

    function handleFile(file) {
      if (!file.type.startsWith("image/")) {
        alert("Please select a valid image file.");
        return;
      }
      originalFile = file;
      const reader = new FileReader();
      reader.onload = (e) => {
        const img = new Image();
        img.onload = () => {
          loadedImage = img;
          aspectRatio = img.width / img.height;
          widthInput.value = img.width;
          heightInput.value = img.height;
          origSizeEl.textContent = formatBytes(file.size);
          processImage();
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    widthInput.addEventListener("input", () => {
      if (keepRatio.checked && loadedImage && widthInput.value) {
        heightInput.value = Math.max(1, Math.round(Number(widthInput.value) / aspectRatio));
      }
    });

    heightInput.addEventListener("input", () => {
      if (keepRatio.checked && loadedImage && heightInput.value) {
        widthInput.value = Math.max(1, Math.round(Number(heightInput.value) * aspectRatio));
      }
    });

    processBtn.addEventListener("click", processImage);

    function processImage() {
      if (!loadedImage) {
        alert("Please select an image first.");
        return;
      }

      const targetW = Math.max(1, parseInt(widthInput.value, 10) || loadedImage.width);
      const targetH = Math.max(1, parseInt(heightInput.value, 10) || loadedImage.height);
      const mimeType = formatSelect.value;
      const quality = Math.min(1, Math.max(0.1, Number(qualityRange.value) / 100));

      const canvas = document.createElement("canvas");
      canvas.width = targetW;
      canvas.height = targetH;
      const ctx = canvas.getContext("2d");

      if (mimeType === "image/jpeg") {
        ctx.fillStyle = "#ffffff";
        ctx.fillRect(0, 0, targetW, targetH);
      }

      ctx.drawImage(loadedImage, 0, 0, targetW, targetH);

      canvas.toBlob((blob) => {
        if (!blob) return;
        const url = URL.createObjectURL(blob);
        resultImg.src = url;
        newSizeEl.textContent = formatBytes(blob.size);
        newDimsEl.textContent = `${targetW} × ${targetH} px`;

        const extMap = {
          "image/jpeg": "jpg",
          "image/webp": "webp",
          "image/png": "png"
        };
        const ext = extMap[mimeType] || "jpg";
        const baseName = originalFile ? originalFile.name.replace(/\.[^/.]+$/, "") : "quickpixel";
        downloadBtn.href = url;
        downloadBtn.download = `${baseName}-quickpixel.${ext}`;
        downloadBtn.style.display = "inline-flex";
        previewBox.style.display = "block";
      }, mimeType, quality);
    }
  </script>
</body>
</html>