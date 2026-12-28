# Gemini 코드 리뷰가 참조 문서를 읽지 못한 문제

- 프로젝트: READTHEM
- 기술: GitHub Actions, Gemini

## 문제 상황

2026년 7월 31일, 리팩토링 PR은 `docs/refactoring-rules.md`의 규칙을 지켰는지 Gemini 리뷰가 확인하도록 만들려고 했다. 리뷰가 해당 문서를 읽지 못했다.

## 원인

사용하던 Gemini 코드 리뷰 액션은 PR에서 변경된 파일만 참조했다. 변경하지 않은 규칙 문서는 리뷰에 전달되지 않았다.

## 해결

참조할 문서의 내용을 리뷰 설정 파일 뒤에 덧붙이는 composite action을 만들었다. 문서 경로는 여러 개를 받을 수 있다.

```yaml
- name: Append Refactoring Rules
  if: contains(github.event.pull_request.body, 'Review Refactoring')
  uses: ./.github/actions/build-gemini-review-config
  with:
    output_config_path: .github/gemini-review.generated.yml
    heading: 프로젝트 리팩토링 규칙
    document_paths: |
      docs/review-rules/refactoring-rules.md
      docs/review-rules/software-architecture.md
```

처음에는 PR 제목에 `refactor`가 포함되면 문서를 덧붙였고, 이후 본문에 `Review Refactoring`을 적었을 때 덧붙이도록 바꿨다. 참조 문서에 아키텍처 문서도 추가했다.

## 배운 점

도구를 사용할 때는 어떤 입력을 읽고 동작하는지 알아야 한다.
