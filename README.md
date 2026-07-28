# 🎬 AI Nursery Rhyme Video Generator

Generate AI-powered animated videos of nursery rhymes for YouTube automatically!

## ✨ Features

- 🎤 **Text-to-Speech** - Natural voice narration (free using gTTS)
- 🎨 **AI Image Generation** - Beautiful illustrations using Stable Diffusion
- 🎬 **Automatic Video Composition** - Smooth transitions and effects
- 📹 **YouTube-Ready Output** - 1080p MP4 format
- 🔄 **Batch Processing** - Generate multiple videos at once
- 📚 **Pre-built Library** - 3+ nursery rhymes ready to go

## 🚀 Quick Start

### 1. Installation

```bash
# Clone the repository
git clone https://github.com/sadaqatali1525-afk/ai-nursery-rhyme-video
cd ai-nursery-rhyme-video

# Install dependencies
pip install -r requirements.txt
```

### 2. Get API Keys

**Free Tier Available:**

- **Hugging Face Token** (for AI images)
  - Go to: https://huggingface.co/settings/tokens
  - Create a new token with read access
  - Copy and save it

### 3. Setup Environment

```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your Hugging Face token
# HUGGING_FACE_TOKEN=your_token_here
```

### 4. Generate Your First Video

```bash
# List available nursery rhymes
python main.py --list

# Generate a video (e.g., rhyme ID 1)
python main.py --rhyme 1

# Generate all videos
python main.py --all
```

## 📖 Usage Examples

### Generate Single Nursery Rhyme

```bash
python main.py --rhyme 1
```

Output: `output/twinkle_twinkle_little_star.mp4`

### Generate Custom Nursery Rhyme

```bash
python main.py \
  --title "Jack and Jill" \
  --text "Jack and Jill went up the hill to fetch a pail of water..." \
  --prompts \
    "Two children climbing a hill, holding hands" \
    "Children at the top of a hill with a well" \
  --output output/jack_and_jill.mp4
```

### Generate All Videos

```bash
python main.py --all
```

## 🎯 Available Nursery Rhymes

Currently includes:

1. **Twinkle Twinkle Little Star** - Classic bedtime rhyme
2. **Mary Had a Little Lamb** - Gentle story rhyme
3. **Baa Baa Black Sheep** - Fun children's rhyme

Add more in `data/nursery_rhymes.json`

## 📁 Project Structure

```
ai-nursery-rhyme-video/
├── main.py                      # Entry point
├── config.py                    # Configuration
├── requirements.txt             # Dependencies
├── .env.example                 # Environment template
│
├── Core Modules:
├── tts_engine.py               # Text-to-Speech
├── image_generator.py          # AI Image Generation
├── video_composer.py           # Video Creation
├── nursery_rhyme_generator.py  # Main Orchestrator
│
├── data/
│   └── nursery_rhymes.json    # Nursery rhyme library
│
├── output/                      # Generated videos (created automatically)
└── temp_*/                      # Temporary files (auto-cleanup)
```

## ⚙️ Configuration

Edit `config.py` to customize:

```python
# Audio Settings
AUDIO_CONFIG = {
    "language": "en",           # en, es, fr, etc.
    "slow": False,              # Slow speech
}

# Video Settings
VIDEO_CONFIG = {
    "resolution": (1920, 1080), # 1080p
    "fps": 30,
    "duration_per_image": 4,    # 4 seconds per image
}

# Image Generation
IMAGE_CONFIG = {
    "steps": 50,                # Quality (higher = better)
    "image_size": (768, 768),
}
```

## 🔑 API Requirements

### Hugging Face (Free Tier)

- **Free**: 30,000 API calls per month
- **Paid**: Unlimited access
- **Sign up**: https://huggingface.co/

```bash
# Add to .env
HUGGING_FACE_TOKEN=hf_xxxxxxxxxxxxxxxxxxxxxxxx
```

### Google Cloud (Optional)

For advanced TTS features:

```bash
GOOGLE_CLOUD_KEY=your_key_here
```

## 📊 How It Works

```
Input
  ↓
1️⃣  Text-to-Speech → Audio file (MP3)
  ↓
2️⃣  Image Generation → AI illustrations (PNG)
  ↓
3️⃣  Video Composition → Combine with effects
  ↓
Output → YouTube-ready MP4
```

## 📝 Adding Your Own Nursery Rhymes

Edit `data/nursery_rhymes.json`:

```json
{
  "rhymes": [
    {
      "id": 4,
      "title": "Your Rhyme Title",
      "text": "Full text of your rhyme...",
      "prompts": [
        "Image prompt 1",
        "Image prompt 2",
        "Image prompt 3"
      ]
    }
  ]
}
```

Then generate:
```bash
python main.py --rhyme 4
```

## 🎨 Tips for Better Results

### Image Prompts
- Be specific and descriptive
- Include art style: "children's book illustration", "watercolor"
- Add mood: "magical", "peaceful", "cheerful"
- Mention details: colors, objects, settings

### Example Good Prompts
```
"a cute white fluffy lamb next to a little girl, 
holding pink ribbon, children's book illustration style"

"a magical twinkling star shining in a dark blue 
night sky, dreamy and peaceful, watercolor"
```

### Audio
- Adjust `slow=True` in config for slower speech
- Change language in `AUDIO_CONFIG`
- Supported languages: en, es, fr, de, it, pt, ja, ko, etc.

## 🐛 Troubleshooting

### Error: "HUGGING_FACE_TOKEN not found"
```bash
# Make sure .env file exists and has your token
cat .env
# Output should show: HUGGING_FACE_TOKEN=hf_...
```

### Error: "Module not found"
```bash
# Reinstall dependencies
pip install -r requirements.txt --upgrade
```

### Images not generating
- Check your Hugging Face token is valid
- Verify API rate limits (free tier: 30k/month)
- Try fewer images first
- Wait a few minutes and retry

### Video quality issues
- Increase `steps` in IMAGE_CONFIG (50-100)
- Use larger `image_size` (768 or 1024)
- Adjust `duration_per_image` for better pacing

## 📚 Dependencies

- **gtts** - Text-to-Speech
- **moviepy** - Video editing
- **Pillow** - Image processing
- **diffusers** - Stable Diffusion
- **requests** - API calls

See `requirements.txt` for full list.

## 🎬 Output Format

Videos are generated as:
- **Format**: MP4
- **Resolution**: 1920x1080 (1080p)
- **FPS**: 30
- **Audio**: AAC codec
- **Location**: `output/` folder

Perfect for YouTube uploads!

## 🚀 Next Steps

1. ✅ Generate first video
2. 📝 Add custom nursery rhymes
3. 🎨 Create different art styles
4. 📹 Upload to YouTube
5. 🔄 Automate batch generation

## 📄 License

MIT License - Free to use and modify

## 🤝 Contributing

Have improvements? Fork and submit a pull request!

## 💬 Support

- Issues: Open a GitHub issue
- Questions: Check examples/ folder
- Updates: Star this repo for notifications

---

**Made with ❤️ for YouTube creators and children everywhere** 🎨🎬
