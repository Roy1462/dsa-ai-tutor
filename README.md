# dsa-ai-tutor
AI-powered DSA learning platform with animations and tutoring

## Environment Setup

To use your personal API token instead of a global token:

1. **Create a `.env` file** in the project root:
   ```bash
   touch .env
   ```

2. **Add your personal token** to the `.env` file:
   ```
   API_TOKEN=your_personal_token_here
   ```
   Or for specific services:
   ```
   OPENAI_API_KEY=your_openai_token_here
   ANTHROPIC_API_KEY=your_anthropic_token_here
   ```

3. **Load environment variables** in your code:
   
   **For Python:**
   ```python
   import os
   from dotenv import load_dotenv
   
   load_dotenv()  # Loads variables from .env file
   token = os.getenv('API_TOKEN')
   ```
   
   **For Node.js:**
   ```javascript
   require('dotenv').config();
   const token = process.env.API_TOKEN;
   ```

4. **Install dependencies** (if needed):
   - Python: `pip install python-dotenv`
   - Node.js: `npm install dotenv`

**Note:** The `.env` file is already in `.gitignore` and will not be committed to version control, keeping your personal token secure.
