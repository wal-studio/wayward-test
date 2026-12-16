# WAL PC Remote Host
### PC의 연결·파일·이미지 생성 환경을 관리해요

WAL PC Remote Host는 PC와 Android 런처를 연결하고, 원격 Host와 이미지 생성 서비스를 관리하는 Windows 프로그램이에요.

PC에서 최초 설정을 마친 뒤 대시보드에서 필요한 서버를 실행하면 Android 런처에서 같은 Tailscale 계정으로 PC를 확인하고 연결할 수 있어요.

> **권장 시작 순서**: 최초 설정 진행 → Tailscale 로그인 → 사용할 ComfyUI 구성 선택 → 대시보드에서 서버 실행

---

## 01 · 최초 설정

![WAL PC 최초 실행 화면](assets/pc-welcome-crop.svg)

처음 실행하면 안내 화면을 따라 PC 환경을 설정해요. **시작하기**를 눌러 다음 단계로 이동하고, **이전**과 **계속**으로 설정 단계를 이동할 수 있어요.

### ComfyUI 설치 상태 확인

![ComfyUI 설치 상태 선택](assets/pc-existing-comfy-crop.svg)

WAL이 기존 ComfyUI 설치를 확인하면 해당 설치본을 사용할지 선택할 수 있어요. 이미 사용 중인 ComfyUI가 있다면 기존 설치 경로를 활용하는 구성이 적합해요.

### ComfyUI Portable 구성

![ComfyUI Portable 설치 선택](assets/pc-portable-choice-crop.svg)

기존 설치본 대신 별도의 ComfyUI Portable을 구성할 수도 있어요. 설치를 선택하면 설치할 폴더를 지정하는 창이 열려요.

![ComfyUI Portable 설치 폴더 선택](assets/pc-portable-folder-crop.svg)

ComfyUI를 설치하거나 기존 설치본을 사용할 필요가 없다면 이미지팩 중심의 구성을 선택할 수 있어요. 실제 선택지는 최초 설정에서 안내하는 항목을 따라 진행해 주세요.

---

## 02 · PC Connection — 메인 대시보드

![WAL PC Connection 대시보드](assets/pc-dashboard-crop.svg)

대시보드에서는 WAL의 주요 서버 상태와 연결된 기기를 한 화면에서 확인해요.

### Host Server
Android 런처가 PC에 원격으로 접근할 수 있도록 연결 기능을 제공해요. 원격 파일매니저 등 PC 연동 기능을 사용할 때 필요해요.

### ImageGen Server
게임의 이미지 생성 요청을 받아 설정된 이미지 생성 경로로 전달해요.

### Comfy Server
PC의 ComfyUI 실행 상태를 표시해요. ComfyUI를 이미지 생성 경로로 선택했다면 이 서버 상태도 확인해 주세요.

### Connected Devices
같은 Tailscale 네트워크에서 확인되는 연결 기기를 표시해요. **새로고침**을 누르면 기기 목록을 다시 조회해요.

## 03 · 자주 사용하는 버튼

**Start All Servers**  
현재 선택된 구성에 필요한 서버들을 시작해요.

**Remote Host 종료**  
PC 원격 연결 서비스를 종료해요.

**ImageGen 종료**  
이미지 생성 요청 중계 서비스를 종료해요.

**ComfyUI 종료**  
PC의 ComfyUI 서버를 종료해요.

**Comfy UI Folder**  
사용할 ComfyUI 설치 폴더를 지정하거나 변경해요.

**업데이트 확인**  
WAL PC 런처의 업데이트를 확인해요.

**초기 설정으로 돌아가기**  
최초 설정 과정을 다시 열어요.

**진단 보내기**  
문제 해결에 필요한 진단 정보를 전송해요.

**Tailscale 로그인 / 재시도**  
PC의 Tailscale 인증 또는 연결을 진행해요. 화면에 표시되는 계정 상태에 따라 버튼 동작이 달라질 수 있어요.

## 04 · 서버는 각각 관리할 수 있어요

WAL은 원격 연결과 이미지 생성 기능을 구분해 관리해요. Host, ImageGen, ComfyUI는 각각 실행 상태를 확인하고 필요에 따라 개별적으로 종료할 수 있어요.

- Android와 PC를 연결하려면 **Tailscale**과 **Remote Host** 상태를 확인해요.
- PC의 ComfyUI를 사용하려면 **ComfyUI**가 실행 가능한 상태인지 확인해요.
- 이미지 생성 요청 전달이 필요하면 **ImageGen** 상태도 확인해요.

한 기능에 문제가 생겼다고 다른 서버까지 반드시 함께 종료할 필요는 없어요. 사용하려는 기능에 해당하는 서버 상태를 확인해 주세요.

## 05 · Android와 함께 사용하기

1. PC에서 WAL을 실행하고 Tailscale에 로그인해요.
2. 최초 설정에서 기존 ComfyUI, Portable 또는 이미지팩 구성을 선택해요.
3. **Start All Servers**를 눌러 선택한 구성의 서버를 실행해요.
4. Android 런처에서도 같은 Tailscale 계정으로 로그인해요.
5. Android의 접속된 기기 목록에서 PC가 표시되는지 확인해요.

---

**Android 런처 안내:** [WAL Android Launcher 사용 안내 →](android-guide.md)

*화면 이미지는 저장소에 등록된 WAL PC Launcher 화면을 바탕으로 주변 데스크톱 배경을 잘라내어 배치했어요.*