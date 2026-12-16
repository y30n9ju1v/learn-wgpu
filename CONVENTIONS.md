# 『wgpu로 배우는 현대 그래픽스 (Learn wgpu)』 한국어 번역 가이드

이 문서는 Ben Hansen(sotrh)의 오픈소스 튜토리얼 *Learn wgpu* (MIT)를 출판 수준의 자연스러운 한국어 AsciiDoc(`.adoc`) 도서로 번역하기 위한 지침입니다.

## 1. 문체와 용어

- **기본 문체**: 친절하고 명확한 기술서 **하십시오체(`~합니다`, `~습니다`, `~살펴보겠습니다`)**를 사용합니다.
- **Rust / WGSL 코드**: 원문의 Rust(`[source,rust]`), WGSL(`[source,wgsl]` 또는 `[source,rust]` — Rouge 호환을 위해 `[source,wgsl]` 사용), TOML(`[source,toml]`) 코드는 정확하게 유지합니다. 코드 주석만 필요 시 자연스러운 한국어로 옮깁니다.
- **핵심 용어**:
  - surface → 서피스(surface)
  - adapter / device / queue → 어댑터(adapter) / 디바이스(device) / 큐(queue)
  - render pipeline / render pass → 렌더 파이프라인 / 렌더 패스
  - vertex buffer / index buffer / uniform buffer → 정점 버퍼 / 인덱스 버퍼 / 유니폼 버퍼
  - bind group / bind group layout → 바인드 그룹 / 바인드 그룹 레이아웃
  - texture / texture view / sampler → 텍스처 / 텍스처 뷰 / 샘플러
  - instancing → 인스턴싱
  - depth buffer / depth texture → 깊이 버퍼 / 깊이 텍스처
  - normal mapping / tangent space → 노멀 매핑 / 탄젠트 공간(접선 공간)
  - HDR / tone mapping / skybox / equirectangular → HDR / 톤 매핑 / 스카이박스 / 등장방형도법(equirectangular)

## 2. 한국어 AsciiDoc 작성 규칙

1. **파일 상단 속성**:
   ```asciidoc
   ifndef::imagesdir[:imagesdir: images]
   ifndef::stem[:stem: latexmath]
   ifndef::xrefstyle[:xrefstyle: short]
   ```
2. **비제약 강조**: 한글 조사 앞에서는 반드시 `**굵게**은`, `__기울임__을`, ```` ``코드`` ````를 사용합니다.
3. **이미지**: `images/` 아래 복사된 `tXX-파일명`을 `image::tXX-파일명[대체 텍스트]`로 참조하며 `[[fig-...]]` 및 `.캡션`을 붙입니다.
4. **VuePress 특수 문법 제거**: `<AutoGithubLink/>`, `<WasmExample .../>`, `::: tip ... :::` / `::: warning ... :::`는 각각 생략하거나 AsciiDoc `[TIP]` / `[WARNING]` / `[NOTE]` 어드모니션 블록으로 변환합니다.
5. **수식**: LaTeX 수식은 `latexmath:[...]` (`]`는 `\]`로 이스케이프) 또는 `[stem]` + `++++` 블록으로 작성합니다.
6. **헤더 계층**: 장 제목은 `==`, 절은 `===`, 소절은 `====`, 그 아래는 `=====`를 사용합니다.
