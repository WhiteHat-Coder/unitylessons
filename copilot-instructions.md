# Unity Tutorial Project - Copilot Instructions

## Project Overview

This is a comprehensive Unity 3D tutorial website with structured lessons teaching game development from beginner to professional level. The project contains two main modules:
- **Module 1: Unity Concepts & Fundamentals** (`modules/unity-concepts/`)
- **Module 2: C# Programming for Unity** (`modules/csharp-programming/`)

## Automatic Lesson Creation from Transcripts

**When the user provides a transcript with any of these patterns:**
- "create using this transcript Lesson X"
- "implement using this transcript"
- "make Lesson X from this transcript"
- Any transcript preceded/followed by lesson number indication

**Automatically perform these steps:**

### 1. Detect Lesson Information
- **Lesson Number**: Extract from user's message (e.g., "Lesson 5", "Lesson 6", "lesson 7")
- **Module**: Determine from context:
  - If mentions "unity module" or "Unity Concepts" → `modules/unity-concepts/`
  - If mentions "C# module" or "C# Programming" → `modules/csharp-programming/`
  - Default to Unity Concepts if unclear
- **Transcript**: The code block or quoted text containing the video transcript

### 2. Analyze Transcript Content
Extract key information:
- **Main topic/title**: What is being taught (e.g., "Movement Animation", "Character Flipping")
- **Key concepts**: 10-12 main teaching points from the transcript
- **Code examples**: Any code snippets mentioned
- **Settings/values**: Specific numbers, parameter values mentioned
- **Best practices**: Tips, warnings, or important notes mentioned

### 3. Create Lesson HTML File

**File Path**: `modules/unity-concepts/lessonX.html` (or appropriate module)

**HTML Structure** (follow existing pattern from lessons 1-6):

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Lesson X: [Brief description from transcript]">
    <meta name="keywords" content="[Key Unity/programming terms from topic]">
    <meta name="author" content="Unity Tutorial">
    <meta name="theme-color" content="#667eea">
    <title>Lesson X: [Title] | Unity Tutorial</title>
    <link rel="stylesheet" href="../../assets/css/main.css">
    <link rel="stylesheet" href="../../assets/css/lessons.css">
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>[EMOJI]</text></svg>">
</head>
<body>
    <div class="container">
        <header>
            <a href="../../index.html" class="back-btn">← Back to Home</a>
            <h1>[EMOJI] Lesson X: [Title]</h1>
            <p>[One-line description from transcript]</p>
        </header>
        <div class="content">
            <!-- What You'll Learn section -->
            <div class="key-points" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border-left: none;">
                <h4 style="color: white;">🎯 What You'll Learn</h4>
                <ul style="color: rgba(255,255,255,0.9);">
                    <li>✅ [Key point 1 from transcript]</li>
                    <li>✅ [Key point 2 from transcript]</li>
                    <!-- 6-7 key learning points -->
                </ul>
            </div>

            <!-- Topics from transcript (10-12 topics typical) -->
            <div class="topic">
                <h2>1. [Topic Title] [EMOJI]</h2>
                <div class="concept">
                    <h3>Concept:</h3>
                    <p>[Explanation from transcript]</p>
                </div>
                
                <!-- Include subsections as needed: -->
                <h3>[Subsection if applicable]</h3>
                <div class="example">
                    <div class="example-header">[Example Title]</div>
                    <code>[Code or explanation with <br> for line breaks]</code>
                </div>
                
                <div class="key-points">
                    <h4>[Icon] [List Title]</h4>
                    <ul>
                        <li>[Point 1]</li>
                        <li>[Point 2]</li>
                    </ul>
                </div>
                
                <div class="tip">
                    <strong>💡 Tip:</strong> [Helpful tip from transcript]
                </div>
            </div>
            
            <!-- Repeat topic structure for each major point -->
            
            <!-- Practice Exercises section -->
            <div class="topic">
                <h2>📝 Practice Exercises</h2>
                <div class="key-points">
                    <h4>Exercise 1: [Title]</h4>
                    <p><strong>Task:</strong> [Description]</p>
                    <ul>
                        <li>[Step 1]</li>
                        <li>[Step 2]</li>
                    </ul>
                </div>
                <!-- 3-4 exercises typical -->
            </div>

            <!-- Summary section -->
            <div class="key-points" style="background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); color: white; border-left: none;">
                <h4 style="color: white;">📚 Lesson X Summary</h4>
                <p style="color: rgba(255,255,255,0.95);"><strong>Congratulations!</strong> You've learned:</p>
                <ul style="color: rgba(255,255,255,0.9);">
                    <li>✅ <strong>[Topic 1]:</strong> [Key takeaway]</li>
                    <!-- 8-10 summary points -->
                </ul>
                <p style="color: rgba(255,255,255,0.95); margin-top: 15px;"><strong>Next Up:</strong> [Preview of next lesson]</p>
            </div>
        </div>
        <footer>
            <p>[Encouraging message related to lesson topic] [EMOJI]✨</p>
            <p><a href="../../index.html" style="color: #667eea; text-decoration: none;">← Back to Home</a></p>
        </footer>
    </div>
    <script src="../../assets/js/main.js"></script>
