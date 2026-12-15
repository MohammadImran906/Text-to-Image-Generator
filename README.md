# 🎨 Text-to-Image Generator

**Turn your imagination into digital art with AI.**

A web-based text-to-image generation application that uses **Stable Diffusion v1.5** to create images from natural-language prompts. Users can enter a description, choose a visual style and an aspect-ratio preset, generate an image, preview the result, and download it as a PNG.

## ✨ Features

- **Prompt-based image generation** — create images from user-provided text prompts.
- **Style presets** — choose from Photography, Oil Painting, Anime, Digital Art, and Watercolor.
- **Aspect-ratio presets** — choose 1:1, 16:9, 9:16, or 4:3.
- **Image preview** — view the generated image in the web interface.
- **PNG download** — download the generated image.
- **Generation feedback** — loading indicator and disabled Generate button while a request is processing.
- **GPU/CPU device selection** — automatically uses CUDA when available and otherwise runs on CPU.
- **Error handling** — handles missing prompts, general generation errors, and CUDA out-of-memory errors.

## 🧰 Technology Stack

| Area | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend/API | Python, Flask |
| AI model | Stable Diffusion v1.5 (`runwayml/stable-diffusion-v1-5`) |
| Model inference | PyTorch, Hugging Face Diffusers |
| Image processing | Pillow (PIL) |
| Cross-origin requests | Flask-CORS |
| Response format | JSON with Base64-encoded PNG image |

## 🏗️ Project Structure

```text
Text-to-Image-main/
├── app.py          # Flask API and Stable Diffusion inference
├── index.html      # Image generator interface
├── script.js       # Prompt handling, API request, preview and download
├── style.css       # Application styling
├── readme.md       # Project documentation
└── SECURITY.md     # Security policy template
```

## ⚙️ How It Works

1. Enter a descriptive prompt in the web interface.
2. Optionally select a visual style and an aspect-ratio preset.
3. The frontend combines the prompt with the selected style, if any.
4. JavaScript sends a JSON `POST` request to the Flask `/generate` endpoint.
5. The backend selects CUDA when available, loads Stable Diffusion v1.5, and generates an image.
6. The generated image is encoded as PNG and returned as a Base64 string in a JSON response.
7. The frontend displays the image and enables the PNG download link.

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or newer (use a Python version supported by your installed PyTorch build).
- `pip`
- Internet access on the first run to download the model weights.
- An NVIDIA GPU with a compatible CUDA-enabled PyTorch installation is recommended for faster generation. CPU execution is supported by the code, but can be considerably slower.

### 1. Clone the repository

```bash
git clone https://github.com/MohammadImran906/Text-to-Image-Generator.git
cd Text-to-Image-Generator/Text-to-Image-main
```

### 2. Create and activate a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

Install a PyTorch build appropriate for your machine from the [official PyTorch installation selector](https://pytorch.org/get-started/locally/).

Then install the application packages:

```bash
pip install Flask Flask-Cors diffusers transformers accelerate Pillow
```

> **Note:** PyTorch is required by the backend but its installation command depends on your operating system and CUDA setup. Install the appropriate PyTorch build before running the application.

### 4. Start the backend

```bash
python app.py
```

The Flask API starts at:

```text
http://127.0.0.1:5000
```

On the first run, the Stable Diffusion model is downloaded from Hugging Face, so startup may take some time.

### 5. Open the frontend

Open `index.html` in your browser. The frontend sends generation requests to `http://127.0.0.1:5000/generate`, so keep the Flask backend running while using the page.

## 🔌 API Reference

### Generate an image

**Endpoint:** `POST /generate`

**Request body:**

```json
{
  "prompt": "A futuristic city at sunset",
  "ratio": "16:9"
}
```

The `ratio` field is optional and defaults to `"1:1"`. The frontend offers these presets: `1:1`, `16:9`, `9:16`, and `4:3`.

**Successful response:**

```json
{
  "image": "<base64-encoded PNG image>"
}
```

**Error response:**

```json
{
  "error": "Prompt is required"
}
```

The endpoint returns HTTP `400` when the prompt is missing and HTTP `500` for generation errors.

## 🖼️ Available Style Presets

| Style | Prompt style applied |
|---|---|
| Photography | Cinematic photography, high detail, masterpiece |
| Oil Painting | Oil painting, textured canvas, detailed brushwork |
| Anime | Anime art, vibrant colors, stylized |
| Digital Art | Digital art, highly rendered, fantasy |
| Watercolor | Watercolor painting, soft colors, delicate strokes |

## 🧠 Model Configuration

The backend loads `runwayml/stable-diffusion-v1-5` through Hugging Face Diffusers.

| Setting | Implementation |
|---|---|
| Inference steps | 30 |
| Guidance scale | 7.5 |
| CUDA precision | `float16` |
| CPU precision | `float32` |
| Image output | PNG |
| Response encoding | Base64 |

The application calculates output dimensions from the selected ratio and adjusts dimensions to its configured size limits. The final dimensions may therefore be adjusted rather than matching every ratio exactly.

## ⚠️ Notes & Troubleshooting

- **Backend connection error:** Make sure `python app.py` is running on port `5000`.
- **Slow generation:** Image generation on CPU can be very slow. A compatible CUDA-enabled GPU is recommended.
- **CUDA out-of-memory:** Try the square (`1:1`) preset or use a GPU with more available VRAM. The backend returns an out-of-memory error when CUDA memory is exhausted.
- **First launch:** Model weights need to be downloaded, which requires an internet connection and sufficient disk space.
- **Model access:** Check the model's Hugging Face page and its usage terms before using it.

## 🔮 Possible Future Improvements

- Add negative prompts and more generation controls.
- Add seed selection for reproducible generations.
- Provide image history and a gallery of previous generations.
- Add configurable output resolution and improved aspect-ratio handling.
- Add backend configuration through environment variables.
- Add automated tests and dependency version pinning.
- Deploy the frontend and backend together instead of relying on a local API URL.

## 👨‍💻 Author

**Mohammad Imran**

- GitHub: [@MohammadImran906](https://github.com/MohammadImran906)
- Repository: [Text-to-Image-Generator](https://github.com/MohammadImran906/Text-to-Image-Generator)

---

If you find this project interesting, consider giving the repository a ⭐.

**Built with Python, Flask, and Stable Diffusion.**
