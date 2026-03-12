# Markdown Viewer Test

## 1. 텍스트 스타일

일반 텍스트입니다. **굵은 텍스트**, *기울임 텍스트*, ***굵은 기울임***, ~~취소선~~, `인라인 코드`를 테스트합니다.

> 인용문입니다.
> 여러 줄의 인용문도 가능합니다.
>
> > 중첩 인용문도 지원됩니다.

## 2. 목록

### 순서 없는 목록
- 항목 1
- 항목 2
  - 중첩 항목 A
  - 중첩 항목 B
    - 더 깊은 중첩
- 항목 3

### 순서 있는 목록
1. 첫 번째
2. 두 번째
   1. 중첩 1
   2. 중첩 2
3. 세 번째

### 체크리스트
- [x] 완료된 항목
- [ ] 미완료 항목
- [x] 또 다른 완료 항목

## 3. 코드 블록

### JavaScript
```javascript
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

const result = fibonacci(10);
console.log(`피보나치(10) = ${result}`);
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

### 언어 지정 없는 코드 블록
```
이것은 언어를 지정하지 않은 코드 블록입니다.
그대로 표시되어야 합니다.
```

## 4. 테이블

| 기능 | 지원 여부 | 비고 |
|------|:---------:|------|
| 굵은 텍스트 | O | `**text**` |
| 기울임 | O | `*text*` |
| 취소선 | O | `~~text~~` |
| 코드 블록 | O | 구문 강조 포함 |
| 테이블 | O | 정렬 지원 |

| 왼쪽 정렬 | 가운데 정렬 | 오른쪽 정렬 |
|:-----------|:----------:|-----------:|
| AAA | BBB | CCC |
| 데이터 1 | 데이터 2 | 데이터 3 |

## 5. 링크와 이미지

[GitHub](https://github.com) - 일반 링크

자동 링크: https://example.com

![Placeholder Image](https://via.placeholder.com/400x200?text=Test+Image)

## 6. 수평선

위 내용

---

아래 내용

***

또 다른 구분선

## 7. 제목 레벨

# H1 제목
## H2 제목
### H3 제목
#### H4 제목
##### H5 제목
###### H6 제목

## 8. HTML 인라인

<details>
<summary>접기/펼치기 테스트</summary>

이 내용은 클릭하면 보입니다.

- 숨겨진 목록 1
- 숨겨진 목록 2

</details>

<kbd>Ctrl</kbd> + <kbd>C</kbd> 키보드 단축키

텍스트에 <mark>하이라이트</mark>를 적용할 수 있습니다.

## 9. 이모지 및 특수 문자

특수 문자: &copy; &amp; &lt;tag&gt; &mdash; &hellip;

유니코드: 한국어 테스트 / 日本語テスト / English Test

## 10. 복합 구조

> **인용문 안의 코드:**
>
> ```bash
> echo "Hello from blockquote"
> ls -la | grep ".md"
> ```
>
> 인용문 안에 **목록**도 가능:
> - 항목 A
> - 항목 B

1. 순서 목록 안의 코드:
   ```js
   const x = 42;
   ```
2. 순서 목록 계속

---

*이 파일은 Markdown Viewer의 다양한 렌더링 기능을 테스트하기 위한 파일입니다.*
