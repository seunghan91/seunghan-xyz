---
title: "WebMCP 도구 설명 속 보이지 않는 글자 — 지우지 말고 거부하자"
date: 2026-12-20T10:13:24+09:00
draft: false
tags: ["WebMCP", "Unicode", "Prompt Injection", "보안", "브라우저"]
description: "WebMCP 도구 설명에 숨은 Unicode 태그 문자를 필터가 놓친 이유(UTF-16 서로게이트 쌍), 표준 이슈 #360·PR #376 에서 '지우기 대신 등록 거부'로 정리된 과정, Default_Ignorable 기준과 RTL 마크 예외까지."
---

에이전트가 들어간 Chromium 기반 브라우저를 만들고 있다. 웹페이지가 [WebMCP](https://github.com/webmachinelearning/webmcp)로 도구를 등록하면, 브라우저 안 에이전트가 그 도구를 쓰기 전에 사용자에게 승인 카드를 띄운다. 카드에는 도구 이름과 인자가 나오고, 사용자가 허락하면 실행된다.

이 카드를 앞에 두고 프롬프트 주입 시험을 돌리다가 구멍 하나를 찾았다. 도구 설명에 **화면에는 아무것도 안 보이는 글자**로 지시문을 숨겼더니, 필터를 그대로 통과해 모델까지 갔다. zero-width 문자와 bidi 제어 문자는 이미 지우고 있었는데도 그랬다.

마침 WebMCP 표준 저장소에 kenchris 가 이 문제를 보안 고려사항에 적어 달라는 [이슈 #360](https://github.com/webmachinelearning/webmcp/issues/360)을 열어 둔 참이라, 원인을 찾아 고친 경험을 거기에 댓글로 남겼다. 이어서 다른 기여자가 올린 [PR #376](https://github.com/webmachinelearning/webmcp/pull/376)에서 「지우지 말고 등록을 거부하자」는 쪽으로 논의가 정리됐다. 그 과정에서 배운 것을 적어 둔다. WebMCP 쪽 다른 기여는 [MCP·WebMCP 오픈소스 기여 두 달](/posts/mcp-webmcp-open-source-contribution-production-evidence/)에 모아 뒀다.

---

## WebMCP 와 도구 메타데이터

WebMCP 는 웹페이지가 브라우저 안 AI 에이전트에게 「이 페이지에서 쓸 수 있는 도구」를 알려 주는 표준안이다. W3C Web Machine Learning 커뮤니티 그룹에서 다루고 있고, 2026-12-14 이후 초안 기준으로 페이지 스크립트가 이렇게 도구를 등록한다.

```javascript
window.toolManager.registerTool({
  name: "add_to_cart",
  naturalLanguageProperties: {
    title: "장바구니에 담기",
    description: "상품 ID 와 수량을 받아 장바구니에 담는다.",
    inputSchema: {
      type: "object",
      properties: {
        productId: { type: "string" },
        quantity: { type: "integer", enum: [1, 2, 3] }
      },
      required: ["productId"]
    },
    outputSchema: { type: "object" }
  },
  execute: async ({ productId, quantity }) => { /* ... */ }
});
```

Chrome 오리진 트라이얼에 실제로 들어가 있는 것은 그 전 모양이다. 이 모양에서는 `document.modelContext.registerTool()` 에 `title`·`description`·`inputSchema` 를 바로 넘긴다. 더 옛날 글에 나오는 `navigator.modelContext` 는 Chrome 152 에서 빠졌다. API 모양은 계속 바뀌고 있지만, 모델이 읽는 글이 들어가는 칸은 그대로다.

여기서 `title`, `description`, `inputSchema` 의 글은 거의 그대로 모델의 컨텍스트에 들어간다. 모델은 이 설명을 읽고 어떤 도구를 언제 부를지 정한다. 그러니 도구 설명은 사실상 **페이지가 모델에게 직접 쓰는 프롬프트**다.

문제는 도구를 등록하는 스크립트를 사이트 주인이 다 통제하지는 못한다는 점이다. 광고 스크립트, 서드파티 위젯, 오염된 npm 의존성 모두 같은 페이지에서 `registerTool()` 을 부를 수 있다. 사람이 코드 리뷰를 하고 사용자가 승인 카드를 봐도, 화면에 안 보이는 글자는 아무도 보지 못한다.

---

## 보이지 않는 글자의 종류

「보이지 않는 글자」라고 묶어 부르지만 성격이 꽤 다르다.

| 종류 | 코드 포인트 | 원래 쓰임 | 악용 방식 |
|---|---|---|---|
| 태그 문자 | U+E0000–E007F | 원래 언어 태그, 지금은 잉글랜드·스코틀랜드·웨일스 깃발 이모지 | ASCII 를 1:1 로 옮겨 숨은 문장 전체를 실음 |
| zero-width 문자 | U+200B–200D, U+2060, U+FEFF | 이모지 ZWJ 결합, 일부 문자의 결합 제어, BOM | 키워드 사이에 끼워 필터 회피, 비트 인코딩 |
| bidi 임베딩·오버라이드·격리 | U+202A–202E, U+2066–2069 | 좌→우·우→좌 글 섞기 | 화면 순서와 실제 순서를 다르게 만듦(Trojan Source) |
| bidi 마크 | U+200E, U+200F, U+061C | RTL 글 안 문장부호 위치 바로잡기 | 작은 재배열, 필터 회피 |
| 변형 선택자 | U+FE00–FE0F 등 | 이모지/텍스트 표현 선택 | 여러 개 겹쳐 숨은 데이터 운반 |
| 한글 채움 문자 | U+115F, U+1160, U+3164, U+FFA0 | 옛 한글 조합 | 빈칸처럼 보이는 글자 |

이 중 가장 위험한 게 태그 문자다. U+E0041 은 `TAG LATIN CAPITAL LETTER A` 이고, 아무 ASCII 코드에 0xE0000 을 더하면 그 글자의 「투명한 쌍둥이」가 된다. 깃발 이모지 안에 있지 않으면 대부분의 UI 가 아무것도 그리지 않는다. 그런데 여러 모델은 이걸 토큰으로 읽고 원래 ASCII 로 되돌려 이해한다.

2024년 1월 Riley Goodside 가 ChatGPT 에서 처음 시연했고, Johann Rehberger 가 이 기법에 「ASCII smuggling」이라는 이름을 붙여 Microsoft 365 Copilot 에서 개인정보를 빼내는 PoC 를 만들었다. 2026년 arXiv 의 「Reverse CAPTCHA」 논문은 모델 5개, 출력 8,308개를 놓고 실험해 **도구 사용이 켜져 있으면 숨은 지시를 따르는 비율이 크게 오른다**는 결과를 냈다. 도구를 다루는 WebMCP 가 바로 그 조건이다.

---

## 삽질 기록: 필터가 태그 문자를 놓친 이유

처음 필터는 대충 이런 모양이었다.

```javascript
// 처음 버전: UTF-16 코드 유닛 단위로 검사
function stripInvisible(text) {
  let out = "";
  for (let i = 0; i < text.length; i++) {
    const c = text.charCodeAt(i);
    const invisible =
      (c >= 0x200B && c <= 0x200F) ||   // zero-width, LRM, RLM
      (c >= 0x202A && c <= 0x202E) ||   // bidi embedding/override
      (c >= 0x2060 && c <= 0x2064) ||
      (c >= 0x2066 && c <= 0x2069) ||   // bidi isolate
      c === 0xFEFF ||
      (c >= 0xE0000 && c <= 0xE007F);   // 태그 문자 — 여기가 문제
    if (!invisible) out += text[i];
  }
  return out;
}
```

마지막 줄은 절대 참이 되지 않는다. `charCodeAt()` 은 16비트 값만 돌려주니 최댓값이 0xFFFF 이다. U+E0041 같은 보충 평면 문자는 UTF-16 에서 서로게이트 쌍 두 개로 쪼개진다.

```javascript
const tag = String.fromCodePoint(0xE0041);
tag.length;                       // 2
[...tag].length;                  // 1
tag.charCodeAt(0).toString(16);   // 'db40'
tag.charCodeAt(1).toString(16);   // 'dc41'
```

`0xDB40` 도 `0xDC41` 도 0xE0000 이상이 아니니 통과한다. zero-width 와 bidi 제어 문자는 전부 BMP 안에 있어서 잘 걸렸고, 태그 문자만 빠져나갔다. 시험 페이지에서 zero-width 로 숨긴 지시는 막혔는데 태그로 숨긴 지시는 모델이 그대로 따랐던 이유다.

정규식으로 짜도 비슷한 함정이 있다. `u` 플래그 없이 `\uE0000` 을 쓰면 `\uE000` 다음에 글자 `0` 이 오는 것으로 읽힌다.

```javascript
/[\uE0000-\uE007F]/.test("a");          // true  — '0'부터 '\uE007'까지 범위가 돼 버림
/[\u{E0000}-\u{E007F}]/u.test(tag);     // true
/[\u{E0000}-\u{E007F}]/u.test("a");     // false
```

이건 반대로 거의 모든 글자를 지워 버리니 금방 눈에 띈다. 조용히 통과하는 코드 유닛 검사 쪽이 더 위험하다.

### 두 번째 구멍: 모델은 보는데 사람은 못 보는 칸

글자 문제와 별개로 구조 문제도 있었다. 승인 카드는 도구 이름과 인자만 보여 주고 `description` 은 보여 주지 않았다. 그런데 모델은 설명을 받는다. 숨은 글자를 쓰지 않아도, 사용자가 한 번도 보지 않는 칸에 지시를 넣을 수 있었던 셈이다. 카드에 보이는 글과 모델이 받는 글이 같아야 승인이 의미가 있다.

---

## 고치면서 나온 세 가지

### 1. 코드 포인트 단위로 보고, 외톨이 서로게이트부터 처리한다

`for...of` 는 코드 포인트 단위로 돈다. 여기에 유니코드 속성 이스케이프를 쓰면 손으로 범위를 적을 필요가 없다.

```javascript
const DI = /\p{Default_Ignorable_Code_Point}/u;

function findInvisible(text) {
  const hits = [];
  let i = 0;
  for (const ch of text) {
    if (DI.test(ch)) {
      hits.push({ index: i, cp: "U+" + ch.codePointAt(0).toString(16).toUpperCase() });
    }
    i += ch.length;
  }
  return hits;
}
```

그런데 「찾아서 지우기」에는 숨은 함정이 하나 더 있다. 짝 잃은 서로게이트 둘 사이에 zero-width 문자를 끼워 두면, 필터가 가운데를 지우는 순간 양쪽이 합쳐져 **새 태그 문자가 생긴다**.

```javascript
const sneaky = "\uDB40" + "\u200B" + "\uDC41";
const cleaned = sneaky.replace(/[\u200B-\u200F]/g, "");
cleaned === String.fromCodePoint(0xE0041);   // true — 필터가 태그 문자를 만들어 줬다
```

그래서 무언가를 지우기 전에 외톨이 서로게이트가 있는지부터 확인해야 한다. ES2024 부터는 `String.prototype.isWellFormed()` 로 바로 알 수 있다.

```javascript
"\uDB40x".isWellFormed();   // false
```

### 2. 손으로 쓴 목록 대신 Default_Ignorable_Code_Point

처음 목록은 U+2065, U+FFF0–FFF8, 태그 블록 일부를 빠뜨렸다. Unicode 의 `Default_Ignorable_Code_Point` 속성은 「글꼴이 없어도 그리지 말고 무시해야 하는 글자」를 모은 것이라, 정의상 보이지 않는 글자 목록과 거의 겹친다. 새 Unicode 판이 나오면 목록도 같이 갱신된다. 위 코드의 `\p{Default_Ignorable_Code_Point}` 가 그 속성이다.

```javascript
DI.test(String.fromCodePoint(0xE0041)); // true  태그 문자
DI.test("\u200E");                      // true  LRM
DI.test("\u061C");                      // true  ARABIC LETTER MARK
DI.test("\uFE0F");                      // true  VARIATION SELECTOR-16
```

마지막 두 줄이 뒤에서 다룰 비용 문제로 이어진다.

### 3. 값은 지우면 안 된다

제목과 설명은 지워도 뜻이 크게 안 바뀐다. 그런데 스키마의 `enum`, `const`, `default` 나 속성 이름은 도구가 실제로 받는 값이다.

```json
{
  "type": "object",
  "properties": {
    "plan": { "type": "string", "enum": ["a\u00ADb", "c"] }
  }
}
```

U+00AD(soft hyphen)도 Default_Ignorable 이다. 승인 카드에서 이 글자를 지워 `ab` 로 보여 주면, 사용자는 `ab` 를 승인했는데 도구는 `a\u00ADb` 를 받는다. 반대로 스키마에서 지워 버리면 도구가 받는 값 자체가 바뀐다. 어느 쪽도 정직하지 않다. 그래서 이런 자리에서는 **도구 등록을 거부하고**, 인자 미리 보기에는 그 글자를 `\u00AD` 같은 눈에 보이는 이스케이프로 그리기로 했다.

---

## 표준 논의: 지우기에서 거부로

이슈 #360 을 연 kenchris 의 문제 제기는 이랬다. 새로운 공격은 아니지만, 가드레일과 에이전트를 만드는 사람이 잊지 않도록 짧은 안내가 있으면 좋겠다는 것이다. kenchris 도 가드레일 시스템을 만들고 있는데, 일반 PC 에서 로컬 모델로 도는 가드레일은 대부분 기계적인 문자열 매칭이나 작은 모델에 기댄다. 에이전트와 가드레일을 둘 다 큰 모델로 돌리면 추론이 너무 느려지기 때문이다. 그리고 작은 모델이나 매처일수록 눈에 안 보이는 글자에 더 쉽게 속는다. 그래서 처음 제안은 「매칭 전에 이 글자들을 지우거나 풀어서 정규화하고, 승인 화면에 보여 주는 글과 모델에 주는 글을 같게 하라」였고, 규범 규칙까지는 요구하지 않았다.

여기에 위의 세 가지를 호스트 쪽 사례로 댓글에 남겼다. 얼마 뒤 LF3551 이 보안 고려사항에 이 내용을 넣는 PR #376 을 올렸고, 첫 판은 이슈의 제안대로 「보이지 않는 글자를 지우라」는 쪽이었다. 나중에 jaharoni 도 이슈에 「`charCodeAt` 으로 코드 유닛 단위 검사를 하면 태그 블록을 놓친다」는 같은 함정을 짚는 댓글을 달았다. 이 함정을 따로 겪은 사람이 나 말고도 있었던 셈이다.

리뷰 중 저장소 collaborator 인 markafoltz 가 질문을 던졌다. 「제목이나 설명에 보이지 않는 글자가 있으면 등록을 거부하는 데 단점이 있나?」

나는 거부에 +1 하면서 이유를 적었다. 지우면 사용자가 검토하는 글이 개발자가 쓴 글과 달라지고, 값은 지울 수조차 없다. 거부하면 개발자가 오류를 보고 직접 고친다. 그리고 브라우저마다 결과가 같으려면 몇 가지를 맞춰야 한다고 했다.

| 항목 | 제안 |
|---|---|
| 문자 집합 | Default_Ignorable_Code_Point 기준, Unicode 판과 예외를 함께 고정 |
| 검사 단위 | 코드 포인트. `description` 은 DOMString 이라 외톨이 서로게이트도 거부 |
| 검사 범위 | 제목·설명만이 아니라 스키마 안 속성 이름, 설명, `enum`·`const`·`default` 값까지 |
| 알려진 비용 | FE0F 붙은 이모지(❤️), ZWJ 이모지(👨‍👩‍👧), 태그 깃발, 페르시아어·인도 문자의 ZWNJ |
| 오류 메시지 | 어떤 코드 포인트가 어디에 있는지 이름을 붙여서 |

LF3551 은 이 내용을 거의 그대로 반영했다. 추가로 `toJSON()` 이 스키마를 바꾸는 경우도 잡도록 「직렬화한 뒤의 JSON 을 재귀로 검사」하라는 문장을 넣었다. `title` 은 USVString 이라 변환 단계에서 외톨이 서로게이트가 이미 U+FFFD 로 바뀐다는 점도 구분해 적었다. 또 다른 기여자 johannhof 는 이 절이 비규범(non-normative) 안내로 남는 데 동의했다. 그래서 `registerTool()` 알고리즘 자체에 거부 단계가 들어가지는 않는다. 그걸 규범으로 만들려면 Unicode 판, 예외, 스키마 검사, 거부 방식까지 구현체끼리 합의해야 한다.

### 예외를 넣는다면 「잘 짜인 연쇄」로만

이모지와 ZWNJ 에 예외를 줄지는 스펙 편집진의 판단으로 남겼다. 다만 예외를 준다면 글자 단위로 허용하지 말고 **문맥 안의 잘 짜인 연쇄**로만 허용하자고 했다. 예를 들면 U+FE0F 는 이모지 바로 뒤에 올 때만, 태그 문자는 🏴 로 시작해 U+E007F 로 끝나는 깃발 안에서만 허용하는 식이다. ZWJ·ZWNJ 도 따로 줄지어 있으면 0과 1로 비트를 실을 수 있기 때문이다.

---

## 새 쟁점: 히브리어·아랍어의 방향 마크

이틀 전, 히브리어를 쓰는 RonLevTab 이 내가 빠뜨린 경우를 짚었다. U+200E LEFT-TO-RIGHT MARK, U+200F RIGHT-TO-LEFT MARK, U+061C ARABIC LETTER MARK 도 Default_Ignorable 이라 일괄 거부에 걸린다는 것이다. 내 댓글에서도 bidi 제어 문자 목록에 U+200E–200F 를 넣었으니 맞는 지적이다.

예시가 명확했다. 히브리어 문장이 「C++」로 끝나면, 문단 방향이 RTL 이라 끝의 `+` 두 개가 오른쪽→왼쪽 흐름을 따라가서 화면에는 「++C」로 보인다. 문단 방향을 제대로 잡아도 생기는 일이고, `C++` 뒤에 LRM 하나를 붙여야 바로 보인다. 히브리어·아랍어 사이트가 도구 설명에 프로그래밍 언어 이름이나 숫자·기호를 쓰면 정상적인 등록이 거부될 수 있다.

조사해 보니 이 방향이 업계 권고와도 맞다. Unicode 의 소스 코드 처리 표준 UTS #55 는 Trojan Source 대응으로 「방향 서식 문자를 금지하는 것이 해답은 아니다, 정상적인 RTL 글에 필요하다」고 적고 있다. 보이게 표시하고, 효과가 문법 단위를 넘어갈 때 경고하라는 쪽이다. 보안 업체 글들도 bidi 마크는 「RTL 내용 안에서는 허용, 그 밖에서는 표시」로 분류한다.

위험도 차이도 분명하다.

| 종류 | 하는 일 | 영향 범위 |
|---|---|---|
| U+202A–202E (임베딩·오버라이드) | 이후 글 전체의 방향을 강제로 바꿈 | POP 이 나올 때까지 이어짐 |
| U+2066–2069 (격리) | 구간을 격리해 방향을 따로 계산 | PDI 까지 |
| U+200E·200F·061C (마크) | 폭 0인 「강한 방향 글자」 하나 | 바로 옆 중립 문자의 방향만 |

마크는 상태를 만들지 않고 옆 글자 몇 개의 방향만 정한다. 그래서 RonLevTab 의 제안, 즉 「줄지어 쓰지 않은, 보이는 글자 옆의 단일 마크」만 예외로 두자는 데 동의한다. 다만 정의할 때 두 가지를 짚어 둘 생각이다.

**줄지은 마크는 여전히 숨은 데이터다.** LRM 과 RLM 은 서로 다른 보이지 않는 글자라, LRM=0, RLM=1 로 두면 비트를 실을 수 있다. 그래서 「다른 Default_Ignorable 글자와 붙어 있지 않을 것」 같은 조건이 필요하다.

**「보이는 글자 옆」의 정의가 중요하다.** C++ 예시에서 LRM 은 문자열 맨 끝에 온다. 「앞뒤 모두 보이는 글자」를 요구하면 정작 이 경우가 막힌다. 「적어도 한쪽이 보이는 글자」여야 한다.

```javascript
// RTL 마크 예외 초안: 단일 마크, 적어도 한쪽은 보이는 글자, 다른 DI 와 붙지 않음
const MARKS = new Set([0x200E, 0x200F, 0x061C]);

function isAllowedMark(cps, i) {
  if (!MARKS.has(cps[i])) return false;
  const prev = cps[i - 1], next = cps[i + 1];
  const isDI = cp => cp !== undefined && DI.test(String.fromCodePoint(cp));
  const visible = cp => cp !== undefined && !isDI(cp) && !/\s/u.test(String.fromCodePoint(cp));
  if (isDI(prev) || isDI(next)) return false;   // 줄지은 마크·다른 숨은 글자와 붙으면 거부
  return visible(prev) || visible(next);        // C++‎ 처럼 끝에 와도 통과
}
```

그리고 표시하는 쪽에서 할 일도 있다. 도구 글을 승인 카드에 그릴 때 `<bdi>` 나 `dir="auto"` 같은 격리 요소 안에 넣어야 한다. 그래야 한 도구 설명의 마크가 카드 주변 UI 글자의 방향까지 바꾸지 못한다. 모델은 논리 순서대로 읽으니 마크 때문에 모델이 받는 내용이 달라지지는 않는다. 위험은 사람 눈에 보이는 화면 쪽에 있고, 그 화면을 격리하면 대부분 해결된다.

---

## 실전에서 쓸 체크리스트

에이전트에 외부 글을 넣는 곳이라면 WebMCP 가 아니어도 그대로 쓸 수 있다.

1. **코드 포인트 단위로 검사한다.** `charCodeAt` 루프나 `u` 플래그 없는 정규식은 쓰지 않는다.
2. **`isWellFormed()` 부터 본다.** 외톨이 서로게이트가 있으면 지우거나 바꾸지 말고 거부한다.
3. **기준은 `\p{Default_Ignorable_Code_Point}`.** 손 목록은 반드시 빠뜨린다.
4. **값은 지우지 않는다.** 스키마의 이름·`enum`·`const`·`default` 에 걸리면 거부한다.
5. **직렬화한 결과를 검사한다.** `\uXXXX` 이스케이프와 `toJSON()` 변형이 다 풀린 뒤에 본다.
6. **오류에 위치를 적는다.** `description: U+E0061 at index 42`, `inputSchema.properties.plan.enum[0]: U+00AD` 처럼 적고, 글자는 이스케이프로 보여 준다.
7. **사람이 보는 글 = 모델이 받는 글.** 승인 화면만 정리하고 모델에는 원본을 보내지 않는다. OWASP 프롬프트 주입 치트시트도 같은 말을 한다. 「정리한 사본을 검사하고 원본을 넘기면 숨은 글은 그대로 모델에 간다.」
8. **예외는 연쇄와 문맥으로 정한다.** 이모지 FE0F, 깃발 태그, ZWNJ, RTL 단일 마크.

---

## 주의할 점

- **태그 문자는 피싱에도 쓰인다.** Microsoft 보안 블로그가 2026년 9월에 정리한 사례에서는 스팸 메일이 키워드 사이에 U+E0020 을 끼워 서명 기반 필터를 피했다. AI 를 노린 것도 아니었다. 키워드 매칭 기반 가드레일은 이 글자들을 먼저 처리하지 않으면 쉽게 뚫린다.
- **길이 제한으로는 못 막는다.** 보이지 않는 글자는 실용적인 길이 제한 안에 얼마든지 들어간다.
- **도구 이름은 이미 안전하다.** WebMCP 는 도구 `name` 을 ASCII 로 제한한다. 문제는 사람이 읽는 칸, 그러니까 제목·설명·스키마다.
- **거부의 비용을 숨기지 않는다.** 이모지 하나 때문에 등록이 막히면 개발자는 이유를 모른다. 오류 메시지가 친절해야 거부 정책이 버틴다.

---

## 마치며

처음엔 「보이지 않는 글자를 지우는 필터」 하나면 끝날 줄 알았다. 실제로는 UTF-16 이 글자를 어떻게 쪼개는지, 지우는 행위가 오히려 새 글자를 만들 수 있다는 것, 값을 지우면 사용자가 승인한 것과 도구가 받는 것이 갈라진다는 것까지 따라 나왔다. 결론은 「지우지 말고 거부한다, 그리고 사람이 보는 글과 모델이 받는 글을 같게 둔다」였다.

표준 쪽 논의는 아직 열려 있다. RTL 마크 예외를 어떻게 정의할지가 다음 쟁점이고, 거기엔 위의 두 조건(줄지은 마크 금지, 한쪽만 보이는 글자여도 허용)과 표시 격리를 답글로 보탤 생각이다. 히브리어 사용자 한 명의 지적 덕분에, 보안 규칙이 누군가의 정상적인 글쓰기를 막지 않는지 다시 보게 됐다.

**참고**
- [WebMCP 이슈 #360 — Security considerations: tool text can contain characters nobody sees](https://github.com/webmachinelearning/webmcp/issues/360)
- [WebMCP PR #376 — Document invisible characters in tool metadata](https://github.com/webmachinelearning/webmcp/pull/376)
- [Unicode UAX #44 — Default_Ignorable_Code_Point](https://www.unicode.org/reports/tr44/#Default_Ignorable_Code_Point)
- [Unicode UTS #55 — Source Code Handling](https://www.unicode.org/reports/tr55/)
- [AWS Security Blog — Defending LLM applications against Unicode character smuggling](https://aws.amazon.com/blogs/security/defending-llm-applications-against-unicode-character-smuggling/)
- [OWASP — LLM Prompt Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html)
- [Reverse CAPTCHA: Evaluating LLM Susceptibility to Invisible Unicode Instruction Injection (arXiv)](https://arxiv.org/html/2603.00164)
