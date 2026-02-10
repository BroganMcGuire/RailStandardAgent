# Rail Standards AI Agent - GitHub Pages Edition

A browser-based AI agent that answers questions about rail standards using your PDF documents and GitHub Copilot API.

🔗 **Live Demo**: `https://BroganMcGuire.github.io/RailStandardAgent/`

## Features

- ✅ Runs entirely in your browser (no server needed)
- ✅ Bring your own GitHub Copilot API key
- ✅ Upload and search through rail standards PDFs
- ✅ Secure - your API key and documents never leave your browser
- ✅ Deploy to GitHub Pages in minutes

## Getting Your GitHub Copilot API Key

### Option 1: GitHub Copilot Individual/Business
1. Go to [GitHub Settings → Copilot](https://github.com/settings/copilot)
2. Subscribe to GitHub Copilot if you haven't already
3. Generate an API token at [GitHub Tokens](https://github.com/settings/tokens)
   - Click "Generate new token" → "Generate new token (classic)"
   - Select scopes: `copilot` (if available) or `repo` and `user`
   - Copy the token

### Option 2: GitHub Models (Free tier available)
1. Visit [GitHub Marketplace Models](https://github.com/marketplace/models)
2. Sign in with your GitHub account
3. Go to your [Personal Access Tokens](https://github.com/settings/tokens?type=beta)
4. Create a new token with access to GitHub Models
5. Copy the token

**Note**: The API endpoint can be configured in the app for different services.

## Quick Start

### Deploy to GitHub Pages

1. **Fork or create a new repository**
   ```bash
   git clone https://github.com/BroganMcGuire/RailStandardAgent.git
   cd RailStandardAgent
   ```

2. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

3. **Enable GitHub Pages**
   - Go to your repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` → `/ (root)` → Save
   - Your site will be live at `https://BroganMcGuire.github.io/RailStandardAgent/`

4. **Use the app**
   - Open the GitHub Pages URL
   - Enter your GitHub API key
   - Upload your rail standards PDFs
   - Start asking questions!

## Local Development

Simply open `index.html` in a web browser:
```bash
open index.html
# or
python -m http.server 8000
# then visit http://localhost:8000
```

## Usage

1. **Enter API Key**: Paste your GitHub token (stored only in browser)
2. **Upload PDFs**: Add your rail standards documents
3. **Process Documents**: Click "Index Documents" to prepare them for search
4. **Ask Questions**: Type your question and get answers based solely on your standards

## Security & Privacy

- 🔒 **API key stored locally**: Your API key is stored in browser localStorage only
- 🔒 **No server**: Everything runs client-side in your browser
- 🔒 **Your documents stay private**: PDFs are processed locally, never uploaded anywhere
- 🔒 **Direct API calls**: Requests go directly from your browser to GitHub's API

## Technology Stack

- Pure HTML/CSS/JavaScript (no build step required)
- PDF.js for PDF processing
- TensorFlow.js for text embeddings
- GitHub Copilot/Models API for AI responses

## Customization

Edit `config.js` to customize:
- API endpoints
- Model selection
- Chunk sizes
- Number of search results
- UI text and branding

## Browser Support

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ⚠️ May be slow with large PDFs

## Limitations

- Large PDFs (>50MB) may be slow to process
- Embeddings are computed client-side (may take a few seconds)
- API rate limits apply based on your GitHub plan

## Troubleshooting

**"API key invalid"**: Check your token has correct permissions and hasn't expired

**"CORS error"**: GitHub API should allow browser requests. If issues persist, check your token.

**"PDF not loading"**: Ensure PDF is not encrypted or password-protected

**"Slow processing"**: Large documents take time. Consider splitting large PDFs.

## License

MIT License - feel free to use and modify!