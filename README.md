이 빌드는 PiecePlay 앱의 LGPL 준수용이다. (This build exists for the PiecePlay app's LGPL compliance.)

# pieceplay-libvlc

GPL 구성요소를 뺀 LibVLC for Android 빌드와 그 소스다. PiecePlay 앱이 쓰는 `libvlc.so`를
누구나 같은 소스와 스크립트로 다시 만들 수 있게 하려고 공개한다.

## 원본 출처

| 구성요소 | 출처 | 기준 |
|---|---|---|
| libvlcjni (Java/JNI 바인딩, 빌드 스크립트) | https://code.videolan.org/videolan/libvlcjni | 브랜치 `libvlcjni-3.x`, 커밋 `81bb02b` ("Bump vlc 3 version", Maven `org.videolan.android:libvlc-all:3.7.5`에 해당) |
| VLC | https://code.videolan.org/videolan/vlc | 브랜치 `3.0.x`, 커밋 `ac6c2a405d652b5576128ceb9fec2c342f0e83ec` |
| VLC 패치 | 이 저장소 `libvlc/patches/0001`~`0024`, `0026`, `0028`, `0029`, `0030`, `0031`, `0032` | `0001`~`0020`은 libvlcjni 원본 그대로, `0021`(재현 빌드)·`0022`(FFmpeg aarch64 GPL 파일 제외)·`0023`(mp4 단일 트랙 미리 읽기)·`0024`(Chromecast 길이·볼륨)·`0026`(Chromecast 로그에서 URL·제목 제외)·`0028`(Chromecast 실행 취소 시 1회 재시도)·`0029`(Chromecast Direct Play)·`0030`(Chromecast HLS VOD, 자막 같은 보조 입력은 LOAD하지 않음)·`0031`(Chromecast 연결을 끊을 때 TV 재생 정지·수신 앱 종료)·`0032`(Direct Play 원본 파일은 TV에만)는 이 저장소에서 더한 것. 시험용 `libvlc/patches-test/`는 정식 빌드에 적용하지 않는다. `buildsystem/get-vlc.sh`가 `git am`으로 적용한다 |
| contrib(외부 라이브러리) | VLC `contrib/src/*` 규칙이 받는 각 프로젝트의 원본 tarball | `make fetch`가 받는다. 체크섬은 VLC `contrib/src/*/SHA512SUMS` |

이 저장소의 `main`은 libvlcjni 원본 이력 위에 아래 패치 커밋만 더한 것이다(`git log 81bb02b..main`).
원본 libvlcjni README는 [README.libvlcjni.md](README.libvlcjni.md)에 그대로 두었다.

## 라이선스

- libvlcjni: LGPL-2.1 ([LICENSE](LICENSE), [libvlc/COPYING.LIB](libvlc/COPYING.LIB)).
- VLC(libvlc, libvlccore, 이 빌드에 남는 모듈): LGPL-2.1-or-later.
- contrib: 각 프로젝트 라이선스(LGPL-2.1, BSD, MIT, ISC, zlib, FreeType License 등). `--license a`이면 VLC contrib
  규칙이 GPL 또는 (L)GPLv3로 표시한 패키지(x264, dvdnav, gnutls 등)는 빌드되지 않는다. **그러나 이 표시는 패키지
  단위라, GPL 조건 없이 들어가는 패키지 안에 GPL 파일이 섞인 경우는 막지 못한다.** 실제로 `3.7.5-lgpl.1`과
  `3.7.5-lgpl.2`에는 zvbi 0.2.44의 GPL-2 파일 `src/packet-830.c`가 링크되어 있었다(arm64는 FFmpeg의 GPL-2+
  aarch64 파일 3개도). `3.7.5-lgpl.3`부터 zvbi·librist를 끄고 FFmpeg 파일을 빼며(패치 0022), 링크된 소스 파일을
  하나씩 검사하는 `buildsystem/pieceplay-gpl-sources.py`로 빌드를 멈춘다.
- `--license t`(`3.7.5-lgpl.5`부터 정식 빌드): 위에 더해 GnuTLS(LGPL-2.1-or-later)와 그것이 쓰는 GNU Nettle·GNU MP를
  넣는다. Nettle·GMP와 GnuTLS 안의 gnulib·libunistring 파일은 "LGPLv3 또는 GPLv2" 이중 라이선스이고, 이 빌드는
  **LGPLv3**로 쓴다. 해당 소스는 Release의 contrib 소스 묶음에 있고, `libvlc.so`를 바꿔 넣는 방법은
  [RELINK.md](RELINK.md)에 있다.
- 이 저장소에서 더한 변경도 LGPL-2.1로 배포한다.

## 원본과 다른 점(패치)

| 커밋 | 내용 |
|---|---|
| `compile-libvlc: do not force build realrtsp` | GPL인 Real RTSP 접근 모듈을 강제로 켜던 `--enable-realrtsp` 제거(상위 `ddde54f`와 같은 수정) |
| `Disable Lua and stop shipping the Lua scripts` | contrib·configure에 `--disable-lua`, Gradle의 Lua 스크립트 복사 작업 제거(AAR에 `assets/lua`가 들어가지 않음) |
| `compile-libvlc: explicitly disable GPL modules for LGPL licenses` | `--license l` 또는 `a`일 때 x264·x26410b·x265·postproc·dvdnav·dvdread·a52·faad·mad·realrtsp·lua를 configure에서 명시적으로 끔. `a`는 gnutls·live555도 끔 |
| `compile-libvlc: blacklist GPL VLC modules` | GPL 소스(또는 GPL 헤더 포함) 모듈을 정적 모듈 목록에서 제외: dummy(control), access_realrtsp, lua, dolby_surround_decoder, headphone_channel_mixer, mono, rotate, deinterlace, hqdn3d, file_logger, syslog, stream_out_rtp, stream_out_cycle, vod_rtsp, audioscrobbler, x264·x265·postproc·dvdnav·dvdread |
| `compile-libvlc: add a GPL scan gate for LGPL builds` | GPL contrib 라이브러리가 남았거나, 링크 전 `lib*_plugin.a` 또는 링크된 `.so`에 GPL 흔적이 있거나, 64비트 `.so`의 LOAD 정렬이 16 KB 미만이면 빌드를 실패시킴(`buildsystem/libvlc_gpl_scan.py`) |
| `Add PiecePlay README and Docker build script` | 이 문서, `buildsystem/pieceplay-docker-build.sh` |
| `Add a Docker script that packages the 4-ABI AAR` | `buildsystem/pieceplay-docker-aar.sh` |
| `pieceplay-docker-build: pin ...` | 재현 빌드를 위해 `git am` 커밋 시각과 컨테이너 호스트 이름 고정 |
| `Add a GitHub Actions workflow ...` | `.github/workflows/reproduce.yml`, `buildsystem/pieceplay-compare-aar.py` |
| `compile-libvlc: sort the static module list ...` | 정적 모듈 목록을 정렬해 링크 순서가 파일 시스템 순서에 따라 바뀌지 않게 함 |
| `pieceplay-docker-aar: clone VLC when missing ...` | VLC 체크아웃이 없으면 `get-vlc.sh`부터 실행(`assets/hrtfs`, `build_vlc_revision`) |
| `Add VLC patch 0021 ...` | `libvlc/patches/0021`: `vlc --version` 안내문의 `__DATE__`·`__TIME__` 제거(NDK r21 clang은 `SOURCE_DATE_EPOCH`를 따르지 않아 32비트 빌드가 매번 달라짐) |
| `Add VLC patch 0022 ...` | `libvlc/patches/0022`: FFmpeg contrib에 패치를 더해 `libavcodec/aarch64/ac3dsp_init_aarch64.c`, `ac3dsp_neon.S`, `libavutil/aarch64/crc.S`를 빌드하지 않는다. 세 파일은 GPL-2.0-or-later인데 FFmpeg는 `--enable-gpl` 없이도 빌드한다. arm64는 다른 ABI처럼 C 구현을 쓴다 |
| `Add VLC patch 0023 ...` | `libvlc/patches/0023`: mp4 demux가 빠른 탐색이 안 되는 스트림(http)에서 읽을 트랙이 하나뿐이면 15초 미리 읽기(`DEMUX_TRACK_MAX_PRELOAD`)를 하지 않는다. 오디오 없는 영상을 받는 중에 재생 위치 15초 안에 빈 곳이 있으면 버퍼링 0%에서 멈추던 문제(kywood/harness_p1#859). 트랙이 둘 이상인 파일은 그대로 |
| `compile-libvlc: disable zvbi and librist ...` | contrib와 configure에서 zvbi·librist를 끈다. zvbi 0.2.44는 `src/packet-830.c`·`src/pdc.c`가 GPL-2이고 LGPL인 `packet.c`가 그 함수를 부른다. librist는 Mbed TLS(Apache-2.0 OR GPL-2.0-or-later)를 묶어 넣고, RIST는 쓰지 않는다. 텔레텍스트는 LGPL `telx` 모듈이 맡는다 |
| `Add a link-time check for GPL-only source files ...` | `buildsystem/pieceplay-gpl-sources.py`: strip 전 `libvlc.so`의 DWARF에서 링크된 소스 파일을 모두 뽑아 헤더가 GPL 전용이면 빌드를 실패시킨다(이중 라이선스·Bison 예외는 따로 표시). `libvlc_gpl_scan.py`에 zvbi·librist 표식 추가 |
| `compile-libvlc: add a license profile "t" (a + GnuTLS) ...` | `--license t`: `a`에서 `--disable-gnuv3`만 빼서 gnutls·nettle·gmp를 빌드하고 live555·srt는 끈다. configure `--enable-gnutls --enable-chromecast`. Chromecast 송출의 TLS 연결용 |
| `reproduce.yml: license and ABI inputs ...` | 수동 실행 입력 `license`(a/t)·`abis`(all/ABI 하나)·`test_patches`. 기본값과 PR 실행은 전과 같다 |
| `pieceplay-gpl-sources: accept the "LGPLv3 or GPLv2" files of GnuTLS for t` | GNU MP·Nettle·gnulib의 이중 라이선스 허가 문장과 정확히 같은 파일만 `lgpl3-option`으로 보고, `--allow-lgpl3`(프로필 `t`만)일 때만 통과시킨다. `a`에서는 GPL처럼 실패 |
| `Add VLC patch 0024 ...` | `libvlc/patches/0024`: Chromecast LOAD를 `"streamType":"BUFFERED"`로 보내고 입력 길이를 알면 `"duration"`(초)을 넣는다(demux filter가 meta extra로 넘김). 미디어 플레이어의 `volume`·`mute` 변수를 따라가 `SET_VOLUME`(0..1)을 보낸다(`libvlc_audio_set_volume()`이 유휴 오디오 출력을 거쳐 이 변수를 바꾼다) |
| `Move VLC patch 0025 (debug logs) to libvlc/patches-test ...` | 시험용 디버그 로그 패치는 `libvlc/patches-test/`에 두고 `PIECEPLAY_TEST_PATCHES=1`일 때만 적용한다. `get-vlc.sh`가 적용한 패치 목록을 로그에 남긴다 |
| `Add VLC patch 0026 ...` | `libvlc/patches/0026`: chromecast 모듈의 디버그 로그가 Cast 메시지 내용(스트림 URL, 제목)을 남기지 않는다. `sendMessage`·`processMessage`는 namespace만, 전송 실패 경고도 namespace만 남기고, 스트림 URL 로그 줄은 뺀다(번호 `0025`는 `libvlc/patches-test/`의 시험용 패치) |
| `Add VLC patch 0028 ...` | `libvlc/patches/0028`: 수신기가 첫 LAUNCH를 `LAUNCH_ERROR` reason `CANCELLED`로 돌려주면 1초 뒤 한 번만 다시 보낸다(사용자 허용 직후 첫 실행이 취소되고 다음 실행은 되는 수신기 대응). 다른 reason이나 두 번째 실패는 전과 같이 끝낸다 |
| `Add VLC patch 0029 ...` | `libvlc/patches/0029`: 앱이 미디어에 `:pieceplay-cc-direct=<mime>` 옵션을 달면(수신기가 그대로 재생하는 mp4/mkv) Chromecast에 재포장한 생방송형 스트림 대신 **원본 파일을 그대로** 내준다. 같은 httpd 호스트(8010)의 새 경로에서 HEAD·Range·206·Content-Length·Content-Range를 지원하고, LOAD에 시작 위치(`currentTime`)를 넣는다. 수신기가 길이를 알게 되어 TV에 재생 바와 시간이 나온다. 탐색은 수신기의 SEEK로 보내고(상위에 선언만 있던 `msgPlayerSeek` 구현), 그동안 demux는 멈춘다. 수신기가 한 번도 재생하지 못하고 LOAD_FAILED를 내면 같은 위치에서 기존 재포장으로 돌아간다. 옵션이 없거나 `off`면 예전과 같다. 원본 URL은 로그에 남기지 않는다 |
| `Add VLC patch 0030 ...` | `libvlc/patches/0030`: 앱이 미디어에 `:pieceplay-cc-hls=<http 주소>`를 달면, 원본을 그대로 보낼 수 없을 때(Direct Play가 꺼졌거나 재생 전에 실패) 재포장 대신 앱이 같은 Wi-Fi에서 내주는 HLS VOD 목록(영상 복사, 소리는 스테레오 AAC)을 수신기에 LOAD한다(`application/x-mpegurl`). 시간·탐색·실패 시 재포장 전환은 0029와 같다. 미디어마다 한 번만 시도한다. 주소는 로그에 남기지 않는다 |
| `Add VLC patch 0031 ...` | `libvlc/patches/0031`: Chromecast 연결을 끊을 때(렌더러 해제·입력 종료) 예전에는 CONNECTION CLOSE만 보냈고, 그마저 막 중단된 입력 스레드에서 보내 바로 실패(EINTR)해 TV가 마지막 장면에서 멈춘 채 남았다. 이제 미디어 STOP과 수신기 STOP(앱 세션 종료)을 먼저 보내고 CLOSE한다. 닫는 메시지는 새 인터럽트 문맥에서 보내며 1초가 지나면 끊어 수신기가 없어도 닫기가 걸리지 않는다. TV는 자기 원래 화면으로 돌아간다 |
| `Add VLC patch 0032 ...` | `libvlc/patches/0032`: Chromecast Direct Play는 VLC의 httpd(포트 8010, 모든 주소에서 받음)가 원본 파일을 바이트 범위로 내주는데, 무작위 경로만 알면 같은 네트워크의 다른 기기도 파일 전체를 받을 수 있었다. 이제 요청한 쪽 주소가 렌더러(TV) 주소가 아니면 403으로 거절한다(IPv6에 담긴 IPv4 주소는 IPv4로 본다). 변환 스트림(`/stream`)은 2026-12-02 사용자 결정대로 그대로 둔다 |

빠지는 기능: Lua 플레이리스트 파서(유튜브 등), TLS(`--license a`만. `t`에는 있다)·RTSP·RIST 스트리밍, DVD, zvbi(텔레텍스트는 `telx`가 대신함), 일부 오디오·비디오 필터
(회전, 디인터레이스, 노이즈 제거, 채널 다운믹스 필터), RTP 송출. PiecePlay는 `http://127.0.0.1` 스트림과
파일만 VLC에 넘기므로 재생 경로에는 영향이 없는 것으로 본다.

## 빌드 방법

Linux(또는 WSL2)와 Docker가 필요하다. 도구와 NDK는 VideoLAN 공식 빌드 이미지 안에 있다.

```sh
git clone https://github.com/kywood/pieceplay-libvlc.git
cd pieceplay-libvlc
# 64비트: registry.videolan.org/vlc-debian-android:20260611225331 (NDK r29)
# 32비트: registry.videolan.org/vlc-debian-android-3.0:20260701183656 (NDK r21)
./buildsystem/pieceplay-docker-build.sh arm64      # arm | x86_64 | x86
```

- 스크립트는 `buildsystem/get-vlc.sh`(VLC clone + 패치 20개)와
  `buildsystem/compile-libvlc.sh -a <abi> --release --license a`를 컨테이너 안에서 실행한다.
- 결과: `libvlc/jni/libs/<abi>/libvlc.so`, `libvlcjni.so`, `libc++_shared.so`.
- contrib를 소스부터 빌드한다(공식 prebuilt contrib는 GPL 구성이라 쓰지 않는다). 12코어 기준 ABI당 약 12~15분, 빌드 트리는 ABI당 약 6 GB다.
- 32비트와 64비트는 이미지가 다르다. 한 체크아웃에서 여러 ABI를 연달아 빌드하지 말고 **ABI마다 따로 clone한 폴더에서** 빌드한다(`vlc/extras/tools`를 다른 이미지에서 만든 것을 다시 쓰게 된다).

### AAR 만들기

4 ABI를 모두 빌드한 뒤, 한 체크아웃(예: arm64 폴더)의 `libvlc/jni/libs/`에 나머지 ABI 폴더를 복사하고 실행한다.

```sh
cp -r ../x86_64/libvlc/jni/libs/x86_64 ../arm/libvlc/jni/libs/armeabi-v7a ../x86/libvlc/jni/libs/x86 libvlc/jni/libs/
./buildsystem/pieceplay-docker-aar.sh
```

- 64비트 이미지 안에서 `GRADLE_ABI=all gradle :libvlc:assembleRelease`를 실행한다. 결과는 `libvlc/build/outputs/aar/libvlc-release.aar`다.
- 구조는 공식 `libvlc-all` AAR과 같다(`classes.jar`, `jni/<abi>/*.so`, `AndroidManifest.xml`, `res/`, `R.txt`, `assets/hrtfs/`). `assets/lua/`는 없다.
- 이미지의 SDK는 읽기 전용이고 `android-37.0`만 있어, 스크립트가 컨테이너 안에서 SDK를 쓰기 가능한 곳에 복사한 뒤 Gradle이 `android-36`을 받게 한다(네트워크 필요).
- 재현 빌드: `pieceplay-docker-build.sh`가 `git am`의 커밋 시각(`GIT_COMMITTER_DATE`, `SOURCE_DATE_EPOCH`)을 VLC 기준 커밋 시각(2026-07-04T16:12:55Z)으로, 컨테이너 호스트 이름을 `pieceplay-build`로 고정한다. 그래서 같은 소스면 VLC 커밋 해시와 `.so`가 바이트 단위로 같다(같은 커밋을 이 저장소 개발 PC의 WSL과 GitHub Actions에서 따로 빌드해 `.so`의 SHA-256을 대조한다). AAR은 `res/values/values.xml`의 `build_libvlc_revision`(이 저장소의 커밋)만 달라질 수 있다. 예외: armeabi-v7a `libvlc.so`는 `.note.gnu.build-id`(20바이트)만 달라질 수 있다. 링크할 때 strip 전 바이너리로 계산하는 값이라 배포되는 코드·데이터와는 관계없고, 비교 스크립트는 이 경우를 "build ID only"로 따로 표시한다.
- `3.7.5-lgpl.1`은 이 고정을 넣기 전에 빌드했다. 그래서 그 Release의 `libvlc.so`는 다시 빌드한 것과 바이트가 다르다(VLC 커밋 해시 문자열 차이). 구조·Java API·GPL 검사로 비교한다.

### `--license t`(GnuTLS 포함, `3.7.5-lgpl.5`부터 정식)

Chromecast 송출(`stream_out_chromecast`)은 TLS 클라이언트가 있어야 연결된다. `--license a`는 gnutls를 빼므로
"TLS client plugin not available"로 실패한다. `t`는 `a`에 GnuTLS만 더한 프로필이다.

- contrib: `a`에서 `--disable-gnuv3`만 빼서 gnutls·nettle·gmp가 빌드되게 하고, 같은 조건으로 켜지는 live555·srt는
  명시적으로 끈다(aribb24는 기본 목록에서 꺼져 있고 asdcplib은 Android에서 빌드되지 않는다).
- configure: `--enable-gnutls --enable-chromecast --disable-live555 --disable-srt`. GPL 모듈 끄기·블랙리스트·GPL
  검사(contrib 라이브러리, `lib*_plugin.a`, `.so`, 링크된 소스)는 `a`와 같다.
  GNU MP·Nettle·gnulib의 "LGPLv3 또는 GPLv2" 이중 라이선스 파일은 그 허가 문장 그대로일 때만 `lgpl3-option`(LGPLv3로 사용)으로
  통과시킨다(`buildsystem/pieceplay-gpl-sources.py`의 `LGPL3_OPTION`). GPL 전용 파일은 계속 실패다.
- nettle·gmp는 "LGPLv3 또는 GPLv2" 조건이고 이 빌드는 LGPLv3로 쓴다(라이선스 절, [RELINK.md](RELINK.md)).
- 빌드: `./buildsystem/pieceplay-docker-build.sh arm64 t`. AAR을 arm64만으로 만들 때는
  `PIECEPLAY_AAR_ABIS=arm64-v8a ./buildsystem/pieceplay-docker-aar.sh`.
- VLC 패치 `0024`(Chromecast 길이·볼륨)는 위 패치 표에 있다.
  - `libvlc/patches-test/0025`: 시험용 디버그 로그(`pieceplay-cc:` 접두어, 숫자와 상태 값만). 보낸 LOAD·SET_VOLUME·PLAY·PAUSE,
    받은 MEDIA_STATUS(idleReason 포함)·RECEIVER_STATUS·LAUNCH_ERROR(reason, 재시도 여부). `libvlc/patches/`가 아니라 `libvlc/patches-test/`에 있어 `PIECEPLAY_TEST_PATCHES=1`
    (Actions 수동 실행의 `test_patches`)일 때만 적용된다. 정식 빌드는 적용하지 않고, `get-vlc.sh`가 적용 목록을 로그에 남긴다.

## 재현 빌드(GitHub Actions)

`.github/workflows/reproduce.yml`이 위와 같은 스크립트와 이미지(digest 고정)로 4 ABI를 따로 빌드하고 AAR로 묶은 뒤 검사한다.
`buildsystem/`·`libvlc/`·워크플로를 바꾸는 PR과 수동 실행(`workflow_dispatch`)에서 돈다.

1. ABI별 job: `pieceplay-docker-build.sh <abi>`(빌드 안 GPL 게이트 포함). `.so`, 빌드 로그, VLC HEAD, contrib tarball 목록과 SHA-256을 아티팩트로 올린다. arm64 job은 contrib 원본 tarball 묶음(`contrib-tarballs`)도 올린다.
2. package job: `pieceplay-docker-aar.sh`로 AAR을 만들고 `libvlc_gpl_scan.py`로 검사한 뒤, Release AAR(Release의 `SHA256SUMS`로 확인)과 `buildsystem/pieceplay-compare-aar.py`로 비교한다. 결과는 실행 요약(Summary)과 `aar` 아티팩트(AAR, `SHA256SUMS`, `compare.md`, `gpl-scan.txt`)에 남는다.

비교 기준: 파일 목록이 같고 `assets/lua/`가 없을 것, `.so`·`classes.jar`·`values.xml` 밖의 파일이 바이트 단위로 같을 것, `values.xml`은 리비전 문자열만 다를 것, `classes.jar`는 클래스마다 `javap -p` 출력이 같을 것. `.so`는 크기와 SHA-256을 표로 남기고, 수동 실행에서 `require_identical_native`를 켜면 바이트가 다를 때 실패한다.

로컬에서 같은 비교를 하려면:

```sh
python3 -I buildsystem/pieceplay-compare-aar.py <release.aar> <rebuilt.aar>
```

## 검사

```sh
python3 -I buildsystem/libvlc_gpl_scan.py libvlc/jni/libs/arm64-v8a
```

GPL 구성요소 흔적이 하나라도 있거나 64비트 `.so`의 LOAD 정렬이 16 KB보다 작으면 종료 코드 1로 끝난다.
빌드 중에도 같은 검사가 contrib 설치 디렉터리, 정적 모듈 목록, 링크된 `.so`에 대해 자동으로 돈다.
그 뒤 `buildsystem/pieceplay-gpl-sources.py`가 strip 전 `libvlc/jni/obj/local/<abi>/libvlc.so`에 링크된 소스 파일(DWARF 컴파일 단위, ABI마다 약 4,100개)의 헤더를 읽어 GPL 전용 파일이 하나라도 있으면 빌드를 실패시킨다. 디버그 정보 없이 빌드되는 contrib와 NDK 런타임은 이 검사에서 "디스크에 없음"으로 따로 센다.
