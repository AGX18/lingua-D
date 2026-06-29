# Lingua-D

## Supported Features
login/register
user settings
selected German level
practice cards
answer checking
spaced repetition
progress tracking
dashboard basics

Input: json file
Structure:
```text
goethe-a1.json
├── level
├── source
└── entries
    └── vocabulary entry
        └── cards
```

example:
```json
{
  "contentKey": "goethe-a1-kontinent",
  "word": "Kontinent",
  "normalizedWord": "der Kontinent",
  "englishMeaning": "continent",
  "level": "A1",
  "partOfSpeech": "noun",
  "topic": "geography",
  "status": "approved",

  "grammar": {
    "article": "der",
    "gender": "masculine",
    "plural": "Kontinente"
  },

  "cards": [
    {
      "type": "sentence_completion",
      "germanSentence": "Was ist der bevölkerungsreichste Kontinent? – Natürlich Asien!",
      "sentenceWithBlank": "Was ist der bevölkerungsreichste ____? – Natürlich Asien!",
      "englishTranslation": "What is the most populous continent? - Of course, Asia!",
      "answer": "Kontinent",
      "acceptedAnswers": ["Kontinent"],

      "hint": {
        "partOfSpeech": "noun",
        "case": "nominative",
        "number": "singular",
        "gender": "masculine"
      },

      "displayMeaning": "continent"
    }
  ],

  "sourceInfo": {
    "source": "Goethe Institut",
    "level": "A1"
  }
}
```
## Backend
```text
backend/
├── auth
├── user
├── content
├── practice
├── learning
├── progress
├── statistics
└── importdata
```

### Backend modules:
- auth
- user
- profile
- settings
- content
- practice
- learning
- progress
- statistics
- importdata

User  
├── UserProfile  
├── UserSettings  
├── UserLearningState  
└── many UserWordProgress records  

Word  
├── many Cards  
└── many UserWordProgress records  

Card  
└── belongs to one Word

