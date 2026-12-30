# 계좌QR 배포 안내 (3분이면 끝)

`index.html` 파일 **하나만** 올리면 됩니다.
서버·데이터베이스·회원가입·설치 과정이 전혀 없고, 계좌정보는 QR 안의 주소(URL)에만 담깁니다.

## 폴더 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 전체 (생성기 화면 + 손님 송금 화면 + QR 생성기 내장). **이 파일 하나만 올리면 됩니다.** |
| `DEPLOY_GUIDE.md` | 이 안내서 |
| `preview_*.png` | 미리보기용 스크린샷 (배포에는 필요 없음) |

---

## 방법 1 — Cloudflare Pages (가장 빠름, 무료)

1. <https://dash.cloudflare.com> 에 로그인 → 왼쪽 메뉴 **Workers & Pages** → **Create** → **Pages** 탭 → **Upload assets** (직접 업로드) 선택
2. 프로젝트 이름 입력 (예: `bank-qr`) → **Create project**
3. `index.html` 파일을 끌어다 놓고 **Deploy site**
4. 잠시 뒤 `https://bank-qr.pages.dev` 같은 주소가 나옵니다. 그 주소가 바로 생성기입니다.

- 파일을 고칠 때: 해당 프로젝트 → **Create deployment** → 새 `index.html` 업로드.
- **커스텀 도메인** (선택): 프로젝트 → **Custom domains** → 가진 도메인의 하위 주소(예: `qr.내도메인.com`)를 연결.
- Cloudflare가 준 주소는 HTTPS라서 클립보드 복사·QR 스캔이 정상 동작합니다.
  (참고: `*.pages.dev` 주소는 Cloudflare가 관리하는 도메인이라 휴대폰 카메라에서 잘 열립니다.)

## 방법 2 — GitHub Pages (무료, 저장소로 관리)

1. <https://github.com> 에서 **New repository** → 이름 입력 (예: `bank-qr`) → **Public** → **Create repository**
2. 저장소 화면에서 **Add file → Upload files** → `index.html` 을 끌어다 놓고 **Commit changes**
   - 또는 터미널에서: `git add index.html && git commit -m "계좌QR" && git push`
3. 저장소 **Settings → Pages** → **Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** / 폴더 **/ (root)** → **Save**
4. 1~2분 뒤 `https://<깃허브아이디>.github.io/<저장소이름>/` 주소가 생성됩니다.

- 수정할 때: `index.html` 을 다시 올리거나 push 하면 1~2분 안에 자동 반영됩니다.

---

## 배포 후 꼭 해볼 것 (1분 체크리스트)

1. 배포된 주소를 휴대폰으로 열고, 은행·계좌번호·예금주·상호명을 입력합니다.
2. **인쇄용 안내판 저장 (PNG)** → **송금 화면 미리보기** 로 손님 화면이 정상인지 확인합니다.
3. 저장한 PNG를 인쇄해 **실제 휴대폰 카메라(또는 카메라 앱)** 로 1회 스캔해 봅니다.
   같은 휴대폰에서 화면을 켜고 다른 휴대폰으로 찍는 것이 가장 확실합니다.
4. 손님 화면에서 **계좌번호 복사** 를 눌러 `계좌번호가 복사되었습니다!` 가 뜨는지 확인합니다.
5. **은행 앱 열기 버튼**은 Android·iPhone 실기기에서 은행별로 눌러 앱이 실제로 열리는지 확인합니다.
   (아래 “정직한 한계” 참고)

## 공개해도 안전한가요? (개인정보 점검)

이 폴더에는 아래 정보가 **전혀 없습니다**.

