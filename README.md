# Scope VP Schema v0.1.0

VP(Virtual Production) 프로덕션 전 단계의 데이터를 기술하는 JSON Schema.  
UE5 Plugin과 Scope Web App이 공유하는 표준 데이터 포맷.

## 구조

```
scope-schema/
├── pre-production/
│   └── project.schema.json     # 프로젝트 · 숏 · Previz · AI Asset · Storyboard
├── production/
│   └── session.schema.json     # 촬영 세션 · 테이크 · 카메라 · 트래킹 · ICVFX · nDisplay
└── post-production/
    └── review.schema.json      # VFX/편집 분류 · 납품 정보
```

## 데이터 연결 구조

```
pre-production  shots[].id
      └──► production  takes[].shot_id
                  └──► post-production  post_reviews[].take_id
```

## 주요 Enum

| 필드 | 값 |
|---|---|
| shot.status | PLANNED · IN_PROGRESS · DONE |
| take.status | OK · NG · CIRCLE |
| take.post_path | VFX · EDIT |
| ai_asset.type | 3D_OBJECT · TEXTURE · MOTION |
| ai_asset.model | Hunyuan3D · Kimodo · other |
| storyboard.camera_direction | WIDE · MEDIUM · CLOSE · ECU |
| storyboard.camera_movement | STATIC · PAN · TILT · DOLLY · CRANE |
| tracking.timecode_source | LTC · INTERNAL |
| vfx.types | CHROMA · CG_ADD · MATTE · CLEANUP · OTHER |
| vfx.priority | HIGH · MEDIUM · LOW |

## 버전

- v0.1.0 — 초안 (2026-04)
