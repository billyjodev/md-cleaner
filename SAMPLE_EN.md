# Markdown Viewer Test

## 1. Text Styles

This is normal text. Testing **bold text**, *italic text*, ***bold italic***, ~~strikethrough~~, and `inline code`.

> This is a blockquote.
> Multiple lines of blockquotes are also supported.
>
> > Nested blockquotes are also supported.

## 2. Lists

### Unordered List
- Item 1
- Item 2
  - Nested Item A
  - Nested Item B
    - Even deeper nesting
- Item 3

### Ordered List
1. First
2. Second
   1. Nested 1
   2. Nested 2
3. Third

### Checklist
- [x] Completed item
- [ ] Incomplete item
- [x] Another completed item

## 3. Code Blocks

### JavaScript
```javascript
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

const result = fibonacci(10);
console.log(`fibonacci(10) = ${result}`);
```

### Python
```python
class Animal:
    def __init__(self, name: str, sound: str):
        self.name = name
        self.sound = sound

    def speak(self) -> str:
        return f"{self.name} says {self.sound}!"

dog = Animal("Dog", "Woof")
print(dog.speak())
```

### HTML
```html
<div class="container">
  <h1>Hello World</h1>
  <p>This is a <strong>test</strong> paragraph.</p>
</div>
```

### JSON
```json
{
  "name": "md-trimmer",
  "version": "1.0.0",
  "features": ["trim", "viewer", "highlight"],
  "enabled": true
}
```

### Code Block Without Language Specified
```
This is a code block without language specification.
It should be displayed as-is.
```

## 4. Tables

| Feature | Supported | Notes |
|---------|:---------:|------|
| Bold text | O | `**text**` |
| Italic | O | `*text*` |
| Strikethrough | O | `~~text~~` |
| Code blocks | O | With syntax highlighting |
| Tables | O | Alignment support |

| Left Align | Center Align | Right Align |
|:-----------|:------------:|------------:|
| AAA | BBB | CCC |
| Data 1 | Data 2 | Data 3 |

## 5. Links and Images

[GitHub](https://github.com) - Regular link

Auto link: https://example.com

![Placeholder Image](https://via.placeholder.com/400x200?text=Test+Image)

## 6. Horizontal Rules

Content above

---

Content below

***

Another divider

## 7. Heading Levels

# H1 Heading
## H2 Heading
### H3 Heading
#### H4 Heading
##### H5 Heading
###### H6 Heading

## 8. HTML Inline

<details>
<summary>Expand/Collapse Test</summary>

This content is visible when clicked.

- Hidden list 1
- Hidden list 2

</details>

<kbd>Ctrl</kbd> + <kbd>C</kbd> keyboard shortcut

You can apply <mark>highlight</mark> to text.

## 9. Emojis and Special Characters

Special characters: &copy; &amp; &lt;tag&gt; &mdash; &hellip;

Unicode: Korean Test / 日本語テスト / English Test

## 10. Complex Structures

> **Code inside blockquote:**
>
> ```bash
> echo "Hello from blockquote"
> ls -la | grep ".md"
> ```
>
> Blockquotes can also contain **lists**:
> - Item A
> - Item B

1. Code inside ordered list:
   ```js
   const x = 42;
   ```
2. Continue ordered list

---

*This file is for testing various rendering features of the Markdown Viewer.*
