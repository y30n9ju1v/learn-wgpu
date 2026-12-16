# wgpu로 배우는 현대 그래픽스 (Learn wgpu)

Ben Hansen(sotrh)의 오픈소스 튜토리얼 [*Learn wgpu*](https://github.com/sotrh/learn-wgpu)를 한국어 AsciiDoc 도서로 번역한 저장소입니다.

## 구성

- **1부 (기초, 1~9장)**: 윈도우, 서피스, 렌더 파이프라인, 정점·인덱스 버퍼, 텍스처와 바인드 그룹, 유니폼 버퍼와 3D 카메라, 인스턴싱, 깊이 버퍼, OBJ 모델 로딩
- **2부 (중급, 10~13장)**: 블린-퐁 조명, 노멀 매핑과 탄젠트 공간, 개선된 1인칭 카메라, HDR 렌더링·톤 매핑·스카이박스

## 빌드 방법

상위 워크스페이스에서 다음 명령으로 PDF를 빌드하고 검증합니다.

```bash
make render-one BOOK=learn_wgpu
make verify
```

## 라이선스

원저와 동일하게 **MIT License**를 따릅니다 (`LICENSE.md` 참조).
