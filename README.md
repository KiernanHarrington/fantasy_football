# Fantasy Draft Assistant for Sleeper

A web application that provides intelligent pick suggestions for your Sleeper fantasy football drafts by analyzing your current roster and identifying positional needs.

## Features

- **Sleeper API Integration**: Connects directly to Sleeper's API to fetch real-time draft data
- **Roster Analysis**: Analyzes your current roster composition and identifies positional needs
- **Smart Suggestions**: Provides ranked player suggestions based on:
  - Available players in your draft
  - Your roster's positional needs
  - Player fantasy point projections
  - Position scarcity and value
- **Interactive Filtering**: Filter suggestions by position (QB, RB, WR, TE, K, DEF)
- **Real-time Updates**: Reflects the current state of your draft
- **Mobile Responsive**: Works on desktop and mobile devices

## How to Use

### Step 1: Get Your Sleeper Information

1. **Draft ID**: 
   - Go to your Sleeper draft
   - Look at the URL: `https://sleeper.app/draft/nfl/DRAFT_ID`
   - Copy the `DRAFT_ID` portion

2. **User ID**:
   - Go to your Sleeper profile
   - Look at the URL: `https://sleeper.app/user/USER_ID`
   - Copy the `USER_ID` portion
   - Alternatively, you can find it in your draft URL or league settings

### Step 2: Run the Application

1. Open `index.html` in your web browser
2. Enter your Draft ID and User ID
3. Click "Load Draft"

### Step 3: Get Suggestions

The application will:
1. Load your draft data from Sleeper
2. Analyze your current roster
3. Show your drafted players and position needs
4. Provide ranked suggestions for your next pick

## Understanding the Suggestions

### Priority Levels
- **High Priority** (Red border): Positions you desperately need
- **Medium Priority** (Orange border): Positions that would improve your roster
- **Low Priority** (Green border): Depth picks or positions you're set at

### Player Information
Each suggested player shows:
- **Name and Position**
- **NFL Team**
- **Suggestion Rank**: How the app ranks this pick for you
- **PPR Points**: Fantasy points from last season
- **Age**: Player's current age
- **Need Level**: How much you need this position

### Filtering
Use the position buttons to filter suggestions:
- **All**: Show all available players
- **QB, RB, WR, TE, K, DEF**: Show only players at that position

## Technical Details

### API Endpoints Used
- `https://api.sleeper.app/v1/players/nfl` - NFL player database
- `https://api.sleeper.app/v1/draft/{draft_id}` - Draft information
- `https://api.sleeper.app/v1/draft/{draft_id}/picks` - Draft picks
- `https://api.sleeper.app/v1/user/{user_id}` - User information

### Suggestion Algorithm
The app scores players based on:
1. **Base Score**: Fantasy points from previous season
2. **Position Need Multiplier**: Higher multiplier for positions you need
3. **Scarcity Penalty**: Lower scores for positions you don't need (especially K/DEF)

### Standard Roster Assumptions
The app assumes a standard roster format:
- 1 QB (recommends drafting 2 total)
- 2 RB (recommends drafting 4 total)
- 2 WR (recommends drafting 4 total)
- 1 TE (recommends drafting 2 total)
- 1 K (recommends drafting 1 total)
- 1 DEF (recommends drafting 1 total)

## Troubleshooting

### Common Issues

1. **"Draft not found"**: 
   - Double-check your Draft ID
   - Make sure the draft exists and is accessible

2. **"User not found"**:
   - Verify your User ID is correct
   - Make sure you're part of the draft

3. **No suggestions appearing**:
   - Check if the draft has started
   - Verify the draft data loaded correctly

4. **CORS errors**:
   - The app should work in modern browsers
   - If you see CORS errors, try using a different browser or running a local server

### Browser Compatibility
- Chrome (recommended)
- Firefox
- Safari
- Edge

## Files Structure

```
fantasy-draft-assistant/
├── index.html          # Main application interface
├── styles.css          # Styling and responsive design
├── script.js           # Core application logic and API integration
└── README.md           # This documentation
```

## Privacy & Security

- No data is stored or transmitted to external servers (except Sleeper's API)
- All processing happens in your browser
- Your draft information is only used for generating suggestions
- No login credentials are required

## Future Enhancements

Potential improvements for future versions:
- Trade analysis and suggestions
- Waiver wire recommendations
- Season-long roster management
- Custom scoring system support
- Historical draft analysis
- Mock draft integration

## Support

If you encounter issues:
1. Check the browser console for error messages
2. Verify your Draft ID and User ID are correct
3. Ensure your draft is active on Sleeper
4. Try refreshing the page and re-entering your information

---

**Note**: This application is not affiliated with Sleeper. It uses Sleeper's public API to provide draft assistance.