- 개인 계좌번호·개인 휴대폰 번호·집 주소·생년월일·성명 등 개인정보
- API 키, 비밀번호, 토큰 등 비밀값
- 서버 코드, 데이터베이스, 분석 도구(GA·픽셀 등) — 외부로 나가는 요청은 글꼴(Google Fonts·jsDelivr)과 사용자가 누르는 `tel:` 링크뿐입니다.
- 페이지 하단에는 무료 도구를 만든 사업자 정보(**모두컴카페**, 사업장 주소, 사업용 전화번호)만 작게 표시됩니다. 인쇄용 PNG 카드에는 들어가지 않습니다.
- 검색엔진 색인을 막기 위해 `noindex` 메타 태그가 넣어져 있습니다 (계좌번호가 든 QR 주소가 검색 결과에 노출되는 것을 줄이기 위함).
- 손님 화면의 주소 파라미터(`n`, `s`)는 화면에 **텍스트로만** 표시합니다(HTML로 실행하지 않음).

> 확인은 폴더 안의 `index.html`·`DEPLOY_GUIDE.md`를 열어 본인 또는 타인의 개인정보가 들어 있지 않은지만 한 번 훑어보면 충분합니다.

## 정직한 한계 (꼭 읽어주세요)

- **계좌정보는 서버에 저장되지 않습니다.** QR 주소 자체에 담기므로, 계좌를 바꾸면 새 QR을 만들어 **다시 인쇄**해야 합니다.
- **은행 앱 자동 실행은 기기·OS·앱 버전에 따라 다릅니다.** 버튼을 누르면 계좌번호가 먼저 복사되고(복사 완료 배너가 화면에 남음) 약 0.2초 뒤 해당 은행 앱을 엽니다. 앱이 없거나 열리지 않으면 이 페이지로 돌아와 계좌번호 붙여넣기 안내·플레이스토어 링크·(NH는) 대안 앱 버튼을 보여줍니다.
  - 2026년 8~11월 설치 APK 매니페스트 분석·실기기 검증 자료(QRSEE)와 PG 공개 문서를 대조해 넣은 값:
    - KB `kbbank://call` (`com.kbstar.kbbank`), 신한 `shinhansol://` (`com.shinhan.sbanking` — 2026-06 통합 ‘신한 슈퍼SOL’, 구 `com.shinhan.smartcaremgr`는 종료 예정), 우리 `wooribank://` (`com.wooribank.smart.npib`), 하나 `hanabank-oqf://` (`com.hanabank.oqf` — 2026-02 ‘NEW 하나원큐’), NH스마트뱅킹 `newnhsmartbanking://` (`nh.smart.banking`; 대안 NH올원뱅크 `nhallone://`/`com.nonghyup.nhallonebank`, NH콕뱅크 `nhcok://`/`nh.smart.nhcok`), IBK `ionebank://` (`com.ibk.android.ionebank`), 카카오뱅크 `kakaobank://` (`com.kakaobank.channel`), 케이뱅크 `ukbanksmartbankshortcut://` (`com.kbankwith.smartbank`, iOS `ukbanksmartbankrelay://`), 새마을금고 `kfccsb://` (`com.smg.spbs`), 우체국 `com.epost.psf.sd://` (`com.epost.psf.sdsi`), 부산은행 `bslink://call` (`kr.co.busanbank.mbp`)
  - **토스만** `supertoss://send?accountNo=<계좌번호>`로 송금 화면에 계좌번호를 넘깁니다(비공식 딥링크라 토스 앱 업데이트로 달라질 수 있음). `bank=` 파라미터를 넣으면 토스가 "계좌번호가 잘못됐습니다" 오류를 내므로 넣지 않으며, 받는 은행은 토스 앱에서 손님이 고릅니다. 다른 은행 앱은 외부에서 계좌번호를 자동 입력해 주지 않으므로 손님이 열린 앱의 계좌번호 칸을 길게 눌러 붙여넣어야 합니다.
  - 은행 앱 업데이트로 스킴·패키지가 바뀌면 `index.html` 안의 `BANK_APPS` 표만 고치면 됩니다.
- 이 도구는 송금을 중개하지 않습니다. 실제 송금은 손님의 은행 앱에서 직접 이루어지며, 수수료를 받지 않습니다.
- 글꼴은 Google Fonts(Noto Sans KR)와 jsDelivr(Pretendard)에서 불러옵니다. 둘 다 없어도 시스템 글꼴로 정상 동작합니다. QR 생성기는 `index.html` 안에 내장되어 있어 **오프라인에서도** QR이 만들어집니다.