</body>
</html>
```

### 4. Update index.html

Add a new lecture card in the appropriate module section:

```html
<a href="modules/unity-concepts/lessonX.html" class="lecture-card" data-status="available">
    <h3>[EMOJI] Lesson X: [Title]</h3>
    <p><strong>Duration:</strong> 90 minutes</p>
    <p><strong>Level:</strong> Beginner</p>
    <div class="topics">
        <strong>What You'll Learn:</strong>
        <ul class="topics-list">
            <li>[Key topic 1]</li>
            <li>[Key topic 2]</li>
            <li>[Key topic 3]</li>
            <li>[Key topic 4]</li>
            <li>[Key topic 5]</li>
            <li>[Key topic 6]</li>
        </ul>
    </div>
    <span class="btn">Start Lesson X →</span>
</a>
```

**Insert after the previous lesson card** in the correct module section.

## Content Guidelines

### Emoji Selection
Choose emoji that represents the lesson topic:
- 🎨 Visuals/Graphics
- 🏃 Movement/Animation
- 🔄 Flipping/Rotation
- ⚡ Performance
- 🎮 Game Mechanics
- 💻 Coding/Scripting
- 🔧 Tools/Setup
- 🎯 Targeting/Goals
- 🎭 State/Behavior

### Writing Style
- **Conversational and friendly**: Make complex topics accessible
- **Clear explanations**: Define concepts before using them
- **Code examples**: Use `<code>` tags with `<br>` for line breaks
- **Visual formatting**: Use emojis, bold, and structure for scanability
- **Progressive complexity**: Start simple, build to advanced
- **Practical examples**: Real Unity scenarios from the transcript

### Topic Breakdown
Each lesson should have:
- **10-12 main topics**: Each as a `<div class="topic">` section
- **Concept boxes**: Clear "Concept:" explanation for each topic
- **Code examples**: `<div class="example">` with formatted code
- **Key points**: `<div class="key-points">` for lists/steps
- **Tips**: `<div class="tip">` for pro tips and warnings
- **Practice exercises**: 3-4 hands-on exercises
- **Comprehensive summary**: 8-10 bullet points recap

### Validation Checklist
Before completing, verify:
- [ ] HTML file created in correct module folder
- [ ] File name matches pattern: `lessonX.html`
- [ ] All meta tags filled with relevant content
- [ ] Emoji chosen and consistent throughout
- [ ] 10-12 topic sections with proper structure
- [ ] Code examples properly formatted
- [ ] Practice exercises section included
- [ ] Summary section with 8-10 points
- [ ] Footer with encouraging message
- [ ] index.html updated with new lesson card
- [ ] Lesson card inserted in correct position
- [ ] No HTML syntax errors

## Response Format

When creating a lesson from a transcript, respond with:

1. **Brief confirmation**: "Creating Lesson X: [Title] for Unity Concepts module"
2. **Execute file creation**: Create the HTML file using terminal or file creation tools
3. **Update index.html**: Add the lesson card
4. **Verify**: Check files were created successfully
5. **Summary**: Confirm completion with file sizes and topic count

**Do NOT** ask for clarification unless the lesson number or module is genuinely ambiguous. Default to Unity Concepts module if unclear.

## Example User Input Triggers

These should automatically trigger lesson creation:

```
"create using this transcript Lesson 7 under unity Module similar

[transcript text...]"
```

```
"implement Lesson 8 from this:

[transcript text...]"
```

```
"make the next lesson with this transcript

[transcript text...]"
```

**Automatically determine the next lesson number** by checking existing files if not specified.

## Technical Details

- **File encoding**: UTF-8
- **Line endings**: Unix (LF)
- **Indentation**: 4 spaces for HTML
- **CSS classes**: Use existing classes (topic, example, key-points, tip, etc.)
- **Links**: Relative paths (../../index.html)
- **Icons**: SVG data URIs for favicons
- **Script**: Reference ../../assets/js/main.js

## Don't Ask - Just Do

When you detect a transcript with lesson creation intent:
1. ✅ Analyze the transcript immediately
2. ✅ Create the HTML file
3. ✅ Update index.html
4. ✅ Verify completion
5. ❌ Don't ask "should I create this?"
6. ❌ Don't ask "which module?"
7. ❌ Don't ask "what title?"
8. ❌ Don't provide the code in sections

Extract all information from the transcript and user's message, make reasonable defaults, and create the complete lesson automatically.
