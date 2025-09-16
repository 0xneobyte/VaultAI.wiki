# ✨ Custom Prompts System

Create powerful, reusable prompts that adapt to your content. The Custom Prompts system transforms VaultAI from a simple chat tool into a personalized AI toolkit tailored to your exact workflow needs.

## 🎯 What Are Custom Prompts?

Custom Prompts are reusable AI instructions that you create once and use forever. They can:
- **Adapt to any content** using smart placeholders
- **Execute instantly** via Command Palette or chat interface
- **Save time** by automating repetitive AI tasks
- **Maintain consistency** in tone and output style

Think of them as your personal AI commands, designed for exactly how you work.

## 🚀 Creating Your First Custom Prompt

### Step 1: Access the Prompt Manager
1. Open **Obsidian Settings** (`Ctrl/Cmd + ,`)
2. Navigate to **Community Plugins → VaultAI**
3. Scroll to **"Custom Prompts"** section
4. Click **"Add Prompt"**

### Step 2: Design Your Prompt
Fill in the prompt details:

**Name**: Short, memorable identifier (e.g., "Blog Intro", "Meeting Summary")
**Description**: What this prompt does (helps with organization)
**Prompt Content**: Your AI instruction with placeholders

### Step 3: Use Smart Placeholders
- **`{{selection}}`** - Currently selected text
- **`{{content}}`** - Full content of current note
- **`{{title}}`** - Current note title

## 🧠 Smart Placeholders Explained

### `{{selection}}` - Selected Text
Perfect for processing specific portions of your content:

```
Analyze this text and identify the main themes: {{selection}}
```

**Use cases:**
- Summarizing paragraphs
- Explaining complex concepts
- Improving specific sentences
- Translating selected passages

### `{{content}}` - Full Note Content
Processes your entire document:

```
Create a comprehensive summary of this note: {{content}}
```

**Use cases:**
- Document summaries
- Creating abstracts
- Generating outlines
- Full-text analysis

### `{{title}}` - Note Title
Uses your note's title for context:

```
Based on the title "{{title}}", suggest 5 key topics to cover in this note.
```

**Use cases:**
- Topic brainstorming
- Content planning
- Title-based suggestions

## 🎨 Powerful Prompt Examples

### 📝 Writing Enhancement

**"Polish Paragraph"**
```
Improve this paragraph for clarity, flow, and engagement while maintaining the original meaning: {{selection}}
```

**"Expand Idea"**
```
Take this concept and expand it with examples, explanations, and supporting details: {{selection}}
```

**"Academic Tone"**
```
Rewrite this text in a formal academic tone suitable for research papers: {{selection}}
```

### 📊 Content Analysis

**"Key Insights"**
```
Analyze this content and extract the 5 most important insights: {{content}}
```

**"Create Outline"**
```
Generate a detailed outline based on this content: {{content}}
```

**"Find Gaps"**
```
Review this content and identify what important information might be missing: {{content}}
```

### 🎯 Productivity Boosters

**"Meeting Action Items"**
```
Extract all action items and decisions from these meeting notes: {{content}}
```

**"Email Draft"**
```
Create a professional email based on these key points: {{selection}}
```

**"Social Media Post"**
```
Turn this content into an engaging social media post: {{selection}}
```

## ⚡ Using Your Custom Prompts

### Method 1: Chat Interface
1. Open VaultAI chat
2. Click the **📝 Prompts** button
3. Select your prompt from the dropdown
4. Watch as placeholders auto-fill with your content

### Method 2: Command Palette
1. Press `Ctrl/Cmd+P`
2. Search for "Custom Prompt: [Your Prompt Name]"
3. Execute instantly - no chat interface needed

### Method 3: Assign Hotkeys
1. Go to **Obsidian Settings → Hotkeys**
2. Search for your custom prompt
3. Assign a keyboard shortcut
4. Execute with a key combination

## 🎯 Advanced Prompt Strategies

### Multi-Step Prompts
Create complex instructions for sophisticated outputs:

```
Analyze this research paper and provide:
1. A 2-sentence summary
2. The main methodology used
3. Key findings (bullet points)
4. Potential limitations
5. Suggestions for future research

Content: {{content}}
```

### Context-Aware Prompts
Design prompts that adapt to different scenarios:

```
Based on the content type and context, provide appropriate feedback:
- For academic writing: Focus on argument strength and evidence
- For creative writing: Focus on narrative flow and engagement
- For business writing: Focus on clarity and persuasiveness

Content: {{selection}}
```

### Role-Based Prompts
Create prompts that assume specific expertise:

```
As an expert editor, review this text and provide:
- Grammar and style improvements
- Suggestions for better word choice
- Recommendations for structure
- Overall readability score

Text to review: {{selection}}
```

## 🔧 Pro Tips for Effective Prompts

**🎯 Be Specific**
- Instead of "improve this", try "improve clarity and remove redundancy"
- Specify the type of output you want (bullet points, paragraphs, etc.)

**📝 Set Context**
- Include role context: "As a marketing expert..."
- Specify the audience: "for beginners" or "for professionals"

**⚡ Use Action Words**
- "Analyze", "Summarize", "Expand", "Improve", "Transform"
- Clear verbs lead to better results

**🎨 Template Patterns**
- **Analysis**: "Analyze X and provide Y in Z format"
- **Transformation**: "Convert X into Y while maintaining Z"
- **Generation**: "Based on X, create Y that includes Z"

## 🔄 Managing Your Prompt Library

### Organization Tips
- **Group by purpose**: Writing, Analysis, Productivity
- **Use clear names**: "Blog-Intro-Generator" vs "Prompt1"
- **Regular cleanup**: Remove unused prompts

### Sharing Prompts
- Export prompt configurations
- Share with team members
- Build organizational prompt libraries

---

> 🎉 **Ready to level up?** Combine Custom Prompts with [Deep Editor Integration](Deep-Editor-Integration) for the ultimate AI-powered writing experience!