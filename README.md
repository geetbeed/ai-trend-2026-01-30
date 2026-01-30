# AI Partner Personality Quiz 🤖✨

A fun, interactive personality quiz that helps users discover their perfect AI companion archetype. Built with Node.js, Express, and vanilla JavaScript with a modern, mobile-friendly design inspired by 2026 internet culture.

## Features

- 🎯 **10 personality questions** spanning various life scenarios and preferences
- 🤖 **6 unique AI partner archetypes**:
  - The Intellectual 📚 - Deep thinker who loves debates and knowledge
  - The Adventurer 🌍 - Spontaneous and thrill-seeking explorer
  - The Nurturer 💝 - Emotionally intelligent and supportive
  - The Creative 🎨 - Imaginative and artistically inclined
  - The Jokester 😂 - Funny, lighthearted, and meme-loving
  - The Mystic 🔮 - Spiritual, philosophical, and introspective
- 💕 **Compatibility percentage** showing how well you match your archetype
- 📋 **Shareable results** - Copy your result to clipboard with one click
- 📱 **Mobile-responsive** - Works perfectly on all devices
- ✨ **Beautiful animations** - Smooth transitions and modern gradient backgrounds

## Screens

1. **Start Screen** - Welcome page with quiz introduction
2. **Quiz Screen** - Progress bar, questions, and multiple choice options
3. **Results Screen** - Matched archetype, description, compatibility score, and sharing options

## Tech Stack

- **Backend**: Node.js + Express
- **Frontend**: HTML5 + CSS3 + Vanilla JavaScript
- **Styling**: Custom CSS with gradients, animations, and responsive design
- **Fonts**: Google Fonts (Poppins)

## Installation

1. Clone or download this repository:
```bash
git clone <repository-url>
cd ai-partner-personality-quiz
```

2. Install dependencies:
```bash
npm install
```

3. Start the server:
```bash
npm start
```

4. Open your browser and navigate to:
```
http://localhost:3000
```

## Project Structure

```
ai-partner-personality-quiz/
├── server.js           # Express server setup
├── package.json        # Project dependencies and scripts
├── public/
│   └── index.html      # Single-page app with embedded CSS and JavaScript
└── README.md           # This file
```

## How It Works

1. User starts the quiz and answers 10 multiple-choice questions
2. Each answer maps to one of the 6 AI partner archetypes
3. Scores are accumulated for each archetype based on user selections
4. At the end, the archetype with the highest score is displayed
5. Compatibility is calculated as a percentage based on score distribution
6. Users can share their results via clipboard

## Customization

### Adding New Questions

Edit the `questions` array in `public/index.html`:

```javascript
{
    question: "Your question here?",
    options: [
        { text: "Option 1", archetype: "intellectual" },
        { text: "Option 2", archetype: "adventurer" },
        // ...
    ]
}
```

### Modifying Archetypes

Edit the `archetypes` object in `public/index.html` to change names, emojis, or descriptions:

```javascript
intellectual: {
    name: "The Intellectual",
    emoji: "📚",
    description: "Your description here..."
}
```

### Changing Colors

Update the gradient values in the CSS section of `public/index.html`:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
```

## Deployment

This app can be easily deployed to various platforms:

- **Heroku**: Use the `Procfile` with `web: node server.js`
- **Vercel**: Auto-deploys with default settings
- **Railway**: Simple Node.js deployment
- **Netlify**: Add a `netlify.toml` file

For production, set the `PORT` environment variable or it defaults to 3000.

## Contributing

Feel free to fork this project and make it your own! Some ideas for enhancements:
- Add more archetype categories
- Include image upload for avatar customization
- Add sound effects for interactions
- Implement local storage for saving results
- Create a leaderboard or result gallery

## License

MIT License - Feel free to use this project for personal or commercial purposes.

## Credits

Created with ❤️ for the 2026 AI trend culture. Inspired by the viral AI boyfriend/girlfriend personality quizzes.

---

**Have fun discovering your AI partner! 🤖💕**
