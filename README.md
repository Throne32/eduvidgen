# EduVidGen - Educational Video Generator

An AI-powered educational video generator that creates animated videos from topics using LLMs, Text-to-Speech, and computer graphics.

## Features

- **AI Script Generation** - Uses Mistral LLM to generate educational content
- **Animated Visuals** - Creates animated slides using HTML/CSS
- **Text-to-Speech** - Generates narration using Coqui TTS
- **Video Compilation** - Combines visuals and audio into MP4 videos
- **Cloud Storage** - Uploads videos to Supabase for secure access

## Project Structure

```
eduvidgen-master/
├── eduvidgen-app/          # Next.js frontend
│   ├── app/               # Next.js app directory
│   ├── lib/              # Utility functions
│   └── public/           # Static assets
├── html_code-main/        # Python backend
│   ├── generate_script.py # LLM script generation
│   ├── generate_html.py  # HTML slide generation
│   ├── generate_audio.py # TTS audio generation
│   ├── compile_video.py  # Video compilation
│   └── api_wrapper.py    # API wrapper
```

## Setup

### Prerequisites

- Python 3.8+
- Node.js 18+
- FFmpeg
- NVIDIA GPU (optional, for CUDA acceleration)

### Backend Setup

```bash
cd html_code-main
pip install -r requirements.txt
playwright install chromium
```

### Frontend Setup

```bash
cd eduvidgen-app
npm install
```

### Environment Variables

Create `.env` files with your Supabase credentials:

```
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_service_role_key
```

## Usage

1. Start the frontend:
```bash
cd eduvidgen-app
npm run dev
```

2. Open http://localhost:3000

3. Login and enter a topic to generate an educational video

## Tech Stack

- **Frontend**: Next.js, React, Supabase Auth
- **Backend**: Python, PyTorch, Transformers, Coqui TTS
- **Storage**: Supabase Storage (signed URLs for private access)
- **Video Processing**: FFmpeg, Playwright

## License

MIT