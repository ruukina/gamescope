# Linux NVIDIA GPU 4K 환경을 위한 gamescope

🌐 [English](README.md) | 한국어

이 포크는 NVIDIA GPU에서 gamescope를 단독 세션(embedded)으로 실행할 때 발생하는 4K 화면 깨짐, Steam
녹화 중 게임 성능 저하 등의 문제를 수정하는 것이 목적이다.
원본은 [ValveSoftware/gamescope](https://github.com/ValveSoftware/gamescope).

| 문제 | 수정 내용 | 설정 | 기본값 |
|---|---|---|---|
| NVIDIA에서 4K 화면 깜빡임과 깨짐 | [스캔아웃 버퍼를 GBM으로 할당](#스캔아웃-버퍼를-gbm으로-할당) | `gamescope_drm_gbm_scanout` | `0` (꺼짐) |
| 4K 녹화 중 게임 성능 저하 | [NV12 변환을 VRAM에서 처리](#nv12-변환을-vram에서-처리) | 없음 | 항상 적용 |
| 녹화 중 불필요한 GPU 작업 | [녹화 프레임 상한 설정](#녹화-프레임-상한-설정) | `gamescope_pipewire_max_fps` | `0` (무제한) |

설정은 환경 변수이고, gamescope 세션을 시작하기 전에 지정한다.

4K 화면 깨짐에 대한 수정은 [farnoy의 포크](https://github.com/farnoy/gamescope/tree/nvidia-gbm-wayland)를 바탕으로 했으며, 이 저장소의 모든 작업은 Anthropic의 AI
모델인 Claude가 수행했다.

## 스캔아웃 버퍼를 GBM으로 할당

**해결하는 문제:** NVIDIA에서 화면 깜빡임과 깨짐, 특히 4K 해상도

gamescope는 모니터로 내보내는 스캔아웃 버퍼를 Vulkan으로 할당한다. NVIDIA의 스캔아웃 버퍼는 물리적으로
연속된 메모리여야 하는데, Vulkan 할당은 이를 보장하지 않는다.

이 수정은 스캔아웃 버퍼를 연속된 메모리가 보장되는 GBM(Generic Buffer Management)으로 할당한다. GBM은
DRM/KMS에서 쓸 버퍼를 할당하는 Mesa의 API로, NVIDIA 드라이버도 지원하며 KWin도 이 방식을 쓴다.

```
gamescope_drm_gbm_scanout=1
```

**알려진 문제:** 로그에 남는 `CreateScanoutBuffer: GBM allocation failed for 48x48`

GBM으로 할당하지 못한 버퍼는 Vulkan으로 할당한다. 커서처럼 작은 버퍼에서 발생할 수 있으며, 이 로그는
무시해도 된다.

**출처:** 이 수정은 [farnoy의 포크](https://github.com/farnoy/gamescope/tree/nvidia-gbm-wayland)를 바탕으로 한다. 이 포크에서는 적용 범위를 8비트 출력 이미지까지 넓혔다.

## NV12 변환을 VRAM에서 처리

**해결하는 문제:** 4K 녹화 중 GPU 사용률 100%와 게임 성능 저하

Steam은 gamescope가 PipeWire로 내보내는 화면을 NV12 형식으로 받아 인코딩한다. 이를 위해 gamescope는 매
프레임을 RGB에서 NV12로 변환하는데, 변환 셰이더의 입력 텍스처와 출력 버퍼를 모두 시스템 메모리에
할당한다. 셰이더의 텍셀 단위 읽기와 쓰기가 PCIe를 거치면서 병목이 된다.

이 수정은 둘 다 VRAM에 할당한다. 변환을 VRAM 안에서 끝낸 뒤, 완성된 NV12 평면만 시스템 메모리의 캡처
버퍼로 복사한다.

RTX 5080에서 화면 없이 실행한 gamescope(4K 144Hz)와 vkcube로 측정한 결과:

| | 원본 | 이 포크 |
|---|---|---|
| 프레임당 처리 시간 | 약 49ms | 약 2.2ms |
| 초당 처리한 프레임 | 약 21 | 144 |
| GPU 사용률 | 100% | 40% |

정지 화면을 캡처한 프레임은 원본과 바이트 단위로 같다.

## 녹화 프레임 상한 설정

**해결하는 문제:** 녹화에 쓰이지 않는 프레임에 낭비되는 GPU 자원

gamescope는 새 프레임이 나올 때마다 PipeWire로 내보낼 화면을 합성하고 변환해 복사한다. Steam의 녹화 FPS
제한은 gamescope에 전달되지 않으므로, 게임이 144FPS로 실행되고 있으면 gamescope는 초당 144개의 프레임을
처리한다.

이 수정은 초당 처리하는 프레임 수의 상한을 추가한다. 녹화 FPS에 맞춰 설정한다.

```
gamescope_pipewire_max_fps=60
```

- 게임과 모니터 출력의 FPS는 제한하지 않는다.
- PipeWire로 화면을 받는 모든 프로그램에 적용된다. 원격 플레이도 이 경로를 쓰면 포함된다.

## 브랜치

`<버전>-nvidia`는 upstream의 릴리스 태그 `<버전>` 위에 이 수정을 더한 것이다.

## 빌드

[원본 README](../README.md)를 따른다. GBM 할당에는 libgbm(Arch Linux에서는 `mesa`)이 필요하다. 없어도 gamescope는
빌드되지만 이 기능은 빠진다.
