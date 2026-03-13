# Markdown Cleaner Viewer v1.1.0

[English](#english) | [한국어](#korean)

---

<a name="english"></a>
## English

A web-based tool for cleaning up messy Markdown documents from AI chat services (ChatGPT, Gemini, Claude, etc.) and previewing them in real-time.

## 🚀 Background

When chatting with AI services like ChatGPT, Claude, or Gemini, the Markdown responses they generate often contain unnecessary blank lines between bullets. Manually removing these is tedious and time-consuming, so I created a tool to automatically clean them up.

Additionally, beyond just removing whitespace, I added a viewer feature that lets you see the rendered results in real-time for a more convenient experience.

## ✨ Key Features

- **Remove blank lines**: Remove unnecessary empty lines or preserve single empty lines
- **Add blank around headings**: Add blank lines before/after headings for better readability
- **Trim leading/trailing spaces**: Remove spaces at the beginning/end of each line
- **Real-time preview**: Toggle between Raw and rendered views (with code highlighting)
- **Drag and drop**: Just drop a Markdown file to auto-load
- **Responsive design**: Supports various screen sizes
- **Clipboard copy**: Copy results with one click
- **File save**: Download results as .md file
- **Theme toggle**: Dark/Light mode support
- **Multi-language**: Korean/English toggle
- **100% Client-side**: Works entirely in the browser, no data sent to servers

## 🛠️ How to Use

1. Visit [https://billyjodev.github.io/md-cleaner/](https://billyjodev.github.io/md-cleaner/)
2. Paste Markdown text in the left panel or drag and drop a file
3. Select options to convert to your desired format
4. View results with Raw/Viewer toggle and copy or save as file
5. Click 🌐 button to toggle Korean/English, 🌙/☀️ button to toggle dark/light mode

### Option Descriptions

| Option | Description |
|--------|-------------|
| Add blank before heading | Add empty line before heading (`#`, `##`, etc.) |
| Add blank after heading | Add empty line after heading |
| Remove all empty lines | Remove all empty lines |
| Preserve single empty line | Collapse consecutive empty lines to one |
| Trim leading/trailing spaces | Remove spaces at beginning/end of each line |

## 🌐 Libraries Used

This project uses the following open-source libraries:

- [markdown-it](https://github.com/markdown-it/markdown-it) (v13.0.2) - Markdown parser
  - License: [MIT License](https://github.com/markdown-it/markdown-it/blob/master/LICENSE)
- [highlight.js](https://highlightjs.org/) (v11.9.0) - Code syntax highlighting
  - License: [BSD 3-Clause License](https://github.com/highlightjs/highlight.js/blob/main/LICENSE)
- [github-markdown-css](https://github.com/sindresorhus/github-markdown-css) (v5.5.1) - GitHub style sheet
  - License: [MIT License](https://github.com/sindresorhus/github-markdown-css/blob/main/license)

## 📦 Installation & Run

### Local Run

```bash
git clone https://github.com/billyjodev/md-cleaner.git
cd md-cleaner
# Open index.html directly in your browser
```

### GitHub Pages Deployment

This project is hosted on GitHub Pages: [https://billyjodev.github.io/md-cleaner/](https://billyjodev.github.io/md-cleaner/)

## 📄 License

This project is released under the [MIT License](LICENSE).

## 🤝 Contributing

Bug reports, feature requests, and pull requests are always welcome!

## 👨‍💻 Author

**billy.jo** - [GitHub](https://github.com/billyjodev)

## 🙏 Acknowledgments

Thanks to all open-source projects that make using AI chat services more convenient.

---

<a name="korean"></a>
## 한국어

AI 채팅 서비스(ChatGPT, Gemini, Claude 등)에서 받은 마크다운 문서를 깔끔하게 정리하고 실시간으로 미리볼 수 있는 웹 기반 도구입니다.

## 🚀 배경

ChatGPT, Claude, Gemini 등 AI 채팅 서비스와 대화할 때, AI가 생성하는 마크다운 응답에는 블릿(bullet) 사이에 불필요한 공백 줄이 포함되어 있습니다. 이를 수동으로 제거하는 것은 번거롭고 시간이 오래 걸리기 때문에, 자동으로 정리해주는 도구를 만들게 되었습니다.

또한 단순히 공백을 제거하는 것을 넘어, 렌더링된 결과를 실시간으로 확인할 수 있는 뷰어 기능을 추가하여 더욱 편리하게 사용할 수 있습니다.

## ✨ 주요 기능

- **공백 라인 제거**: 불필요한 빈 줄 제거 또는 단일 공백 줄 유지
- **제목 주변 공백 추가**: 제목 앞/뒤에 가독성을 위한 공백 추가
- **행 앞뒤 공백 제거**: 각 줄의 시작/끝 공백 제거
- **실시간 미리보기**: Raw 뷰와 렌더링된 뷰 전환 지원 (코드 하이라이팅 포함)
- **드래그 앤 드롭**: 마크다운 파일을 끌어다 놓기만 하면 자동 로드
- **반응형 디자인**: 다양한 화면 크기 지원
- **클립보드 복사**: 결과를 한 번에 복사
- **파일 저장**: 결과를 .md 파일로 다운로드
- **테마 전환**: 다크/라이트 모드 지원
- **다국어 지원**: 한글/영문 전환 기능
- **100% 클라이언트 사이드**: 서버에 데이터 전송 없이 브라우저에서만 작동

## 🛠️ 사용 방법

1. [https://billyjodev.github.io/md-cleaner/](https://billyjodev.github.io/md-cleaner/) 접속
2. 왼쪽 패널에 마크다운 텍스트를 붙여넣거나 파일을 드래그 앤 드롭
3. 옵션을 선택하여 원하는 형식으로 변환
4. Raw/Viewer 토글로 결과를 확인하고 복사 또는 파일로 저장
5. 🌐 버튼으로 한글/영문 전환, 🌙/☀️ 버튼으로 다크/라이트 모드 전환

### 옵션 설명

| 옵션 | 설명 |
|------|------|
| 제목 앞 공백 추가 | 제목(`#`, `##`, etc.) 앞에 빈 줄 추가 |
| 제목 뒤 공백 추가 | 제목 뒤에 빈 줄 추가 |
| 모든 공백 라인 제거 | 모든 빈 줄 제거 |
| 단일 공백 라인 유지 | 연속된 빈 줄을 하나로 압축 |
| 행 앞뒤 공백 제거 | 각 줄의 앞뒤 공백 제거 |

## 🌐 사용 라이브러리

이 프로젝트는 다음 오픈소스 라이브러리를 사용합니다:

- [markdown-it](https://github.com/markdown-it/markdown-it) (v13.0.2) - 마크다운 파서
  - 라이선스: [MIT License](https://github.com/markdown-it/markdown-it/blob/master/LICENSE)
- [highlight.js](https://highlightjs.org/) (v11.9.0) - 코드 문법 강조
  - 라이선스: [BSD 3-Clause License](https://github.com/highlightjs/highlight.js/blob/main/LICENSE)
- [github-markdown-css](https://github.com/sindresorhus/github-markdown-css) (v5.5.1) - GitHub 스타일 시트
  - 라이선스: [MIT License](https://github.com/sindresorhus/github-markdown-css/blob/main/license)

## 📦 설치 및 실행

### 로컬 실행

```bash
git clone https://github.com/billyjodev/md-cleaner.git
cd md-cleaner
# index.html을 브라우저에서 직접 열기
```

### GitHub Pages 배포

이 프로젝트는 GitHub Pages에서 호스팅됩니다: [https://billyjodev.github.io/md-cleaner/](https://billyjodev.github.io/md-cleaner/)

## 📄 라이선스

이 프로젝트는 [MIT License](LICENSE)로 공개됩니다.

## 🤝 기여

버그 리포트, 기능 요청, Pull Request는 언제든지 환영합니다!

## 👨‍💻 작성자

**billy.jo** - [GitHub](https://github.com/billyjodev)

## 🙏 감사의 말씀

AI 채팅 서비스를 더 편하게 사용할 수 있도록 도와주는 모든 오픈소스 프로젝트들에게 감사드립니다.
