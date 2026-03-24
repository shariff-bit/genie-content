# User Feedback System

This directory tracks user preferences through like/dislike feedback on AI responses.

## How It Works

### User Actions
- **👍 Like**: User appreciates the tone, format, structure, and style
- **👎 Dislike**: User dislikes the approach and wants different style
- **📋 Copy**: User copies content with rich formatting preserved

### Feedback Storage
All feedback is stored in `user-preferences.jsonl` as JSONL (one JSON object per line).

**Entry Format:**
```json
{
  "timestamp": 1234567890,
  "chatId": "abc123",
  "messageTimestamp": 1234567890,
  "content": "First 500 chars of the response...",
  "feedback": "like" | "dislike" | null,
  "type": "like" | "dislike",
  "date": "2024-01-01T00:00:00.000Z"
}
```

### Learning System

The AI reads this file before every response to:

1. **Learn from Liked Responses**
   - Identify patterns in tone (casual, formal, witty, direct)
   - Recognize preferred formatting (lists, paragraphs, code blocks)
   - Note successful structure (opening, body, conclusion)
   - Mimic successful examples

2. **Avoid Disliked Responses**
   - Identify problematic patterns
   - Avoid disliked tones or formats
   - Learn what NOT to do
   - Refine approach based on negative feedback

### Copy Functionality

When user clicks Copy:
- **Plain text** is copied for basic paste
- **Rich HTML** is copied for formatting-aware apps (Word, Google Docs, etc.)
- All markdown formatting is preserved:
  - **Bold text** stays bold
  - *Italic text* stays italic
  - Headings maintain hierarchy
  - Lists keep structure
  - Code blocks preserve formatting

### Integration with Learning System

This feedback complements the existing learning system:
- **mistakes/** → What went wrong technically
- **learnings/** → What worked strategically  
- **feedback/** → What the user preferred stylistically

Together, these three systems create continuous improvement.

## Usage for AI

Before generating a response:
1. Read `user-preferences.jsonl`
2. Analyze liked vs disliked patterns
3. Apply patterns from liked responses
4. Avoid patterns from disliked responses
5. Generate response adapted to user preferences

## Auto-Commit

Every like/dislike is automatically committed to GitHub with message:
```
agent:genie-content — user feedback: like/dislike/neutral
```

This ensures feedback persists across sessions and can be analyzed over time.
