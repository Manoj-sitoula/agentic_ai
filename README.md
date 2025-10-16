# AI Image Metadata Verification System

A cybersecurity web application that uses AI to analyze image metadata (EXIF, GPS, timestamps) to detect suspicious or malicious email attachments. The system autonomously classifies images as Normal, Suspicious, or Malicious with detailed reasoning and learns from analyst feedback.

## Features

- 🔍 **Automated Email Scanning** - Connects to Gmail to fetch and analyze image attachments
- 🤖 **AI-Powered Analysis** - Detects 7 types of anomalies using rule-based reasoning
- 📊 **Analytics Dashboard** - Real-time statistics, trends, and threat distribution
- 💬 **Feedback System** - Analyst feedback for continuous AI improvement
- 🔐 **Secure OAuth** - Gmail integration with secure token management
- 🌙 **Dark Mode UI** - Professional cybersecurity-themed interface

## Quick Start

### Prerequisites

- Node.js 18+ installed
- A Gmail account for testing
- Google Cloud Project with Gmail API enabled (see [GMAIL_SETUP.md](./GMAIL_SETUP.md))

### Installation

1. **Install dependencies:**
   \`\`\`bash
   npm install
   # or
   pnpm install
   # or
   yarn install
   \`\`\`

2. **Set up environment variables:**
   
   Create a `.env.local` file in the root directory:
   \`\`\`bash
   # Gmail API Configuration
   GOOGLE_CLIENT_ID=your_client_id_here
   GOOGLE_CLIENT_SECRET=your_client_secret_here
   GOOGLE_REDIRECT_URI=http://localhost:3000/api/gmail/callback
   NEXT_PUBLIC_APP_URL=http://localhost:3000
   \`\`\`

   See [GMAIL_SETUP.md](./GMAIL_SETUP.md) for detailed instructions on obtaining these credentials.

3. **Run the development server:**
   \`\`\`bash
   npm run dev
   # or
   pnpm dev
   # or
   yarn dev
   \`\`\`

4. **Open your browser:**
   
   Navigate to [http://localhost:3000](http://localhost:3000)

## Usage

### Manual Image Upload

1. Go to the home page
2. Drag and drop an image or click to select
3. View the AI analysis with threat classification and reasoning

### Automated Email Scanning

1. Click "Email Scanner" in the navigation
2. Click "Connect Gmail Account" and authorize the application
3. Click "Fetch & Analyze Emails" to scan your inbox
4. View analyzed attachments with email context (sender, subject)

### Analytics Dashboard

1. Click "Dashboard" in the navigation
2. View threat statistics, distribution charts, and trends
3. Monitor system accuracy based on analyst feedback

### Provide Feedback

1. Click on any analyzed image to view details
2. Use "Mark as Correct" or "Mark as Incorrect" buttons
3. View feedback insights in the "Feedback" page

## Project Structure

\`\`\`
├── app/
│   ├── page.tsx              # Home page with image upload
│   ├── dashboard/            # Analytics dashboard
│   ├── feedback/             # Feedback management
│   └── api/
│       └── gmail/            # Gmail API routes
├── components/
│   ├── image-upload.tsx      # Image upload component
│   ├── email-fetcher.tsx     # Gmail integration UI
│   ├── analysis-list.tsx     # Analysis results list
│   └── ...                   # Other UI components
├── lib/
│   ├── ai-analyzer.ts        # AI threat detection logic
│   ├── metadata-extractor.ts # EXIF metadata extraction
│   ├── gmail-client.ts       # Gmail API client
│   └── storage.ts            # LocalStorage data management
└── GMAIL_SETUP.md            # Gmail API setup guide
\`\`\`

## AI Detection Rules

The system detects the following anomalies:

1. **Missing Metadata** - Images with stripped EXIF data
2. **Photo Editing Software** - Images edited with Photoshop, GIMP, etc.
3. **Invalid GPS Coordinates** - Impossible or suspicious locations
4. **Timestamp Anomalies** - Future dates or mismatched timestamps
5. **Compression Irregularities** - Unusual compression patterns
6. **Unusual Dimensions** - Non-standard image sizes
7. **Corrupted EXIF** - Malformed metadata fields

## Technology Stack

- **Frontend:** Next.js 15, React, TypeScript, Tailwind CSS
- **UI Components:** shadcn/ui, Recharts
- **Authentication:** Google OAuth 2.0
- **Storage:** LocalStorage (client-side)
- **AI Logic:** Rule-based reasoning + anomaly scoring

## Security

- OAuth tokens stored in httpOnly cookies
- Read-only Gmail access
- No server-side data storage (all client-side)
- Token refresh handled automatically

## Development

### Build for Production

\`\`\`bash
npm run build
npm start
\`\`\`

### Deploy to Vercel

1. Push your code to GitHub
2. Import the project in Vercel
3. Add environment variables in Vercel dashboard
4. Update `GOOGLE_REDIRECT_URI` to your production URL
5. Deploy!

## Troubleshooting

**Gmail API not working:**
- Verify environment variables are set correctly
- Check Gmail API is enabled in Google Cloud Console
- Ensure redirect URI matches exactly in OAuth credentials

**Images not analyzing:**
- Check browser console for errors
- Ensure images have EXIF metadata (some formats don't)
- Try different image formats (JPEG works best)

**Dashboard not updating:**
- Refresh the page to reload data from localStorage
- Clear browser cache if data seems corrupted

## Contributing

This is a demonstration project. Feel free to fork and customize for your needs.

## License

MIT License - feel free to use this project for learning and development.
